To configure the ordering nodes, frontends, peers, and clients, you can use the `prepare_<TYPE>_defaults.sh` scripts contained in the `./docker_images/` folder to obtain the default configuration files for each type of principal (where `<TYPE>` is either `orderingnode`,`frontend`, `peer`, or `cli`). This will create a new folder named `./<TYPE>_material` where you can review and edit the configuration files before incorporating them into containers. Once the configuration files are ready, they can be used in their respective containers by mounting them in volumes. The following steps describe how to create a new Fabric deployment with multiple organizations using our ordering service.

The first thing to do is to create the crypto material for the organizations and the genesis block for the system channel. You will need to use the official `cryptogen` tool and the `configtxgen` tool provided by us. You can access these tools from within a `bftsmart/fabric-tools` container (or alternatively, by copying the tool from the container to your machine). You should create organizations for both the ordering service and for the peers that will run chaincodes. In the case of the ordering service, there should be created one organization for the ordering nodes and other for the frontends. An example configuration file for such setup is:

```
OrdererOrgs:

  - Name: OrderingNodes

    Domain: node.bft

    Template:

      Count: 4
      Hostname: "{{.Index}}"

  - Name: Frontends
    Domain: frontend.bft

    Specs:
      - Hostname: 1000
      - Hostname: 2000

PeerOrgs:

  - Name: LaSIGE
    Domain: lasige.bft
    Template:

      Count: 2
      Hostname: "{{.Index}}.peer"

    Users:
      Count: 1

  - Name: IBM
    Domain: ibm.bft
    Template:

      Count: 2
      Hostname: "{{.Index}}.peer"

    Users:
      Count: 1
```
Using the example above, the `cryptogen` tool will generate certificates and private keys for the organizations OrderingNodes (comprised of 4 ordering nodes), Frontends (comprised of 2 frontends), LaSIGE, and IBM (each one comprised of 2 peers and a single client besides the administrator). The generated crypto material will look like as follows:

```
$ ls crypto-config/ordererOrganizations/node.bft/orderers/
0.node.bft  1.node.bft  2.node.bft  3.node.bft
`
$ ls crypto-config/ordererOrganizations/frontend.bft/orderers/
1000.frontend.bft  2000.frontend.bft

$ ls crypto-config/peerOrganizations/lasige.bft/peers/
0.peer.lasige.bft  1.peer.lasige.bft

$ ls crypto-config/peerOrganizations/lasige.bft/users/
Admin@lasige.bft  User1@lasige.bft

$ ls crypto-config/peerOrganizations/ibm.bft/peers/
0.peer.ibm.bft  1.peer.ibm.bft

$ ls crypto-config/peerOrganizations/ibm.bft/users/
Admin@ibm.bft  User1@ibm.bft
```

The respective `configtx.yaml` file to generate the genesis block should be:

```
Profiles:

    BFTGenesis:
        Orderer:
            <<: *OrdererDefaults
            Organizations:
                - *OrderingNodes
                - *Frontends
        Consortiums:
            BFTConsortium:
                Organizations:
                    - *LaSIGE
                    - *IBM

    BFTChannel:
        Consortium: BFTConsortium
        Application:
            <<: *ApplicationDefaults
            Organizations:
                - *LaSIGE
                - *IBM

Organizations:

    - &OrderingNodes

        Name: OrderingNodes

        ID: NodesMSP

        MSPDir: crypto-config/ordererOrganizations/node.bft/msp

        AdminPrincipal: Role.MEMBER

    - &Frontends

        Name: Frontends

        ID: FrontendsMSP

        MSPDir: crypto-config/ordererOrganizations/frontend.bft/msp

        AdminPrincipal: Role.MEMBER

    - &LaSIGE

        Name: LaSIGE

        ID: LaSIGEMSP

        MSPDir: crypto-config/peerOrganizations/lasige.bft/msp

        AdminPrincipal: Role.MEMBER

        AnchorPeers:

            - Host: 0.peer.lasige.bft
              Port: 7051

    - &IBM

        Name: IBM

        ID: IBMMSP

        MSPDir: crypto-config/peerOrganizations/ibm.bft/msp

        AdminPrincipal: Role.MEMBER

        AnchorPeers:

            - Host: 0.peer.ibm.bft
              Port: 7051

Orderer: &OrdererDefaults

    OrdererType: bftsmart

    Addresses:
        - 1000.frontend.bft:7050
        - 2000.frontend.bft:7050

    BatchTimeout: 2s

    BatchSize:

        MaxMessageCount: 10

        AbsoluteMaxBytes: 98 MB

        PreferredMaxBytes: 512 KB

    Organizations:

Application: &ApplicationDefaults

    Organizations:
```

An important thing to notice is the fact that the parameter `Orderer->Addresses` must be a list of the frontend addresses, not a list of the ordering nodes. The ordering nodes stand behind the frontends and do not interact directly with any other Fabric component.

Once the crypto material and genesis block are generated, you can now use the aforementioned `prepare_<TYPE>_defaults.sh` scripts. In the case of ordering nodes and the frontend:

1. Edit the `./<TYPE>__material/config/hosts.config` file with the IDs, IP addresses, and ports of each host running an ordering node. This file must be the same across all ordering nodes, and should look like this:

```
#server id, address and port (the ids from 0 to n-1 are the service replicas) 
0 0.node.bft 11000
1 1.node.bft 11000
2 2.node.bft 11000
3 3.node.bft 11000
```

2. Edit the GENESIS and MSPID parameters at the `./<TYPE>__material/config/node.config` file. GENESIS should be the path to the genesis block within the container. MSPID should be set to "OrderingNodes" at the ordering nodes, and "Frontends" at the frontends.

3. Place the private key for the frontend/ordering node, as well as all certificates for both ordering nodes and frontends at `./<TYPE>__material/config/keys`. Rename each certificate generated with `cryptogen` to `cert<ID>.pem`, and the private key to `keystore.pem`. The contents of the directory should look as follows:

```
$ ls orderingnode_material/config/keys/
cert0.pem  cert1000.pem  cert1.pem  cert2000.pem  cert2.pem  cert3.pem  keystore.pem

$ ls frontend_material/config/keys/
cert0.pem  cert1000.pem  cert1.pem  cert2000.pem  cert2.pem  cert3.pem  keystore.pem
```

If you are familiar with the BFT-SMaRt library, you may have noticed that we are placing the keys associated to the Fabric deployment in the same place as the keys used by the library. This is because the ordering service is designed to make the library and the application share the same set of keys, instead of demanding developers to manage two independent set of keys.

Once this is done, you can supply these configuration files into the respective containers using volumes to incorporate them into the file system, and environment variables to force the container to adopt such configuration. Assuming that each configuration is located at /home/jcs/<TYPE>_material across all hosts and the chosen folder to place them at the containers is /bft-config/:

```
#At the hosts for the ordering nodes
$ docker run -i -t --rm --network=bft_network --name=<NODE ID>.node.bft -e NODE_CONFIG_DIR=/bft-config/config/ -v /home/jcs/orderingnode_material/:/bft-config/  bftsmart/fabric-orderingnode:x86_64-1.1.1 <NODE ID>

#At the hosts for the frontends
$ docker run -i -t --rm --network=bft_network --name=<FRONTEND ID>.frontend.bft -e FRONTEND_CONFIG_DIR=/bft-config/config/ -e FABRIC_CFG_PATH=/bft-config/fabric/ -v /home/jcs/frontend_material/:/bft-config/  bftsmart/fabric-frontend:x86_64-1.1.1 <FRONTEND ID>
```

The containers for the peers are still configured the same way as in standard Fabric deployments: either by editing the `core.yaml` file or by defining environment variables matching the structure of such file. Nonetheless, it is still necessary to mount the crypto material in the container. In the case of this example configuration, the parameters to be modified are `peer->gossip->bootstrap`, `peer->gossip->endpoint`, `peer->mspConfigPath`, and `peer->localMspId`. This means that for each peer `<ID>` at organization `<ORG>`, the values of these parameters should be:

```
peer:
    gossip:
        bootstrap: <ID>.peer.<ORG>.bft:7051
        endpoint: <ID>.peer.<ORG>.bft:7051

    mspConfigPath: /bft-config/fabric/msp
    localMspId: <ORG>MSP
```

And be deployed as follows:

```
$ docker create -i -t --rm --network=bridge --name=<ID>.peer.lasige.bft -e FABRIC_CFG_PATH=/bft-config/fabric/ -v /home/jcs/peer_material/:/bft-config/ -v /var/run/:/var/run/  hyperledger/fabric-peer:x86_64-1.1.1

$ docker network connect bft_network <ID>.peer.<ORG>.bft

$ docker start -a <ID>.peer.<ORG>.bft
```

If you prefer, you can also use environment variables to define the above parameters instead of editing `core.yaml`. Furthermore, make sure that docker can be correctly accessed from inside the container, by checking the `vm->endpoint` parameter from `core.yaml` (or by correctly setting `$CORE_VM_ENDPOINT`). If the peers are supposed to access docker using UNIX sockets, make sure the host machine is creating the socket file at `/var/run/docker.sock` folder and that the value of the parameter is set to `unix:///var/run/docker.sock`.

In the machine running the client, make sure to set `peer->address` from `core.yaml` to the correct endpoint. In the case of this "`SampleOrg`" network, the entrypoint corresponds to the IP address of the machine executing the peer at port `7051`. If the machine's IP address is `192.168.1.6`, then the value of the parameter should be `192.168.1.6:7051`. Alternatively, you can leave `core.yaml` unchanged and pass the endpoint later, when invoking `create_cli_container.sh`.


At this point you can launch the containers with the commands indicated by the output of the scripts. However, before you are able to create channels, there is one extra step that needs to be performed in the case of "`SampleOrg`". As previously said, the images already have the genesis block for the system channel created. Since the configuration contained within that block was prepared for a local enviroment, it contains an incorrect address for the frontend at this point (it is set to `172.17.0.6:7050`, the expected docker address for the local deployment). Nonetheless, the CLI image we provide contains a script to update the list of frontends. Assuming the entrypoint for the frontend is `192.168.1.5:7050`, launch the container and execute the following commands:

```
peer channel fetch config genesisblock -c bftchannel -o 192.168.1.5:7050
echo "[\"192.168.1.5:7050\"]" > addresses.json
update_frontend_entrypoint.sh genesisblock addresses.json update.tx
peer channel signconfigtx -f update.tx 
peer channel update -o 192.168.1.5:7050 -c bftchannel -f update.tx
```

From this point on, you should be able to create new channels and invoke the chaincode as in the previous section.