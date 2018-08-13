To configure the ordering nodes, frontends, peers, and clients, you can use the `prepare_<TYPE>_defaults.sh` scripts contained in the `./docker_images/` folder to obtain the default configuration files for each type of principal (where `<TYPE>` is either `orderingnode`,`frontend`, `peer`, or `cli`). This will create a new folder named `./<TYPE>_material` where you can edit the configuration files before copying them into containers. Once the configuration files are ready, they can be used in their respective containers by mounting them in volumes. The following steps describe how to create a new Fabric deployment with multiple organizations using our ordering service.

The first thing to do is to create the crypto material for the organizations and the genesis block for the system channel. You will need to use the official `cryptogen` tool and the `configtxgen` tool provided by us. You can access these tools from within a `bftsmart/fabric-tools` container (or alternatively, by copying the tool from the container to your machine). You should create organizations for both the ordering service and for the peers that will run chaincodes. In the case of the ordering service, there should be created one organization for the ordering nodes and other for the frontends. An example configuration file for such setup is:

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
Using the example above, the `cryptogen` tool will generate certificates and private keys for the organizations OrderingNodes (comprised of 4 ordering nodes), Frontends (comprised of 2 frontends), LaSIGE, and IBM (each one comprised of 2 peers and a single client besides the administrator). The generated crypto material will like as follows:

```
$ ls crypto-config/ordererOrganizations/node.bft/orderers/
0.node.bft  1.node.bft  2.node.bft  3.node.bft
`
$ ls crypto-config/ordererOrganizations/frontend.bft/orderers/
1000.frontend.bft  2000.frontend.bft

ls crypto-config/peerOrganizations/lasige.bft/peers/
0.peer.lasige.bft  1.peer.lasige.bft

ls crypto-config/peerOrganizations/lasige.bft/users/
Admin@lasige.bft  User1@lasige.bft

$ ls crypto-config/peerOrganizations/ibm.bft/peers/
0.peer.ibm.bft  1.peer.ibm.bft

$ ls crypto-config/peerOrganizations/ibm.bft/users/
Admin@ibm.bft  User1@ibm.bft
```

The respective `configtx.yaml` file to generate the genesis block should be:

```
# Copyright IBM Corp. All Rights Reserved.
#
# SPDX-License-Identifier: Apache-2.0
#

---
################################################################################
#
#   Profile
#
#   - Different configuration profiles may be encoded here to be specified
#   as parameters to the configtxgen tool
#
################################################################################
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

################################################################################
#
#   Section: Organizations
#
#   - This section defines the different organizational identities which will
#   be referenced later in the configuration.
#
################################################################################
Organizations:

    # SampleOrg defines an MSP using the sampleconfig.  It should never be used
    # in production but may be used as a template for other definitions
    - &OrderingNodes
        # DefaultOrg defines the organization which is used in the sampleconfig
        # of the fabric.git development environment
        Name: OrderingNodes

        # ID to load the MSP definition as
        ID: NodesMSP

        # MSPDir is the filesystem path which contains the MSP configuration
        MSPDir: crypto-config/ordererOrganizations/node.bft/msp

        # turn off security for the channel
        AdminPrincipal: Role.MEMBER

    - &Frontends
        # DefaultOrg defines the organization which is used in the sampleconfig
        # of the fabric.git development environment
        Name: Frontends

        # ID to load the MSP definition as
        ID: FrontendsMSP

        # MSPDir is the filesystem path which contains the MSP configuration
        MSPDir: crypto-config/ordererOrganizations/frontend.bft/msp

        # turn off security for the channel
        AdminPrincipal: Role.MEMBER

    - &LaSIGE
        # DefaultOrg defines the organization which is used in the sampleconfig
        # of the fabric.git development environment
        Name: LaSIGE

        # ID to load the MSP definition as
        ID: LaSIGEMSP

        MSPDir: crypto-config/peerOrganizations/lasige.bft/msp

        # turn off security for the peer
        AdminPrincipal: Role.MEMBER

        AnchorPeers:
            # AnchorPeers defines the location of peers which can be used
            # for cross org gossip communication.  Note, this value is only
            # encoded in the genesis block in the Application section context
            - Host: 0.peer.lasige.bft
              Port: 7051

    - &IBM
        # DefaultOrg defines the organization which is used in the sampleconfig
        # of the fabric.git development environment
        Name: IBM

        # ID to load the MSP definition as
        ID: IBMMSP

        MSPDir: crypto-config/peerOrganizations/ibm.bft/msp

        # turn off security for the peer
        AdminPrincipal: Role.MEMBER

        AnchorPeers:
            # AnchorPeers defines the location of peers which can be used
            # for cross org gossip communication.  Note, this value is only
            # encoded in the genesis block in the Application section context
            - Host: 0.peer.ibm.bft
              Port: 7051
################################################################################
#
#   SECTION: Orderer
#
#   - This section defines the values to encode into a config transaction or
#   genesis block for orderer related parameters
#
################################################################################
Orderer: &OrdererDefaults

    # Orderer Type: The orderer implementation to start
    # Available types are "solo" and "kafka"
    OrdererType: bftsmart

    Addresses:
        - 1000.frontend.bft:7050
        - 2000.frontend.bft:7050

    # Batch Timeout: The amount of time to wait before creating a batch
    BatchTimeout: 2s

    # Batch Size: Controls the number of messages batched into a block
    BatchSize:

        # Max Message Count: The maximum number of messages to permit in a batch
        MaxMessageCount: 10

        # Absolute Max Bytes: The absolute maximum number of bytes allowed for
        # the serialized messages in a batch.
        AbsoluteMaxBytes: 98 MB

        # Preferred Max Bytes: The preferred maximum number of bytes allowed for
        # the serialized messages in a batch. A message larger than the preferred
        # max bytes will result in a batch larger than preferred max bytes.
        PreferredMaxBytes: 512 KB

    # Organizations is the list of orgs which are defined as participants on
    # the orderer side of the network
    Organizations:

################################################################################
#
#   SECTION: Application
#
#   - This section defines the values to encode into a config transaction or
#   genesis block for application related parameters
#
################################################################################
Application: &ApplicationDefaults

    # Organizations is the list of orgs which are defined as participants on
    # the application side of the network
    Organizations:
```
An important thing to notice is the fact that the parameter `Orderer->Addresses` must be a list of the frontend addresses, not a list of the ordering nodes. The ordering nodes stand behind the frontends and do not interact directly with any other Fabric component.

Once the crypto material and genesis block are generated, you can now use the aforementioned `prepare_<TYPE>_defaults.sh` scripts. In the case of ordering nodes and the frontend, edit the `./<TYPE>__material/config/hosts.config` file with the IDs, IP addresses, and ports of each host running an ordering node. This file must be the same across all ordering nodes, and should look something like this:

```
#server id, address and port (the ids from 0 to n-1 are the service replicas) 
0 192.168.1.1 11000
1 192.168.1.2 11000
2 192.168.1.3 11000
3 192.168.1.4 11000
```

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