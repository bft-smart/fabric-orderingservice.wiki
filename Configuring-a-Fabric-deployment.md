To configure the ordering nodes, frontends, peers, and clients, you can use the `prepare_<TYPE>_defaults.sh` scripts contained in the `./docker_images/` folder to obtain the default configuration files for each type of principal (where `<TYPE>` is either `orderingnode`,`frontend`, `peer`, or `cli`). This will create a new folder named `./<TYPE>_material` where you can edit the configuration files before copying them into containers. Once the configuration files are ready, they can be used in their respective containers by mounting them in volumes. The following steps describe how to create a new Fabric deployment with multiple organizations using our ordering service.

The first thing to do is to create the crypto material for the organizations and the genesis block for the system channel. You will need to use the official `cryptogen` tool and the `configtxgen` tool provided by us. You can access these tools from within a `bftsmart/fabric-tools` container (or alternatively, by copying the tool from the container to your machine). You should create organizations for both the ordering service and for the peers that will run chaincodes. In the case of the ordering service, there should be created one organization for the ordering nodes and other for the frontends. An example configuration is:

```
# Multi-organization setup for BFT-SMaRt
#
# ---------------------------------------------------------------------------
# "OrdererOrgs" - Organizations associated with the ordering service
# ---------------------------------------------------------------------------
OrdererOrgs:

  # ---------------------------------------------------------------------------
  # Ordering nodes
  # ---------------------------------------------------------------------------
  - Name: OrderingNodes

    Domain: node.bft
    #Prefix: test

    Template:

      Count: 4
      Hostname: "{{.Index}}"

  # ---------------------------------------------------------------------------
  # Frontends
  # ---------------------------------------------------------------------------
  - Name: Frontends
    Domain: frontend.bft

    Specs:
      - Hostname: 1000
      - Hostname: 2000

# ---------------------------------------------------------------------------
# "PeerOrgs" - Organizations for the endorsing/comitting peers
# ---------------------------------------------------------------------------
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

Login to each host machine that will comprise the network and download this repository using `git clone` or any other method of your preference. Execute the respective `prepare_<TYPE>_defaults.sh` scripts from within the `./docker_images` folder, according to what type of process you intend to launch at a particular host.

In the hosts that should run ordering nodes and the frontend, edit the `./config/hosts.config` file with the IDs, IP addresses, and ports of each host running an ordering node. This file must be the same across all ordering nodes, and should look something like this:

```
#server id, address and port (the ids from 0 to n-1 are the service replicas) 
0 192.168.1.1 11000
1 192.168.1.2 11000
2 192.168.1.3 11000
3 192.168.1.4 11000
7001 192.168.1.100 11100
```

The last line in the file represents the ID for the trusted BFT-SMaRt client that issues reconfigurations to the set of ordering nodes (discussed in a later section).

In the machine running the peer, make sure that docker can be correctly accessed from inside the container, by checking the `vm->endpoint` parameter from `core.yaml`. If the peer is supposed to access docker using UNIX sockets, make sure the host machine is creating the socket file at `/var/run/docker.sock` folder and that the value of the parameter is set to `unix:///var/run/docker.sock`. This is because it is in that folder that `create_peer_container.sh` will attempt to mount a volume containing the socket file.

In the machine running the client, make sure to set `peer->address` from `core.yaml` to the correct endpoint. In the case of this "`SampleOrg`" network, the entrypoint corresponds to the IP address of the machine executing the peer at port `7051`. If the machine's IP address is `192.168.1.6`, then the value of the parameter should be `192.168.1.6:7051`. Alternatively, you can leave `core.yaml` unchanged and pass the endpoint later, when invoking `create_cli_container.sh`.

Once you are done configuring the files, execute the `create_<TYPE>_container.sh` script at each host. You will need to supply a name for the container as a parameter. Each script will output the following:

```
Container ID for <container name> is <container id>
Launch the <TYPE> by typing 'docker start -a <container name>'
Stop the <TYPE> by typing 'docker stop <container name>'
```
Make sure to use the same IDs of 0 to 3 for the ordering nodes when creating their containers with `create_orderingnode_container.sh`. In the case of the frontend's container, make also sure it's ID is `1000` when running `create_frontend_container.sh`. You should also start the containers in the same order as in the local enviroment.

6. At this point you can launch the containers with the commands indicated by the output of the scripts. However, before you are able to create channels, there is one extra step that needs to be performed in the case of "`SampleOrg`". As previously said, the images already have the genesis block for the system channel created. Since the configuration contained within that block was prepared for a local enviroment, it contains an incorrect address for the frontend at this point (it is set to `172.17.0.6:7050`, the expected docker address for the local deployment). Nonetheless, the CLI image we provide contains a script to update the list of frontends. Assuming the entrypoint for the frontend is `192.168.1.5:7050`, launch the container and execute the following commands:

```
peer channel fetch config genesisblock -c bftchannel -o 192.168.1.5:7050
echo "[\"192.168.1.5:7050\"]" > addresses.json
update_frontend_entrypoint.sh genesisblock addresses.json update.tx
peer channel signconfigtx -f update.tx 
peer channel update -o 192.168.1.5:7050 -c bftchannel -f update.tx
```

From this point on, you should be able to create new channels and invoke the chaincode as in the previous section.