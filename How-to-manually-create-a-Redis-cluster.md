# 0. Install eventual dependencies

```bash
yum install rubygems.noarch -y
gem install rubygems-update
update_rubygems
gem install redis -v 3.3.5
```

# 1. Reset cluster

```bash
cd /data/tools/repository/redis/var
./stop.sh
./reset.sh
```

# 2. Start Nodes

```bash
./start.sh
```

# 3. Create Cluster with 3 masters

This is done by attaching 2 nodes to a third one as shown below.  

```bash
../src/redis-trib.rb add-node 127.0.0.1:7001 127.0.0.1:7000
../src/redis-trib.rb add-node 127.0.0.1:7002 127.0.0.1:7000

```

# 4. Generating slots

Use the redis_gen_slots.sh script from aws_devops.git repository to generate the slots:

```bash
slots_A=`./bin/redis_gen_slots.sh 0 5461`
slots_B=`./bin/redis_gen_slots.sh 5462 10923`
slots_C=`./bin/redis_gen_slots.sh 10924 16383`
```

# 5. Assigning Slots to each master

```bash
../src/redis-cli -p 7000 cluster addslots ${slots_A}
../src/redis-cli -p 7001 cluster addslots ${slots_B}
../src/redis-cli -p 7002 cluster addslots ${slots_C}
```

# 6. Identify Master IDs

Identify each Master ID (the big string starting each line).

```bash
../src/redis-cli -p 7000 cluster nodes
ded2cbbac1eb467bb7f2cd9a93cd5c7bd4580581 127.0.0.1:7000 myself,master - 0 0 0 connected 0-5461
b33366320dc5d8af382521f5c8749c7787d65e05 127.0.0.1:7002 master - 0 1547695229587 2 connected 10924-16383
5287b6e4620909baaa613e61c38c054641e09789 127.0.0.1:7001 master - 0 1547695230588 1 connected 5462-10923
```

# 7. Assign Slave to each Master

```bash
../src/redis-trib.rb add-node --slave --master-id ded2cbbac1eb467bb7f2cd9a93cd5c7bd4580581 127.0.0.1:7003 127.0.0.1:7000
../src/redis-trib.rb add-node --slave --master-id 5287b6e4620909baaa613e61c38c054641e09789 127.0.0.1:7004 127.0.0.1:7000
../src/redis-trib.rb add-node --slave --master-id b33366320dc5d8af382521f5c8749c7787d65e05 127.0.0.1:7005 127.0.0.1:7000
``` 

# 8 Checking everything is fine  

You can use **cluster slots** REDIS command to check how each key range is covered:  
 
```bash
root@iot-raffi /data/tools/repository/redis # ./src/redis-cli -p 7000 cluster slots
1) 1) (integer) 5462
   2) (integer) 10923
   3) 1) "127.0.0.1"
      2) (integer) 7001
   4) 1) "127.0.0.1"
      2) (integer) 7004
2) 1) (integer) 10924
   2) (integer) 16383
   3) 1) "127.0.0.1"
      2) (integer) 7005
   4) 1) "127.0.0.1"
      2) (integer) 7002
3) 1) (integer) 0
   2) (integer) 5461
   3) 1) "127.0.0.1"
      2) (integer) 7000
   4) 1) "127.0.0.1"
      2) (integer) 7003

```

In the above output, we can see:  
* Range 5462 - 10923 is covered by 127.0.0.1:7001 and 127.0.0.1:7004.  
* Range 10924 - 16383 is covered by 127.0.0.1:7005 and 127.0.0.1:7002.  
* Range 0 - 5461 is covered by 127.0.0.1:7000 and 127.0.0.1:7003.  


So each range is covered by two nodes. We should be able to sustain the loss of one node.  


# 9. Cluster is ready

From now on, if you kill a master, its corresponding slave is going to take over automatically within few seconds for that covered key range.   

When you start the former master, it will become the new slave for that key range.  



