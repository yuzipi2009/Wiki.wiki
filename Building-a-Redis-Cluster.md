# 1. Pre-requisites

## 1.1 Update system

```bash
yum makecache
yum update --disableexcludes=all -y
export http_proxy=http://10.144.106.132:8678; export https_proxy=http://10.144.106.132:8678; yum update --disableexcludes=all
```

## 1.2 Add a ruby dependency

```bash
yum install rubygems.noarch -y
gem install rubygems-update
update_rubygems
gem install redis -v 3.3.5
```

# 2. Optimize System Performance 

## 2.1. Part 1  
On single node:   

```bash
ulimit -n 1000000; echo 1000000 >/proc/sys/fs/nr_open; 
sysctl -w net.ipv4.tcp_rmem="4096 16384   4194304"; 
sysctl -w net.ipv4.tcp_wmem="4096 16384   4194304";
sysctl -w net.core.wmem_max=212992
sysctl -w net.core.rmem_max=212992
sysctl -w net.ipv4.tcp_moderate_rcvbuf="0"

```

On all nodes:   

```bash
for host in `cat full_node_list.txt`
do 
   echo $host
   ssh $host 'ulimit -n 1000000; echo 1000000 >/proc/sys/fs/nr_open; sysctl -w net.ipv4.tcp_rmem="4096 16384   4194304"; sysctl -w net.ipv4.tcp_wmem="4096 16384   4194304"; sysctl -w net.core.wmem_max=212992; sysctl -w net.core.rmem_max=212992; sysctl -w net.ipv4.tcp_moderate_rcvbuf="0"' 

done
```

## 2.2 Part 2

Append to end of /etc/sysctl.conf  

```bash
fs.nr_open = 1000000
fs.file-max = 1000000
vm.overcommit_memory = 1
```

## 2.3. Part 3

Correct file /etc/security/limits.conf by moving the below line  

```
* hard core 0
```

BEFORE the EOF marker (the original setup put it after the EOF marker as the very last line).  

Add also these two lines before the EOF marker:  
```
*       soft    nofile  1000000
*       hard    nofile  1000000
```

## 2.4 Redis Specific kernel settings
As root:  

```bash
echo never > /sys/kernel/mm/transparent_hugepage/enabled
echo 1024 >/proc/sys/net/core/somaxconn
sysctl vm.overcommit_memory=1
```

Append that same command into /etc/rc.local so that it get executed on each reboot.   

```bash
echo "echo never > /sys/kernel/mm/transparent_hugepage/enabled" >> /etc/rc.local
echo "echo 1024 >/proc/sys/net/core/somaxconn" >>/etc/rc.local
echo "sysctl vm.overcommit_memory=1" >>/etc/rc.local
```

## 2.5. Copy files to all other hosts

```bash
for host in rm001 rm002 rm003 rs001 rs002 rs003; do echo $host; /root/bin/cp_file_to_host.sh $host /etc/sysctl.conf /etc/sysctl.conf; done
for host in rm001 rm002 rm003 rs001 rs002 rs003; do echo $host; /root/bin/cp_file_to_host.sh $host /etc/security/limits.conf /etc/security/limits.conf; done
for host in rm001 rm002 rm003 rs001 rs002 rs003; do echo $host; /root/bin/cp_file_to_host.sh $host /etc/rc.local /etc/rc.local; done

for host in rm001 rm002 rm003 rs001 rs002 rs003; do echo $host; ssh $host 'echo never > /sys/kernel/mm/transparent_hugepage/enabled'; done
for host in rm001 rm002 rm003 rs001 rs002 rs003; do echo $host; ssh $host 'echo 1024 >/proc/sys/net/core/somaxconn'; done
for host in rm001 rm002 rm003 rs001 rs002 rs003; do echo $host; ssh $host 'sysctl vm.overcommit_memory=1'; done
```

# 3. Extract Archive

```bash
mkdir -p /data/tools/repository
``` 
As root:   

```bash
tar -jxf /tmp/redis-3.2.6.tar.bz2 -C /data/tools/repository  
```

# 4. Copy the installation directory in all nodes

```bash
for host in rm001 rm002 rm003 rs001 rs002 rs003; do echo $host; /root/bin/cp_file_to_host.sh $host /data/tools/repository/redis-3.2.6 /data/tools/repository/redis-3.2.6 ; done
```

# 5. Start the servers

```bash
for host in rm001 rm002 rm003 rs001 rs002 rs003; do echo $host; ssh $host '/data/tools/repository/redis-3.2.6/bin/start.sh'; done
```

# 6. Setup the clusters

As root and only on one host:   

```
/data/tools/repository/redis-3.2.6/bin/redis-trib.rb create --replicas 1 192.171.0.22:7000 192.171.0.21:7000 192.171.0.20:7000 192.171.0.19:7000 192.171.0.18:7000 192.171.0.17:7000 
```

NOTE: Hostnames are not supported in last command. Only IP addresses should be provided.     


In case you get following error:  "ERR Slot xxx is already busy (Redis::CommandError)"    

Just execute the below command first:    
```
/data/tools/repository/redis-3.2.6/bin/redis-cli -h 192.171.0.22 -p 7000 cluster reset soft
/data/tools/repository/redis-3.2.6/bin/redis-cli -h 192.171.0.21 -p 7000 cluster reset soft
/data/tools/repository/redis-3.2.6/bin/redis-cli -h 192.171.0.20 -p 7000 cluster reset soft
/data/tools/repository/redis-3.2.6/bin/redis-cli -h 192.171.0.19 -p 7000 cluster reset soft
/data/tools/repository/redis-3.2.6/bin/redis-cli -h 192.171.0.18 -p 7000 cluster reset soft
/data/tools/repository/redis-3.2.6/bin/redis-cli -h 192.171.0.17 -p 7000 cluster reset soft
```

# 7. Useful commands

## 7.1 Cluster Info

```
192.168.55.222:7000> cluster info
cluster_state:ok
cluster_slots_assigned:16384
cluster_slots_ok:16384
cluster_slots_pfail:0
cluster_slots_fail:0
cluster_known_nodes:6
cluster_size:3
cluster_current_epoch:4
cluster_my_epoch:4
cluster_stats_messages_sent:22480916
cluster_stats_messages_received:18321644
192.168.55.222:7000>
```

## 7.2 Cluster Nodes


``` 
192.168.55.222:7000> cluster nodes
a48e62a62f548223c382e3115b52e94187266791 192.168.56.80:7000 slave,fail 67f8d4646badda7779ec096e1a090a7ef0a7dfdf 1531417220548 1531417218145 1 connected
7eeaf8814ad7743fd3279f4092962e5c6c93f75c 192.168.55.222:7000 myself,master - 0 0 4 connected 0-5461
0c8fb7a53dc9d092b24e306d816173e4b989be1f 192.168.52.111:7000 master - 0 1538504863198 2 connected 10924-16383
cf38ec4afdd4fd8b568a2e0f4f4f438b4cf2508e 192.168.60.243:7000 slave,fail 0c8fb7a53dc9d092b24e306d816173e4b989be1f 1531417222051 1531417219547 2 connected
67f8d4646badda7779ec096e1a090a7ef0a7dfdf 192.168.48.46:7000 master - 0 1538504862698 1 connected 5462-10923
2b7a9d90199b3e734fb263da59c4ef8dd76a3e38 192.168.62.151:7000 slave,fail 7eeaf8814ad7743fd3279f4092962e5c6c93f75c 1531417221550 1531417219048 4 connected
192.168.55.222:7000> 
```

## 7.3 Remove a node from cluster  

### 7.3.1 A slave 





## 7.4 Upgrade redis version from 3.2.6 to 4.0.14

I will use  Preprod redis  as an example, 3 master and 3 slave， update redis version from 3.2.6 to 4.0.14, suppose one slave node is "slave A" and its master node is "master A".

The basic procedure on one node is:

*  1. Stop Slave A(ver3) 
*  2. Copy the var dir of ver3 to ver4
*  3. Start Slave A (ver4)
 
Do top 3 steps on 3 slave, then do same on 3 masters


### 7.4.1  compile redis 4.0.14 from source (on your local computer)

```
make
yum install tcl
make test
make install
cp src/redis-trib.rb bin
```
You will get a bin directory after compile. 

### 7.4.2  Create directory and files (on all nodes)

```bash
cd /data/tools/repository/
mkdir  redis_4.0.14/

# copy new bin directory
cp -r bin/ redis_4.0.14/

# create conf and var directoy  
cd /data/tools/repository/redis-4.0.14
mkdir conf 
```

Create conf file:
```
cd /data/tools/repository/redis-4.0.14/conf
vi redis.conf 
```
```conf
port 7000
cluster-enabled yes
cluster-config-file nodes.conf
cluster-node-timeout 5000
cluster-require-full-coverage yes
cluster-slave-validity-factor 0  # set to 0 will make slave always try to failover to master if master down
appendonly yes
protected-mode no
maxmemory 5GB #if dump.rdb larger than 3GB, add this line
```
```
chown -R root: conf/
chmod 644 conf/redis.conf
```
**Note: in the previous version, I link the conf and var directory of 3.x to 4.x, this is WRONG, we can't let 3.x and 4.x use the same db file, because if we do rollback to 4.x when upgrade 4.x failed, redis-3 can't handle/read the 4.x version daatabase(dump.rdb). **

### 7.4.3 Upgrade salve (on slave nodes one by one)

```bash
/data/tools/repository/redis-3.2.6/bin/stop.sh && cp -rp /data/tools/repository/redis-3.2.6/var/ /data/tools/repository/redis-4.0.14/ && chown -R redis:  /data/tools/repository/redis-4.0.14/var && /data/tools/repository/redis-4.0.14/bin/start.sh
```
**Note: Copy the var directory of 3.x to 4.x**.

You should notice that the cluster stat of this node is down now because version 3.x and 4.x can't form a cluster so that we can't do a failover on slave.

Error message that a 3.x master can't sync with a 4.x slave due to different protocol bus :
```
Connecting to MASTER 192.168.67.200:7000
MASTER <-> SLAVE sync started
Non blocking connect for SYNC fired the event.
Master replied to PING, replication can continue...
Trying a partial resynchronization (request d593c7964fef2da590fd1496930d9af318d6627f:154037).
Full resync from master: 4c873f9cff707d2cf3d8594108df26435e5ed33b:0
Discarding previously cached master state.
MASTER <-> SLAVE sync: receiving 11866 bytes from master
MASTER <-> SLAVE sync: Flushing old data
MASTER <-> SLAVE sync: Loading DB in memory
MASTER <-> SLAVE sync: Finished with success
Background append only file rewriting started by pid 15626
AOF rewrite child asks to stop sending diffs.
Parent agreed to stop sending diffs. Finalizing AOF...
Concatenating 0.00 MB of AOF diff received from parent.
SYNC append only file rewrite performed
AOF rewrite: 0 MB of memory used by copy-on-write
Background AOF rewrite terminated with success
Residual parent diff successfully flushed to the rewritten AOF (0.00 MB)
Background AOF rewrite finished successfully
Bad message length or signature received from Cluster bus.
```

### 7.4.4 Upgrade master (the same as upgrade slave)

```bash
/data/tools/repository/redis-3.2.6/bin/stop.sh && cp -rp /data/tools/repository/redis-3.2.6/var/ /data/tools/repository/redis-4.0.14/ && chown -R redis:  /data/tools/repository/redis-4.0.14/var && /data/tools/repository/redis-4.0.14/bin/start.sh
```

The new cluster with 6 redis-4.0.14 nodes is established.

**Note1: Due to no failover, there will be a service interruption after stop master.** 

**A very important Note2: Do confirm redis 4.x is reading the correct dump.rdb after upgrade using ```lsof -p <pid>``` command.**

**Note3: if the dump.rdb is larger than 3GB, you may meet below errors when redis4 load ver3 dump.rdb, just add one line in conf file: ```maxmemory 5GB```.**
```
(error) LOADING Redis is loading the dataset in memory
```

## 7.5 How to removed a failed node and add it into cluster again

### 7.5.1 delete the node

run below on a master node:

```bash
./redis-trib.rb del-node 192.168.65.240:7000 93a60fc44f6b371a152fa10a33fe8b2f67e5882b
```
sometimes the node stat is "noaddr" without showing ip, then run below on all nodes except the failed node itsef. 

```bash
/bin/redis-cli -p 7000 cluster forget <node id>
```
### 7.5.2 add the node to the cluster

#### 7.5.2.1  Add a master

* Flush its data and slots

```bash
./redis-cli -h 10.81.74.155 -p 7000 flushall
./redis-cli -h 10.81.74.155 -p 7000 cluster reset soft
```

* Add to cluster 

```bash
./redis-trib.rb add-node <new IP>:<port> <another master IP>:<Port>
```

* Allocate slots

```
./redis-trib.rb reshard <IP>:<Port>
```

#### 7.5.2.2 Add a slave 

Flush its data and slots

```bash
./redis-cli -h 10.81.74.155 -p 7000 flushall
```

No need to reset a slave because a slave doesn't have slots, it is read-only.

* Add to cluster 

```bash
./redis-trib.rb add-node --slave --master-id f7424bf6f3b80d940c2f529cd429fd44b080d05e 192.168.65.240:7000 192.168.67.200:7000
```

Explain:
```
./redis-trib.rb add-node --slave --master-id <its master ID> <new slave IP> <any other one master IP in the cluster>
```

* Example: 

```bash
root@k4-na2-resl-c-001 /data/tools/repository/redis-4.0.14/bin # ./redis-trib.rb add-node --slave --master-id f7424bf6f3b80d940c2f529cd429fd44b080d05e 192.168.65.240:7000 192.168.67.200:7000 

>>> Adding node 192.168.65.240:7000 to cluster 192.168.67.200:7000
>>> Performing Cluster Check (using node 192.168.67.200:7000)
M: 47948602974fe8dde2118444c8a18097fdc11e63 192.168.67.200:7000
   slots:10923-16383 (5461 slots) master
   1 additional replica(s)
M: 0fafee4f654579436ed40c7065bae6dcdce8d1f8 192.168.54.19:7000
   slots:0-5460 (5461 slots) master
   1 additional replica(s)
S: a65776a0306baef7c03a6f654828c734034fe25b 192.168.52.220:7000
   slots: (0 slots) slave
   replicates 0fafee4f654579436ed40c7065bae6dcdce8d1f8
M: f7424bf6f3b80d940c2f529cd429fd44b080d05e 192.168.52.25:7000
   slots:5461-10922 (5462 slots) master
   0 additional replica(s)
S: 093e0642aa213c988fc7f8820bffcdb53585b361 192.168.65.27:7000
   slots: (0 slots) slave
   replicates 47948602974fe8dde2118444c8a18097fdc11e63
[OK] All nodes agree about slots configuration.
>>> Check for open slots...
>>> Check slots coverage...
[OK] All 16384 slots covered.
>>> Send CLUSTER MEET to node 192.168.65.240:7000 to make it join the cluster.
Waiting for the cluster to join.
>>> Configure node as replica of 192.168.52.25:7000.
[OK] New node added correctly.
```


## 7.6 How to migrate redis cluster to new nodes

### 7.6.1 Prepare new nodes

#### 7.6.1.1 Install ruby dependency

```bash
yum install rubygems.noarch -y
gem install rubygems-update
update_rubygems
gem install redis
```
Then start redis on new nodes(6)

#### 7.6.1.2 Network

Run below command on old nodes and make sure be able to connect
```bash
telnet <new node ip> 7000
```

### 7.6.2 Confirm current nodes status of cluster
```Run this on any old node```

Example：
```bash
root@k3-na2-rema-a-002 /data/tools/repository/redis-4.0.14/bin # ./redis-cli -p 7000 cluster nodes
c09b115a2ba6112058880fcd9678770e36fc33b3 172.31.64.20:7000@17000 slave 912f189e52423929a4165511a4b66023d2a58f4b 0 1594194090034 18 connected
912f189e52423929a4165511a4b66023d2a58f4b 172.31.19.72:7000@17000 myself,master - 0 1594194090000 18 connected 5462-10923
8edfc24ca22bcbdec995de17e26a37ad18d3bc0f 172.31.67.54:7000@17000 master - 0 1594194091000 13 connected 10924-16383
a4f5933d3f39f1c685c92c2fe04e433e915ce0b0 172.31.7.205:7000@17000 slave 8edfc24ca22bcbdec995de17e26a37ad18d3bc0f 0 1594194089533 13 connected
db665dcb96ad6de3954c8529723518c32ac114b3 172.31.65.58:7000@17000 master - 0 1594194089000 16 connected 0-5461
8dbfc503ba67c5384c8ea5c9a5f999cee00c0ecf 172.31.6.181:7000@17000 slave db665dcb96ad6de3954c8529723518c32ac114b3 0 1594194091036 16 connected

```


### 7.6.3 Delete slave nodes (old nodes) from cluster
According to the result of ```cluster node```, do below on any master node and delete slaves one by one 

```bash
./redis-trib.rb del-node <slave ip> <slave node id>
```

Example：
```bash
root@k3-na2-resl-c-001 /data/tools/repository/redis-4.0.14/bin # ./redis-trib.rb del-node 172.31.64.20:7000 c09b115a2ba6112058880fcd9678770e36fc33b3
>>> Removing node c09b115a2ba6112058880fcd9678770e36fc33b3 from cluster 172.31.64.20:7000
>>> Sending CLUSTER FORGET messages to the cluster...
>>> SHUTDOWN the node.
```
```Note: this command will shoutdown the slave node```



### 7.6.4 Add new slave (new nodes) to the cluster
Do below on any master node and add 3 new slave one by one.

```bash
./redis-trib.rb add-node --slave --master-id <master node id> <new slave:port> <any other master ip:port>
```
```bash
root@k3-na2-resl-c-001 /data/tools/repository/redis-4.0.14/bin # ./redis-trib.rb add-node --slave --master-id 912f189e52423929a4165511a4b66023d2a58f4b 172.31.31.51:7000  172.31.67.54:7000
>>> Adding node 172.31.31.51:7000 to cluster 172.31.67.54:7000
>>> Performing Cluster Check (using node 172.31.67.54:7000)
M: 8edfc24ca22bcbdec995de17e26a37ad18d3bc0f 172.31.67.54:7000
   slots:10924-16383 (5460 slots) master
   1 additional replica(s)
M: 912f189e52423929a4165511a4b66023d2a58f4b 172.31.19.72:7000
   slots:5462-10923 (5462 slots) master
   0 additional replica(s)
S: b3cc0896f13a23ddb490a984de75325036ddf789 172.31.24.9:7000
   slots: (0 slots) slave
   replicates 8edfc24ca22bcbdec995de17e26a37ad18d3bc0f
S: 4e0d9d8e1a4d95d60dde9e2ff7016bf77387f82a 172.31.26.220:7000
   slots: (0 slots) slave
   replicates db665dcb96ad6de3954c8529723518c32ac114b3
M: db665dcb96ad6de3954c8529723518c32ac114b3 172.31.65.58:7000
   slots:0-5461 (5462 slots) master
   1 additional replica(s)
[OK] All nodes agree about slots configuration.
>>> Check for open slots...
>>> Check slots coverage...
[OK] All 16384 slots covered.
>>> Send CLUSTER MEET to node 172.31.31.51:7000 to make it join the cluster.
Waiting for the cluster to join.
>>> Configure node as replica of 172.31.19.72:7000.
[OK] New node added correctly.
```
### 7.6.5 Failover slave (new nodes) to master
Do below on 3 new slave nodes.

```bash
./redis-cli -p 7000 cluster failover
```
```Note: the new slave nodes will become master after this step```

### 7.6.6 Delete slave nodes (old master nodes) from cluster 
The same as "7.6.3".

```Note: old cluster nodes(6) will completely removed from cluster after this step```

### 7.6.7 Add new slave (new nodes) to cluster
The same as  "7.6.4".

```Note: the new nodes(6) will completely join the new cluster after this step```


### 7.6.8 Restart FE with new redis configuration

