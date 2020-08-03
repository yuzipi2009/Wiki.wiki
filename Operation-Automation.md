# 1. Generic Node

# 1.1 Parameters

```
 HOSTNAME: Optional
 	Host name to assign to current node. None if not specified.
       Example: k4-na2-fe-a-001

 ETCD_ONBOARDING_URL: Optional
       URL of the etcd node to use to inform for this new node on boarding in order
       to eventually trigger the automatized service installation!
       Example:  https://192.168.49.130:2379/v2/keys/new_onboard_nodes

 env: Optional
       Cluster environment this node is targeted for. Should be one of:
       k1, k2, k3, k4 or k5.

 region: Optional
       The region in which this node has been installed. Should be one of:
       * na2 (North America - Virginia)
       * eu2 (European Union - Ireland)
       * ap3 (Asia Pacific - Singapore)
       
 type: Optional
       Name defining the type of node being instantiated. There is no fixed value
       as this list may evolve over time. For the time being, may be one of:
       * fe
	* ll
	* dl
	* tomc
	* ngin
	... 

 zone: Optional
       The AWS Zone in which this node has been instantiated. Should be one of:
       * a
	* b
	* c
	* d
	* e
       ...

 index: Optional
       Additional node info or index (in case of multiple instances).
       Examples:  001

 version: Optional
       The version of the service to install on this newly instantiated node.
       Example: 0.99.23
```

# 1.2 Examples

* To create a new FE with version 0.99.22 in zone d of Virginia region:   
```bash
#!/bin/sh
HOSTNAME="k4-na2-fe-a-fake-001"  ETCD_ONBOARDING_URL="https://192.168.49.130:2379/v2/keys/new_onboard_nodes" env="k4" region="na2" type="fe" zone="d" index="fake-001" version="0.99.22" /root/.auto_setup/config_host.sh
```

* To create a Tomcat server containing several applications each with their own version we have to specify each Tomcat app version one by one (see the version field):  
```bash
#!/bin/sh
HOSTNAME="k4-na2-tomc-a-001"  ETCD_ONBOARDING_URL="https://192.168.49.130:2379/v2/keys/new_onboard_nodes" env="k4" region="na2" type="tomc" zone="a" index="001" version="idm=0.95.1,dev_login=1.5.1,antitheft=0.5.21" /root/.auto_setup/config_host.sh
```


* To create an all-in-one server containing several applications each with their own version, we have to specify each module's version one by one:  
```bash
#!/bin/sh
HOSTNAME="k4-na2-all-in-one-jio-0.98.5"  ETCD_ONBOARDING_URL="https://192.168.49.130:2379/v2/keys/new_onboard_nodes" env="k4" region="na2" type="all-in-one" zone="a" index="001" version="fe=0.98.5,ll=0.98.5,dl=0.98.5,sa=1.10,sign_scripts=1.0.1,cache_manager=1.20.2,idm=0.95.1,sc=1.17.4" /root/.auto_setup/config_host.sh
```


# 2. Cassandra

## 2.1 Adding very first node
```
#!/bin/sh
HOSTNAME="k5-na2-cass-a-001" CLUSTER_NAME="KAIOS" AUTO_BOOTSTRAP="false" DATA_CENTER="us-virginia" RACK="1a" /root/.auto_setup/config_host.sh
```

## 2.2 Adding a new node
```
#!/bin/sh
HOSTNAME="k5-na2-cass-b-001" CLUSTER_NAME="KAIOS" SEEDS="172.31.45.67,172.31.23.76,172.31.98.8" AUTO_BOOTSTRAP="true" DATA_CENTER="us-virginia" RACK="1b" /root/.auto_setup/config_host.sh
```

## 2.3 Replacing a dead node

### 2.3.1 Process
```
#!/bin/sh
HOSTNAME="k5-na2-cass-a-001" CLUSTER_NAME="KAIOS" SEEDS="172.31.27.92,192.168.4.67,192.168.14.59,192.168.24.209,192.168.35.151" AUTO_BOOTSTRAP="true" DATA_CENTER="us-virginia" RACK="1a" REPLACE_ADDRESS="172.31.10.4" /root/.auto_setup/config_host.sh

```

## 2.4 Handling Errors   

### 2.4.1 Streaming error occurred during boostrap:   

Exact error message (in cassandra.out of the new node) looks like:  

**Streaming error occurred on session with peer 192.168.29.254
java.io.IOException: CF ef1ac560-dc9f-11e8-95cc-631dba15741e was dropped during streaming**    


This error is due to too short timeout value from stream and bad network (due to multi-region). The only solution is to increase the timeout value to a higher number than what
it currently it (usually 10x bigger), restart all the nodes and resume boot strapping the new node.   

**Step 1 Remove failing node from cassandra node list**   

On the Cassandra Manager node, as cassadmin:   

Edit bin/cassandra_node_list.txt and remove the line corresponding to the failing node.   

**Step 2 Fetch configuration file**   

On the Cassandra Manager node, as cassadmin:   

```
cassadmin@k5-na2-cmgr-c-001 ~ > ./bin/fetch_cass_config.sh 
k5-ap3-cass-a-001 
k5-ap3-cass-b-001 
k5-ap3-cass-c-001 
k5-ap3-cass-a-002 
k5-ap3-cass-c-002 
k5-eu2-cass-a-001 
k5-eu2-cass-b-001 
k5-eu2-cass-c-001 
k5-eu2-cass-a-002 
k5-eu2-cass-b-002 
k5-eu2-cass-c-002 
k5-na2-cass-a-001 
k5-na2-cass-b-001 
k5-na2-cass-c-001 
k5-na2-cass-a-002 
k5-na2-cass-b-002 
k5-na2-cass-c-002 
cassadmin@k5-na2-cmgr-c-001 ~ > 
```

**NOTE**: k5-ap3-cass-b-002 doesn't appear here as we removed it (failing node).   

This will download the configuration file of each node in current folder like this:   
```
-rw-r-----  1 cassadmin cassadmin      8501 Dec  3 19:29 cassandra.yaml.k5-ap3-cass-a-001
-rw-r-----  1 cassadmin cassadmin      8501 Dec  3 19:29 cassandra.yaml.k5-ap3-cass-a-002
-rw-r-----  1 cassadmin cassadmin      8501 Dec  3 19:29 cassandra.yaml.k5-ap3-cass-b-001
-rw-r-----  1 cassadmin cassadmin      8501 Dec  3 19:29 cassandra.yaml.k5-ap3-cass-c-001
-rw-r-----  1 cassadmin cassadmin      8501 Dec  3 19:31 cassandra.yaml.k5-ap3-cass-c-002
-rw-r-----  1 cassadmin cassadmin      8501 Dec  3 19:31 cassandra.yaml.k5-eu2-cass-a-001
-rw-r-----  1 cassadmin cassadmin      8501 Dec  3 19:31 cassandra.yaml.k5-eu2-cass-a-002
-rw-r-----  1 cassadmin cassadmin      8501 Dec  3 19:31 cassandra.yaml.k5-eu2-cass-b-001
-rw-r-----  1 cassadmin cassadmin      8501 Dec  3 19:31 cassandra.yaml.k5-eu2-cass-b-002
-rw-r-----  1 cassadmin cassadmin      8501 Dec  3 19:31 cassandra.yaml.k5-eu2-cass-c-001
-rw-r-----  1 cassadmin cassadmin      8501 Dec  3 19:31 cassandra.yaml.k5-eu2-cass-c-002
-rw-r-----  1 cassadmin cassadmin      8501 Dec  3 19:31 cassandra.yaml.k5-na2-cass-a-001
-rw-r-----  1 cassadmin cassadmin      8501 Dec  3 19:31 cassandra.yaml.k5-na2-cass-a-002
-rw-r-----  1 cassadmin cassadmin      8501 Dec  3 19:31 cassandra.yaml.k5-na2-cass-b-001
-rw-r-----  1 cassadmin cassadmin      8501 Dec  3 19:31 cassandra.yaml.k5-na2-cass-b-002
-rw-r-----  1 cassadmin cassadmin      8501 Dec  3 19:31 cassandra.yaml.k5-na2-cass-c-001
-rw-r-----  1 cassadmin cassadmin      8501 Dec  3 19:31 cassandra.yaml.k5-na2-cass-c-002
```

**Step 3 Verify configuration file**

Make sure all configuration file are exactly same. They should. 

If not, then you have another problem to fix first.   

**Step 4 Create new configuration file**

On the Cassandra Manager node, as cassadmin:   

After having verified that all configuration files are all same, just take one of them and make a copy 

```
cp cassandra.yaml.k5-ap3-cass-a-001 cassandra.yaml.tmp
```

And perform the following modifications: 

```
cassadmin@k5-na2-cmgr-c-001 ~ > diff cassandra.yaml.k5-ap3-cass-a-001 cassandra.yaml.tmp
96c96
< read_request_timeout_in_ms: 5000
---
> read_request_timeout_in_ms: 50000
99c99
< range_request_timeout_in_ms: 10000
---
> range_request_timeout_in_ms: 100000
117c117
< request_timeout_in_ms: 10000
---
> request_timeout_in_ms: 100000
122c122
< slow_query_log_timeout_in_ms: 500
---
> slow_query_log_timeout_in_ms: 5000
cassadmin@k5-na2-cmgr-c-001 ~ > 
```

**Step 5 Apply new configuration to all Cassandra Nodes**  

On the Cassandra Manager node, as cassadmin:   

```
./bin/update_config.sh ./cassandra.yaml.tmp
```

**Step 6 Make a rolling restart of the full cluster**  

On the Cassandra Manager node, as cassadmin:   

```
./bin/rolling_restart.sh
```

**Step 8 Modify new node configuration**  

On the new Cassandra node, as root user.

The new node configuration should also match the one set on all other nodes.  
Perform same changes as the other ones.


**Step 9 Modify starting script to let cassandra know about the node replacement**  

On the new Cassandra node, as root user.

```
cp conf/cassandra-env.sh conf/cassandra-env.sh.orig
vi conf/cassandra-env.sh

# at the very end, add
JVM_OPTS="$JVM_OPTS -Dcassandra.replace_address=192.168.38.89"

```

where 192.168.38.89 is the IP address of the failing node to be replaced.   


**Step 10 Restart Cassandra on new node**  

On the new Cassandra node, as cassandra user.

```
cd /data/tools/repository/apache-cassandra
./bin/stop.sh
./bin/start.sh
```

This should resume the bootstrap process. Monitor the cassandra.out log file again.  


The streaming error now has 10x less probability from happening. But it may still happen.  
If it does, then just manually resume bootstrapping by running the command on the new node as cassadmin user: 

```
./bin/nodetool bootstrap resume
```

Repeat until it is fully bootstrapped.   


**Step 11 Restore original conf/cassandra-env.sh file**  

On the new Cassandra node, as root user.

```
cd /data/tools/repository/apache-cassandra
cp conf/cassandra-env.sh.orig conf/cassandra-env.sh
```

NOTE: No need to restart Cassandra at this point. It is just to avoid the bootstrap process for replacing to happen again on next restart.  

**Step 12 Update bin/cassandra_node_list.txt with new node**  

On the Cassandra Manager node, as cassadmin:   

```
vi bin/cassandra_node_list.txt
```

And add new the node.   


**Step 13 Update Configuration file to its original Timeout values**  

On the Cassandra Manager node, as cassadmin:   

```
./bin/update_config.sh cassandra.yaml.k5-ap3-cass-a-001
```

**Step 14 Perform a rolling restart of the cluster**  

On the Cassandra Manager node, as cassadmin:   

```
./bin/rolling_restart.sh
```


Done

# 3. NATS

## 3.1 Parameters

```
 HOSTNAME:     Host name to assign to current node. None if not specified.

 PORT:         Service Port. Default to 4222 if not provided.
 CLUSTER_PORT: Cluster Port. Default to 4223 if not provided.
 MONITOR_PORT: Monitoring Port. Default to 4224 if not provided.

 SEEDS:        Comma separated list of IP addresses of the seed servers to route to.
               The route list will be built by appending the CLUSTER_PORT defined
               above appended to each individual IP addresses found in the list.
               If SEEDS is defined, then ROUTES should not be defined. If both
               are defined, then ROUTES will have precedence and will be taken.
               SEEDS is basically the same as ROUTES but without the nats:// and 
               the suffixed ports.

               Example: 192.168.23.5,192.168.65.2,192.168.92.2
             
 ROUTES:       Raw definition of the routes list in case the ports are different
               for each nodes. Here we expect the full raw routes list being provided.
               If ROUTES is defined, then SEEDS will be ignored. SEEDS is however
               the preferred method (as all nodes are using same port for cluster port).

               Example: nats://192.168.23.5:4223,nats://192.168.65.2:4888,nats://192.168.92.2:5388

DEBUG:        0 or 1 whether or not to activate debug output. Default to 0
```

## 3.2 Adding very first node

```bash
#!/bin/sh
HOSTNAME="k5-ap3-nats-a-001" /root/.auto_setup/config_host.sh
```

## 3.3 Adding additional nodes

```bash
#!/bin/sh
HOSTNAME="k5-ap3-nats-a-001" SEEDS="192.168.23.5,192.168.65.2,192.168.92.21" /root/.auto_setup/config_host.sh
```

# 4. SeaweedFS

## 4.1 Parameters

### 4.1.1 Master

```
# Maximum size of a volume.
# NOTE: It actually depends on how much space we give to the volumes and how much
#       big a volume can be. If the total size of hard disk is 1 TB and the
#       vol_max_mbsize=30000 then vol_max_nb = 1000000 / vol_max_mbsize.
#
#       Basically, this formula should always holds true:
#       vol_max_nb x vol_max_mbsize <= Total Disk Capacity
#
VOL_MAX_MBSIZE

# Master Server Name. Default to its current private IP address.
SERVER_NAME

# Master Server Port to listen to. Default to 9333.
MASTER_PORT

# Replication Type. Refer to https://github.com/chrislusf/seaweedfs and
# https://github.com/chrislusf/seaweedfs/wiki/Replication  for details.
#
# To summarize:
#
# 000: No replication
# 001: replicate once on the same rack (but different server)
# 010: replicate once on a different rack but same data center
# 100: replicate once on a different data center
# 200: replicate twice on two different data center
# 110: replicate once on a different rack and once on a different data center.
REPLICATION_MODE

# Master peers. List all the masters (itself included) so that they sync 
# together and work as cluster.
#
# Format: localhost:9333,localhost:9334,localhost:9335
MASTER_PEERS
```

### 4.1.2 Volume

```
# Maximum number of Volumes
# NOTE: It actually depends on how much space we give to the volumes and how much
#       big a volume can be. If the total size of hard disk is 1 TB and the 
#       vol_max_mbsize=30000 then vol_max_nb = 1000000 / vol_max_mbsize.
#
#       Basically, this formula should always holds true:
#       vol_max_nb x vol_max_mbsize <= Total Disk Capacity
#
MAX_VOL_NB

# Rack name. Used together with replication strategy
RACK

# Data Center name. Used together with replication strategy
DC_NAME

# TCP Port to listen for Volume server. Default to 18080.
VOL_PORT

# Volume Server name. Default to its private IP address.
# If provided, you have to make sure it is DNS resolvable within
# your full cluster as this will be used for generating internal URL!
VOL_HOST

# Master Server Name to contact.
MASTER_HOST

# Master Server Port to use when contacting Master. Default to 9333.
MASTER_PORT
```

## 4.2 Starting a Master

```
#!/bin/sh
HOSTNAME="k5-na2-swma-a-001"  VOL_MAX_MBSIZE=9999 REPLICATION_MODE="210" MASTER_PEERS="192.168.23.5:9333" /root/.auto_setup/config_host.sh
```

## 4.3 Starting a Volume

```
#!/bin/sh
HOSTNAME="k5-na2-swsl-a-001"  MAX_VOL_NB=10 DC_NAME="ap-singapore" RACK="a-001" MASTER_HOST="192.168.23.53" /root/.auto_setup/config_host.sh
```

## 4.3 How to migrate from local replica to regional replica

### 4.3.1 The problem

Suppose we started with one single region setup as below:   

```
Master Region A  
       |___ Volume A-a001 / Rack-a
       |___ Volume A-c001 / Rack-c
```
with replication level 010   

And we want to expand our cluster into two additional regions B and C as below   

```
Master Region A  
|      |___ Volume A-a-001 / Rack-a
|      |___ Volume A-c-001 / Rack-c
|
Master Region B  
|      |___ Volume C-a-001 / Rack-a
|      |___ Volume C-c-001 / Rack-c
|
Master Region C  
       |___ Volume C-a-001 / Rack-a
       |___ Volume C-c-001 / Rack-c
```

with replication level 210.   

The problem with SeaWeedFS is that the replica level 010 is saved into the Volume meta data file and there is no direct way to modify it.   

We need to use a special tool and follow a specific procedure.   

### 4.3.2 Install Region B and C

Just install region B and C BUT DO NOT START. Make sure to have the exact same amount of volume servers. This is important because we will make one to one copy of volume servers. No need to copy any data yet. B and C have empty data.   

It is also important to have an odd number of Master servers for the election of the leader to happen properly. In our case, since we have 3 regions, we will have 3 Master servers (one per region).   

### 4.3.3 Stop Seaweed FS service in Region A

It is important for the region A to stop being modified during the migration/upgrade.  

Make sure the SeaweedFS service is stopped.   

### 4.3.4 Correct replication level of Region A volumes

You need to use change_superblock tool from https://github.com/chrislusf/seaweedfs/blob/master/unmaintained/change_superblock/change_superblock.go  
 1054  

### 4.3.5 Copy the corrected data files to each regional volume servers.

You should have a one to one mapping between regional servers.
If in region A, you had 2 volume servers, then in regions B and C you should also
have 2 volume servers in each region and make sure to copy the set of files of Volume A-a-001 server to Vol B-a-001 and C-a-001, etc ... .

Also make sure to have the exact same rack name.

```
Region A            Region B            Region C
Volume A-a-001 <=>  Volume B-a-001 <=>  Volume C-a-001
Volume A-c-001 <=>  Volume B-c-001 <=>  Volume C-c-001

```

### 4.3.6 Stop all the servers in Region A.

### 4.3.7 Update Region A configuration

Make sure the master server has the right replication as specified with the change_superblock tool.

### 4.3.8 Start Master server Region A 

Start the historical server first in region A.

(Do not start the volume servers yet).

### 4.3.9 Start Master servers in all other regions

This will insure there is a quorum of master servers when the volume servers will
be started.

Make sure to have an odd amount of master servers else you will have problems.

### 4.3.10 Start volume servers from Region A

Start the volume servers from Region A before any other volume server from any other region

### 4.3.11 Start volume servers from all other regions

Start the remaining of the volume servers from all other regions.

### 4.3.12 Check Cluster 

```
iot-user@k5-ap3-gk-a-001 ~ > curl http://k5-eu2-swma-a-001:9333/dir/status?pretty=y
{
  "Topology": {
    "DataCenters": [
      {
        "Free": 52,
        "Id": "virginia",
        "Max": 64,
        "Racks": [
          {
            "DataNodes": [
              {
                "Free": 26,
                "Max": 32,
                "PublicUrl": "k5-na2-swsl-a-001:18080",
                "Url": "k5-na2-swsl-a-001:18080",
                "Volumes": 6
              }
            ],
            "Free": 26,
            "Id": "a",
            "Max": 32
          },
          {
            "DataNodes": [
              {
                "Free": 26,
                "Max": 32,
                "PublicUrl": "k5-na2-swsl-c-001:18080",
                "Url": "k5-na2-swsl-c-001:18080",
                "Volumes": 6
              }
            ],
            "Free": 26,
            "Id": "c",
            "Max": 32
          }
        ]
      },
      {
        "Free": 52,
        "Id": "eu-ireland",
        "Max": 64,
        "Racks": [
          {
            "DataNodes": [
              {
                "Free": 26,
                "Max": 32,
                "PublicUrl": "k5-eu2-swsl-a-001:18080",
                "Url": "k5-eu2-swsl-a-001:18080",
                "Volumes": 6
              }
            ],
            "Free": 26,
            "Id": "a",
            "Max": 32
          },
          {
            "DataNodes": [
              {
                "Free": 26,
                "Max": 32,
                "PublicUrl": "k5-eu2-swsl-c-001:18080",
                "Url": "k5-eu2-swsl-c-001:18080",
                "Volumes": 6
              }
            ],
            "Free": 26,
            "Id": "c",
            "Max": 32
          }
        ]
      },
      {
        "Free": 52,
        "Id": "ap-singapore",
        "Max": 64,
        "Racks": [
          {
            "DataNodes": [
              {
                "Free": 26,
                "Max": 32,
                "PublicUrl": "k5-ap3-swsl-c-001:18080",
                "Url": "k5-ap3-swsl-c-001:18080",
                "Volumes": 6
              }
            ],
            "Free": 26,
            "Id": "c",
            "Max": 32
          },
          {
            "DataNodes": [
              {
                "Free": 26,
                "Max": 32,
                "PublicUrl": "k5-ap3-swsl-a-001:18080",
                "Url": "k5-ap3-swsl-a-001:18080",
                "Volumes": 6
              }
            ],
            "Free": 26,
            "Id": "a",
            "Max": 32
          }
        ]
      }
    ],
    "Free": 156,
    "Max": 192,
    "layouts": [
      {
        "collection": "",
        "replication": "210",
        "ttl": "",
        "writables": []
      }
    ]
  },
  "Version": "0.76"
}

iot-user@k5-eu2-gk-a-001 ~ > curl http://k5-eu2-swma-a-001:9333/cluster/status
{
  "Leader": "k5-na2-swma-a-001:9333",
  "Peers": [
    "k5-ap3-swma-a-001:9333",
    "k5-eu2-swma-a-001:9333",
    "k5-na2-swma-a-001:9333"
  ]
}

iot-user@k5-eu2-gk-a-001 ~ > 
```

### 4.3.13 Create a file in one region

```
curl -X POST http://k5-ap3-swma-a-001:9333/dir/assign

curl -X PUT -F file=/tmp/archive.tar.bz2 http://k5-na2-swsl-a-001:18080/7,0501d09827
```

### 4.3.14 Get Volume server list serving a given volume id
```
curl http://k5-na2-swma-a-001:9333/dir/lookup?volumeId=7
{
  "volumeId": "7",
  "locations": [
    {
      "url": "k5-ap3-swsl-a-001:18080",
      "publicUrl": "k5-ap3-swsl-a-001:18080"
    },
    {
      "url": "k5-ap3-swsl-c-001:18080",
      "publicUrl": "k5-ap3-swsl-c-001:18080"
    },
    {
      "url": "kaios5-swfs-pub-slv-a-001:18080",
      "publicUrl": "k5-na2-swslv-a-001:18080"
    },
    {
      "url": "k5-na2-swsl-c-001:18080",
      "publicUrl": "k5-na2-swsl-c-001:18080"
    },
    {
      "url": "k5-eu2-swsl-c-001:18080",
      "publicUrl": "k5-eu2-swsl-c-001:18080"
    },
    {
      "url": "k5-eu2-swsl-a-001:18080",
      "publicUrl": "k5-eu2-swsl-a-001:18080"
    }
  ]
}
```

### 4.3.15 Get file from any of the listed volume server
```
curl http://k5-ap3-swsl-a-001:18080/7,0501d09827

... file content ... 
```

# 5. Redis

## 5.1 Parameters

```
#
# HOSTNAME: Optional. Host name to assign to current node. None if not specified.
#
#
# PORT: Optional. TCP Port to be used for Redis service. Default to 7000.
#
# NODE_TIMEOUT: Optional. Timeout after which a non responding master is considered 
#        as failing. Default to 5000.
# 
# CLUSTER_PEERS: Optional. List of peers from the cluster to connect to for initial
#        bootstrap which consist of a comma separated list of {IP}:{PORT} record 
#        (Redis doesn't recommend using host name).
#
#        It should be noted that a full list is not required. At least one working 
#        node should be enough as the gossip protocol will help Redis cluster to find
#        each others nodes and create a full mesh.
#
#        Examples: 192.168.76.23:7000
#                  192.168.76.23:7000,192.168.87.23:7000,192.168.23.34:7000
#
#
#        For reference, it will be used for the below command
#
# ./redis-trib.rb add-node  192.168.55.29:7000 192.168.76.23:7000,192.168.87.23:7000,192.168.23.34:7000
#
# SLAVE_OF: Optional. Master ID for which this node should be the slave of.
#           Used when a slave should be instantiated.
#
#        Example: 3c3a0c74aae0b56170ccb03a76b60cfe7dc1912e
#
#        For reference, it will be used for the below command:
#
# ./redis-trib.rb add-node --slave --master-id 3c3a0c74aae0b56170ccb03a76b60cfe7dc1912e 192.168.55.29:7000 192.168.76.23:7000,192.168.87.23:7000,192.168.23.34:7000
#

```

## 5.2 Starting the very first node

When starting the very first node, there is no cluster yet available.
Then start with the most simple parameters.

```
#!/bin/sh
HOSTNAME=k5-ap3-rema-a-001 /root/.auto_setup/config_host.sh
```

Note the IP address of this newly created node. It will be used to bootstrap the cluster
when adding new masters.


## 5.3 Adding a Master to a cluster

```
#!/bin/sh
HOSTNAME=k5-ap3-rema-a-002 CLUSTER_PEERS="192.168.23.5:7000" /root/.auto_setup/config_host.sh
```

## 5.4 Assigning Slots

Once the cluster has been created, Redis won't be operational yet because
no slots have been assigned to each nodes yet (unlike Cassandra, this operation is not
automatic in Redis).   

We need to split the 16384 slots in 3. So basically, we will have the following slot ranges:  
* 0 - 5461  
* 5462 - 10923  
* 10924 - 16383  
 
For each slot, we need to generate the slot list covering the full range. We won't write the full list here to avoid making this file with excessive line size. But the idea is to build the list like:  

* slots_A=0 1 2 3 4 5 6 .... 5457 5458 5459 5460 5461   
* slots_B=5462 5463 5464 5465 ... 10919 10920 10921 10922 10923  
* slots_C=10924 10925 10926 10927 ... 16380 16381 16382 16383  

You can use redis_gen_slots.sh from git@dev.empowerthings.com:tct/aws_devops.git repository as follow:

```bash
slots_A=`./bin/redis_gen_slots.sh 0 5461`
slots_B=`./bin/redis_gen_slots.sh 5462 10923`
slots_C=`./bin/redis_gen_slots.sh 10924 16383`
```

Then you can assign the slots to each master server

```bash
# Assigning first slot range to 0.17
/data/tools/repository/redis-3.2.6/bin/redis-cli -h 192.171.0.17 -p 7000 cluster addslots ${slots_A}

# Assigning second slot range to 0.18
/data/tools/repository/redis-3.2.6/bin/redis-cli -h 192.171.0.18 -p 7000 cluster addslots ${slots_B}

# Assigning second slot range to 0.19
/data/tools/repository/redis-3.2.6/bin/redis-cli -h 192.171.0.19 -p 7000 cluster addslots ${slots_C}
```

Verify proper slot distribution
```bash
iot-user@k5-eu2-rema-a-001 ~ > /data/tools/repository/redis/src/redis-cli -p 7000 cluster slots
1) 1) (integer) 0
   2) (integer) 5461
   3) 1) "192.168.1.233"
      2) (integer) 7000
2) 1) (integer) 10924
   2) (integer) 16383
   3) 1) "192.168.5.109"
      2) (integer) 7000
3) 1) (integer) 5462
   2) (integer) 10923
   3) 1) "192.168.2.106"
      2) (integer) 7000
iot-user@k5-eu2-rema-a-001 ~ > 
```


## 5.4 Adding a Slave of a specific Master

As a rule of thumb, a slave should always be in a different availability zone than
it's master. Thus it is recommended to put all the master in one zone and all the slaves into another.  

Get and note the id of the master you would like to back by looking at the file  

```
root@ip-172-31-14-229 ~ # cat /data/tools/repository/redis/var/etc/id
760c98927bfd218dd03859686a69d4cd1d084717
root@ip-172-31-14-229 ~ # 
```

Of course, since this slave will also become part of the cluster, a peer should also
be provided.


### 5.4.1 Manual Setup

Create a new Master Node as normal and attach it to the cluster.

```
#!/bin/sh
HOSTNAME=k5-ap3-resl-c-001 CLUSTER_PEERS="192.168.23.5:7000" /root/.auto_setup/config_host.sh
```

Then connect to the newly created node and execute:

/data/tools/repository/redis/bin/redis-cli -p 7000 cluster replicate 760c98927bfd218dd03859686a69d4cd1d084717 


After this command has been executed, the current node is now a slave of the master identified by 760c98927bfd218dd03859686a69d4cd1d084717.

### 5.4.2 Automatic

Create a new Master Node and attach it to the cluster as a normal node and provide which node it should be the slave of with SLAVE_OF environment variable in step 2 of AWS Instance creation wizard:

```
#!/bin/sh
HOSTNAME=k5-ap3-resl-c-001 CLUSTER_PEERS="192.168.23.5:7000" SLAVE_OF="760c98927bfd218dd03859686a69d4cd1d084717" /root/.auto_setup/config_host.sh
```

# 6. Minio 

## 6.1 Parameters

```
#
# Port on which to listen for service and inter-cluster sync. 9000 by default.
BIND_PORT

# Either local disks to use when in single mode node or remote disks
# peers when working in cluster mode.
#
# NOTE: In cluster mode, a minimum of 4 nodes are required to support the
#       Code Erasure algorithm for data replication.
#
#    examples:
#         - single mode: /data/tools/repository/minio/var/data
#         - cluster mode: http://192.168.55.83:${BIND_PORT}${data_dir} http://192.168.61.204:${BIND_PORT}${data_dir} http://192.168.66.236:${BIND_PORT}${data_dir} http://192.168.78.73:${BIND_PORT}${data_dir}
#
#          NOTE: In cluster mode, you will have to use single quote ' to
#                surround the value and prevent from the variables to be
#                replaced by their non yet defined values.
# 
DATA_DIR

#
# Access Key and Secret (AWS style). You can use some tools to generate such keys
# like git@dev.empowerthings.com:tct/aws_devops.git/bin/gen_aws_creds
#
MINIO_ACCESS_KEY
MINIO_SECRET_KEY

# Region name of the S3 cluster
MINIO_REGION
```

## 6.2 Starting a standalone Minio Node

```
#!/bin/sh

HOSTNAME="k2-na2-s3-a-001" env="k2" region="na2" type="s3" zone="a" index="001" version="RELEASE.2018-05-16T23-35-33Z" BIND_PORT=8080 MINIO_REGION="us-virginia" MINIO_ACCESS_KEY="0B30TNN4M4Z1VT5G7LAH"  MINIO_SECRET_KEY="sLs+bT8uhe7RQT/sSmWfuijEcKn2DZ32TMy0cSXY" DATA_DIR='${data_dir}'  /root/.auto_setup/config_host.sh
```

This will create a standalone node with empty data.


## 6.3 Starting a Minio Node from a Cluster

Due to some internal redundancy mechanisms, a minimum of 4 nodes is required for a Minio Cluster. Under that number, the cluster won't be able to work.

In order to create a Minio cluster, YOU NEED TO KNOW THE IP ADDRESSES of the 4 nodes in advance as all of the nodes should be listed into the configuration file. 

In AWS, it is possible to pre-assign an IP address. Check AWS documentation for details.

Then start each node one by one with all same configuration as below for example (adjust to your own case):

```
#!/bin/sh

HOSTNAME="k4-na2-s3-a-001"  ETCD_ONBOARDING_URL="https://192.168.49.130:2379/v2/keys/new_onboard_nodes" env="k4" region="na2" type="s3" zone="a" index="001" version="RELEASE.2018-05-16T23-35-33Z" BIND_PORT=8080 MINIO_REGION="us-virginia" MINIO_ACCESS_KEY="0B30TNN4M4Z1VT5G7LAH"  MINIO_SECRET_KEY="sLs+bT8uhe7RQT/sSmWfuijEcKn2DZ32TMy0cSXY" DATA_DIR='http://192.168.55.83:${BIND_PORT}${data_dir} http://192.168.61.204:${BIND_PORT}${data_dir} http://192.168.78.140:${BIND_PORT}${data_dir} http://192.168.78.73:${BIND_PORT}${data_dir}'  /root/.auto_setup/config_host.sh
```

CAUTION: For DATA_DIR, please  make sure to surround by single quote ' to avoid the environment name variable from being replaced by there non defined yet value.

This will create a 4 nodes cluster. You should be able to access any one of the 4 nodes. All should have the exact same image. In case replication is broken (because one of the node is down for example), then the cluster will be READ ONLY: you will be able to read from all the remaining healthy node but won't be able to write new files.

## 6.4 Preparing Buckets

In order to be usable, you will need to create buckets. Buckets is a top level directory playing the role of a mounting point to a file system.

To do that, you can use different S3 clients. We propose to use Minio Client (mc).

We suppose that mc is stored in ~/bin/mc. 

First you have to create a alias. This is required in order to pass along the access and secret keys.

```
./bin/mc config host add s3 http://192.168.61.204:8080 0B30TNN4M4Z1VT5G7LAH sLs+bT8uhe7RQT/sSmWfuijEcKn2DZ32TMy0cSXY
```

Then create buckets:
```
./bin/mc mb  s3/internal
./bin/mc mb  s3/public
./bin/mc mb  s3/protected
```

