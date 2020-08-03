# 1 References  

[1] Secure Native Authentication (https://docs.datastax.com/en/cassandra/3.0/cassandra/configuration/secureConfigNativeAuth.html)

[2] Update Keyspace Replication Factor (https://docs.datastax.com/en/cql/3.3/cql/cql_using/useUpdateKeyspaceRF.html)

[3] Java Keystore (https://docs.oracle.com/javase/6/docs/technotes/guides/security/jsse/JSSERefGuide.html#CreateKeystore)

[4] Cassandra Operation Documentation (http://cassandra.apache.org/doc/latest/operating/security.html)

[5] Cassandra Security Feature Walkthrough (https://blog.pythian.com/cassandra-3-9-security-feature-walk/)

[6] Best Practice for Running Cassandra in EC2 (https://aws.amazon.com/blogs/big-data/best-practices-for-running-apache-cassandra-on-amazon-ec2/)

[7] VPC Peering for Inter-Region VPC Synchronization (https://aws.amazon.com/answers/networking/aws-multiple-region-multi-vpc-connectivity/)

[8] Cassandra Best Practice (from Datastax) https://www.datastax.com/wp-content/uploads/2014/04/WP-DataStax-Enterprise-Best-Practices.pdf

[9] NTP Installation Procedure on CentOS 7 (https://www.tecmint.com/install-ntp-server-in-centos/)

[10] Amazon Best Practice on running Cassandra in EC2 (https://d1.awsstatic.com/whitepapers/Cassandra_on_AWS.pdf)

# 2 Download packages

## 2.1  Get JRE 1.8

Download latest 1.8 JRE  (1.8.0_162 at the time writing this doc)

## 2.2 Download latest cassandra 

We are using version 3.11.2 at the time writing this doc.

# 3 New AWS Instance

## 3.1 Setup an NTP Server

**NOTE: This section is no more required as the Linux Amazon image already synchronize its time with Amazon time servers. Kept for reference.**

Below is a summary of [9]. Refer to it for more details.  

Synchronized Time is Critical for a cluster like Cassandra.  

* Step 1: Create a new instance

Use the latest customized AMI ("CentOS 7.4.1708 - 20171206_184600" ami-f8781b82) to create a new m4.large instance.  

Give it the name kaios3-ntp.  

As we may accept the NTP server to go temporary down, we will only use one instance for the time being. We may change strategy later on.  

We will have one single NTP server in each region.  

Create its own Security Group kaios3-ntp where you will open the following:  
```
SSH  TCP/22   from Gateway
NTP  UDP/123  from Cassandra Security Group
NTP  UDP/123  from DL Security Group
NTP  UDP/123  from LL Security Group
NTP  UDP/123  from FE Security Group
...
...
```


* Step 2: Configure NTP


```config
driftfile /var/lib/ntp/drift

restrict default nomodify notrap nopeer noquery
restrict 127.0.0.1
restrict ::1
restrict 172.31.0.0 netwask 255.255.0.0 nomodify notrap

server 0.north-america.pool.ntp.org
server 1.north-america.pool.ntp.org
server 2.north-america.pool.ntp.org
server 3.north-america.pool.ntp.org

# Enable writing of statistics records.
#statistics clockstats cryptostats loopstats peerstats

logfile /var/log/ntp.log

includefile /etc/ntp/crypto/pw
keys /etc/ntp/keys

disable monitor
```


* Step 3: Restart the NTP server

```bash
systemctl restart ntpd.service
```

And check that the configuration has been properly taken into consideration (the log file should now be available in /var/log/ntp.log)

```bash
root@kaios3-ntp ~ # cat /var/log/ntp.log 
21 Apr 17:01:33 ntpd[1237]: ntp_io: estimated max descriptors: 1024, initial socket boundary: 16
21 Apr 17:01:33 ntpd[1237]: Listen and drop on 0 v4wildcard 0.0.0.0 UDP 123
21 Apr 17:01:33 ntpd[1237]: Listen and drop on 1 v6wildcard :: UDP 123
21 Apr 17:01:33 ntpd[1237]: Listen normally on 2 lo 127.0.0.1 UDP 123
21 Apr 17:01:33 ntpd[1237]: Listen normally on 3 eth0 172.31.10.204 UDP 123
21 Apr 17:01:33 ntpd[1237]: Listen normally on 4 lo ::1 UDP 123
21 Apr 17:01:33 ntpd[1237]: Listen normally on 5 eth0 fe80::8ab:27ff:fe77:6740 UDP 123
21 Apr 17:01:33 ntpd[1237]: Listening on routing socket on fd #22 for interface updates
21 Apr 17:01:33 ntpd[1237]: 0.0.0.0 c016 06 restart
21 Apr 17:01:33 ntpd[1237]: 0.0.0.0 c012 02 freq_set kernel 0.000 PPM
21 Apr 17:01:33 ntpd[1237]: 0.0.0.0 c011 01 freq_not_set
root@kaios3-ntp ~ # 
```

From now on this server can be used as time reference for all other servers in our cluster.  


## 3.2 Create a Cassandra AMI

In order to make the operation easier, we are going to use AMI to help us creating ready to use images for new instances.  

### 3.2.1 Step 1: Instantiate a new instance   

Select a recent Amazon AMI because we need a kernel that will support ephemeral SSD drivers (our custom CentOS AMI won't or is not optimized for it).    

At the time writing this doc, we used  "Amazon Linux AMI 2017.09.1 (HVM), SSD Volume Type " with ami-1853ac65.    

[6] recommends using i3.xlarge: 4 Cores / 30.5 GB RAM because it has 1 x 950 NVMe SSD local storage which are preferred over EBS storage (EBS storage competes with network access) and has a network card of 10 Gb/s.    

All i3 instance family will provide the best performance for Cassandra.   


### 3.2.2 Step 2: Update / install required packages / remove unnecessary packages

* Update system:  
```
yum -y update
```

* Install jemalloc (to avoid/minimize memory fragmentation)
```
yum install jemalloc.x86_64
```

* Install JNA (Java Native Access) for performance boost of Cassandra
```
yum install jna.x86_64
```

### 3.2.3 Step 3: Create users

```
useradd iot-user
useradd cassandra
useradd cassadmin
```

Modify the .bashrc of /root/.bashrc   

```bash
# .bashrc

# User specific aliases and functions

alias rm='rm -i'
alias cp='cp -i'
alias mv='mv -i'

# Source global definitions
if [ -f /etc/bashrc ]; then
	. /etc/bashrc
fi

alias lt='ls -alt --color=tty'
alias ll='ls -al --color=tty'
alias psl='ps -H -e -o user -o pid -o ppid -o pcpu -o pmem -o tty -o s -o stime -o time -o args'
alias pst='pstree -panu'
alias which='type'

# Command Line Prompt format (know the host and the path)
export PS1="\u@\h \w # "

# Making sure there is no side effects due to LD_LIBRARY_PATH
unset LD_LIBRARY_PATH

umask 0027

# Use this way of sorting files when doing 'ls'
#export LANG=C
export LANG=en_US.UTF-8
export JAVA_HOME=/data/tools/repository/java
export PATH=$JAVA_HOME/bin:$PATH
```

Modify the bashrc of /home/iot-user/.bashrc   

```bash
# .bashrc

# Source global definitions
if [ -f /etc/bashrc ]; then
	. /etc/bashrc
fi

# User specific aliases and functions

alias lt='ls -alt --color=tty'
alias ll='ls -al --color=tty'
alias psl='ps -H -e -o user -o pid -o ppid -o pcpu -o pmem -o tty -o s -o stime -o time -o args'
alias pst='pstree -panu'
alias which='type'

# Command Line Prompt format (know the host and the path)
export PS1="\u@\h \w > "

# Making sure there is no side effects due to LD_LIBRARY_PATH
unset LD_LIBRARY_PATH

umask 0027

# Use this way of sorting files when doing 'ls'
export LANG=C
```


/home/cassandra/.bashrc and /home/cassadmin/.bashrc    

```bash
# .bashrc

# Source global definitions
if [ -f /etc/bashrc ]; then
	. /etc/bashrc
fi

# User specific aliases and functions

alias lt='ls -alt --color=tty'
alias ll='ls -al --color=tty'
alias psl='ps -H -e -o user -o pid -o ppid -o pcpu -o pmem -o tty -o s -o stime -o time -o args'
alias pst='pstree -panu'
alias which='type'

# Command Line Prompt format (know the host and the path)
export PS1="\u@\h \w > "

# Making sure there is no side effects due to LD_LIBRARY_PATH
unset LD_LIBRARY_PATH

umask 0027

# Use this way of sorting files when doing 'ls'
#export LANG=C
export LANG=en_US.UTF-8
export JAVA_HOME=/data/tools/repository/java
export PATH=$JAVA_HOME/bin:$PATH
```

### 3.2.4 Step 4: Make iot-user and cassadmin superadmin

Remove ec2-user from wheel group and add iot-user and cassadmin instead.

Edit /etc/group and change the line with wheel group as below:

```
wheel:x:10:iot-user,cassadmin
```


Copy the public key of gateway servers into the authorized_keys file of both accounts:

```
echo "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQCHJUl8QfIcQ8FIGvjFtAjre6k7wnQGAffIPERFJcEvmx5vLtcR0qLpFsfhAq+io2GXhpKUjlsnY68+KstO9FdrBJNfGgbPlrP9QA9WhLiE4ojnu9aEpkH2jLQxcTq08T4KEgVn0yFK0VwpbDvexg4FFPEcWJgSPswunl/x0TmaAojE4f8bkCjw3hollgg0TRlnG2eRcrW9mEK/Q/WDrUxihaPpQ7hRlehQ+GazP2uVh03O6XCzOsrqGJDYL22NBeSW3ZbHtlwuM6ZIyNeYTmdxoBlIPBEFECDqhlrF4VfJnqY5Vo5buCiPZmA3LMnAL9L3wwG39H06mjZwsKrN8RQF Gatekeeper" >>/home/iot-user/.ssh/authorized_keys

echo "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQCHJUl8QfIcQ8FIGvjFtAjre6k7wnQGAffIPERFJcEvmx5vLtcR0qLpFsfhAq+io2GXhpKUjlsnY68+KstO9FdrBJNfGgbPlrP9QA9WhLiE4ojnu9aEpkH2jLQxcTq08T4KEgVn0yFK0VwpbDvexg4FFPEcWJgSPswunl/x0TmaAojE4f8bkCjw3hollgg0TRlnG2eRcrW9mEK/Q/WDrUxihaPpQ7hRlehQ+GazP2uVh03O6XCzOsrqGJDYL22NBeSW3ZbHtlwuM6ZIyNeYTmdxoBlIPBEFECDqhlrF4VfJnqY5Vo5buCiPZmA3LMnAL9L3wwG39H06mjZwsKrN8RQF Gatekeeper" >>/home/cassadmin/.ssh/authorized_keys

```

Finally, as root, use 'visudo' to allow passwordless sudo for wheel group:
(just uncomment the below line)

```
%wheel  ALL=(ALL)       NOPASSWD: ALL
```

### 3.2.5 Step 5: Special Configuration of cassadmin user   

The user cassandra will ONLY be used to run Cassandra process. It should not have any particular rights and should NOT be able to login and have an non set password.   

The user cassadmin will be used to administrate the Cassandra cluster and will have the right to access Cassandra database. To simplify management, we are going to setup a passwordless access to Cassandra database for this user while still adhering to some security standards provided by Cassandra.   

Create /home/cassadmin/.cassandra/cqlshrc with below content:  

```config
[authentication]
username = kaiadmin
password = xxxxxxxxxxxxxxxxxxx

[connection]
hostname = 172.31.24.160
port = 9042

[csv]
field_size_limit = 1000000000
```

Make sure this file is not readable except for cassadmin itself:

```
chmod 600 /home/cassadmin/.cassandra/cqlshrc
chmod 700 /home/cassadmin/.cassandra
chmod 700 /home/cassadmin/
```

From now own, each time an access is required in Cassandra database, just switch to cassadmin user and run cqlsh {ip address} WITHOUT using login and password.   


### 3.2.6 Step 6: Create partition on ephemeral storage  

The ephemeral storage is mapped to /dev/nvme0n1 device when using i3.xlarge instance type. Create a new partition with fdisk, format it with ext4 and map it on /data.   

Create partition:   

```bash
root@ip-172-31-4-81 ~ # fdisk /dev/nvme0n1
Welcome to fdisk (util-linux 2.23.2).

Changes will remain in memory only, until you decide to write them.
Be careful before using the write command.

Device does not contain a recognized partition table
Building a new DOS disklabel with disk identifier 0x63e59337.

Command (m for help): p

Disk /dev/nvme0n1: 950.0 GB, 950000000000 bytes, 1855468750 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disk label type: dos
Disk identifier: 0x63e59337

        Device Boot      Start         End      Blocks   Id  System

Command (m for help): n
Partition type:
   p   primary (0 primary, 0 extended, 4 free)
   e   extended
Select (default p): p
Partition number (1-4, default 1): 1
First sector (2048-1855468749, default 2048): 
Using default value 2048
Last sector, +sectors or +size{K,M,G} (2048-1855468749, default 1855468749): 
Using default value 1855468749
Partition 1 of type Linux and of size 884.8 GiB is set

Command (m for help): p

Disk /dev/nvme0n1: 950.0 GB, 950000000000 bytes, 1855468750 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disk label type: dos
Disk identifier: 0x63e59337

        Device Boot      Start         End      Blocks   Id  System
/dev/nvme0n1p1            2048  1855468749   927733351   83  Linux

Command (m for help): w
The partition table has been altered!

Calling ioctl() to re-read partition table.
Syncing disks.
root@ip-172-31-4-81 ~ # 
```

Format the new partition:   

```bash
root@ip-172-31-4-81 ~ # mkfs.ext4 /dev/nvme0n1p1
mke2fs 1.42.12 (29-Aug-2014)
Discarding device blocks: done                            
Creating filesystem with 231933337 4k blocks and 57991168 inodes
Filesystem UUID: ad65707b-f9c0-4115-a85c-5468a12677f1
Superblock backups stored on blocks: 
	32768, 98304, 163840, 229376, 294912, 819200, 884736, 1605632, 2654208, 
	4096000, 7962624, 11239424, 20480000, 23887872, 71663616, 78675968, 
	102400000, 214990848

Allocating group tables: done                            
Writing inode tables: done                            
Creating journal (32768 blocks): done
Writing superblocks and filesystem accounting information: done     

root@ip-172-31-4-81 ~ #
```

Mount on /data   

```bash
root@ip-172-31-4-81 ~ # mkdir /data 
root@ip-172-31-4-81 ~ # echo "/dev/nvme0n1p1      /data     ext4      rw,noatime   0 0"  >>/etc/fstab
root@ip-172-31-4-81 ~ # mount /data
```

### 3.2.7 Step 7: Install JRE and Cassandra   

 Extract JRE and Cassandra and create symbolic links as shown below:  

```
/data/tools/repository  
                     L  apache-cassandra   ->  apache-cassandra-3.11.2  
                     L  apache-cassandra-3.11.2  
                     L  java   ->   jre1.8.0_162  
                     L  jre1.8.0_162  
```
  
NOTE: apache-cassandra and java are symbolic links to the actual version.   


Adjust File system rights

As root:  

```bash
cd /data/tools/repository
chown -R root: .
cd apache-cassandra
mkdir data logs
chown cassandra: data logs 
```


### 3.2.8 Step 8: Modify conf/cassandra.yaml


NOTE:
- We activated the data encryption on disk with some keys to be created later on
- We named our cluster 'KAIOS_STAGE'
- We didn't provided any seed yet
- The config has been setup to auto-bootstrap


```config
cluster_name: 'KAIOS_STAGE'

num_tokens: 256

# See http://wiki.apache.org/cassandra/HintedHandoff
# May either be "true" or "false" to enable globally
hinted_handoff_enabled: true

max_hint_window_in_ms: 10800000 # 3 hours
hinted_handoff_throttle_in_kb: 1024
max_hints_delivery_threads: 2
hints_flush_period_in_ms: 10000
max_hints_file_size_in_mb: 128

# Maximum throttle in KBs per second, total. This will be
# reduced proportionally to the number of nodes in the cluster.
batchlog_replay_throttle_in_kb: 1024

authenticator: PasswordAuthenticator
authorizer: org.apache.cassandra.auth.CassandraAuthorizer 
role_manager: CassandraRoleManager
roles_validity_in_ms: 2000

permissions_validity_in_ms: 2000
credentials_validity_in_ms: 2000

partitioner: org.apache.cassandra.dht.Murmur3Partitioner

cdc_enabled: false
disk_failure_policy: stop
commit_failure_policy: stop
prepared_statements_cache_size_mb:
key_cache_size_in_mb:
key_cache_save_period: 14400

row_cache_size_in_mb: 0
row_cache_save_period: 0
counter_cache_size_in_mb:
counter_cache_save_period: 7200
commitlog_sync: periodic
commitlog_sync_period_in_ms: 10000
commitlog_segment_size_in_mb: 32

seed_provider:
    - class_name: org.apache.cassandra.locator.SimpleSeedProvider
      parameters:
          - seeds: ""

concurrent_reads: 32
concurrent_writes: 32
concurrent_counter_writes: 32

concurrent_materialized_view_writes: 32
memtable_allocation_type: heap_buffers
index_summary_capacity_in_mb:
index_summary_resize_interval_in_minutes: 60

trickle_fsync: false
trickle_fsync_interval_in_kb: 10240

# TCP port, for commands and data
# For security reasons, you should not expose this port to the internet.  Firewall it if needed.
storage_port: 7000

# Set listen_address OR listen_interface, not both. Interfaces must correspond
# to a single address, IP aliasing is not supported.
listen_interface: eth0
listen_interface_prefer_ipv6: false
start_native_transport: true
native_transport_port: 9042

# Whether to start the thrift rpc server.
start_rpc: false

# port for Thrift to listen for clients on
rpc_port: 9160

# enable or disable keepalive on rpc/native connections
rpc_keepalive: true

rpc_server_type: sync

# Frame size for thrift (maximum message length).
thrift_framed_transport_size_in_mb: 15
incremental_backups: false

snapshot_before_compaction: false
auto_snapshot: true

column_index_size_in_kb: 64
column_index_cache_size_in_kb: 2
compaction_throughput_mb_per_sec: 16
sstable_preemptive_open_interval_in_mb: 50

# How long the coordinator should wait for read operations to complete
read_request_timeout_in_ms: 5000

# How long the coordinator should wait for seq or index scans to complete
range_request_timeout_in_ms: 10000

# How long the coordinator should wait for writes to complete
write_request_timeout_in_ms: 2000

# How long the coordinator should wait for counter writes to complete
counter_write_request_timeout_in_ms: 5000

# How long a coordinator should continue to retry a CAS operation
# that contends with other proposals for the same row
cas_contention_timeout_in_ms: 1000

# How long the coordinator should wait for truncates to complete
# (This can be much longer, because unless auto_snapshot is disabled
# we need to flush first so we can snapshot before removing the data.)
truncate_request_timeout_in_ms: 60000

# The default timeout for other, miscellaneous operations
request_timeout_in_ms: 10000

# How long before a node logs slow queries. Select queries that take longer than
# this timeout to execute, will generate an aggregated log message, so that slow queries
# can be identified. Set this value to zero to disable slow query logging.
slow_query_log_timeout_in_ms: 500

cross_node_timeout: false

endpoint_snitch: GossipingPropertyFileSnitch

dynamic_snitch_update_interval_in_ms: 100 
dynamic_snitch_reset_interval_in_ms: 600000
dynamic_snitch_badness_threshold: 0.1
request_scheduler: org.apache.cassandra.scheduler.NoScheduler

# RS - 2018/04/20 
# Not enable due to operation resource limitation. It require a lot of man power
# to manage all the certificates and put some additional burden in properly setting
# up Fully Qualified Domain Name for each machine which we cannot afford for the time
# being. We have no choice but postpone the activation of this feature.

server_encryption_options:
    internode_encryption: none
    keystore: conf/.keystore
    keystore_password: xxxxxxxxxxxxx
    truststore: conf/.truststore
    truststore_password: xxxxxxxxxxxxxx
    # More advanced defaults below:
    protocol: TLS
    algorithm: SunX509
    store_type: JKS
    cipher_suites: [TLS_RSA_WITH_AES_128_CBC_SHA,TLS_RSA_WITH_AES_256_CBC_SHA,TLS_DHE_RSA_WITH_AES_128_CBC_SHA,TLS_DHE_RSA_WITH_AES_256_CBC_SHA,TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA,TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA]
    require_client_auth: false
    require_endpoint_verification: false

# enable or disable client/server encryption.
client_encryption_options:
    enabled: false
    # If enabled and optional is set to true encrypted and unencrypted connections are handled.
    optional: false
    keystore: conf/.keystore
    keystore_password: xxxxxxxxxxxxxx


# Enable or disable tcp_nodelay for inter-dc communication.
# Disabling it will result in larger (but fewer) network packets being sent,
# reducing overhead from the TCP protocol itself, at the cost of increasing
# latency if you block for cross-datacenter responses.
inter_dc_tcp_nodelay: false

# TTL for different trace types used during logging of the repair process.
tracetype_query_ttl: 86400
tracetype_repair_ttl: 604800

enable_scripted_user_defined_functions: false

windows_timer_interval: 1

# Encryption of data on disk
transparent_data_encryption_options:
    enabled: true
    chunk_length_kb: 64
    cipher: AES/CBC/PKCS5Padding
    key_alias: cass_stage
    # CBC IV length for AES needs to be 16 bytes (which is also the default size)
    iv_length: 16
    key_provider: 
      - class_name: org.apache.cassandra.security.JKSKeyProvider
        parameters: 
          - keystore: conf/.keystore
            keystore_password: ew2IuVF5Fmh-qPf6EfpO
            store_type: JCEKS
            key_password: A2bECnpKU-bVmseMuXGo


#####################
# SAFETY THRESHOLDS #
#####################

tombstone_warn_threshold: 1000
tombstone_failure_threshold: 100000

# Log WARN on any multiple-partition batch size exceeding this value. 5kb per batch by default.
# Caution should be taken on increasing the size of this threshold as it can lead to node instability.
batch_size_warn_threshold_in_kb: 5

# Fail any multiple-partition batch exceeding this value. 50kb (10x warn threshold) by default.
batch_size_fail_threshold_in_kb: 50

# Log WARN on any batches not of type LOGGED than span across more partitions than this limit
unlogged_batch_across_partitions_warn_threshold: 10

# Log a warning when compacting partitions larger than this value
compaction_large_partition_warning_threshold_mb: 100

# GC Pauses greater than gc_warn_threshold_in_ms will be logged at WARN level
# Adjust the threshold based on your application throughput requirement
# By default, Cassandra logs GC Pauses greater than 200 ms at INFO level
gc_warn_threshold_in_ms: 1000

back_pressure_strategy:
    - class_name: org.apache.cassandra.net.RateBasedBackPressure
      parameters:
        - high_ratio: 0.90
          factor: 5
          flow: FAST

auto_bootstrap: true
```

### 3.2.9 Step 9: Create/modify helper scripts

* /data/tools/repository/apache-cassandra/bin/start.sh:   
```bash
#!/bin/sh

current_rel_dir=`dirname $0`
abs_bin_dir=`cd ${current_rel_dir}; pwd`
abs_base_dir=`dirname ${abs_bin_dir}`


log_dir=${abs_base_dir}/logs
data_dir=${abs_base_dir}/data
pid_file=${data_dir}/cassandra.pid

echo "Starting Cassandra ... "

${current_rel_dir}/cassandra >${log_dir}/cassandra.out 2>&1 -p ${pid_file}

sleep 5

pid=`cat ${pid_file}`

echo "Ok  ($pid)"
```

* /data/tools/repository/apache-cassandra/bin/stop-server:   
```bash
#!/bin/sh

current_rel_dir=`dirname $0`
abs_bin_dir=`cd ${current_rel_dir}; pwd`
abs_base_dir=`dirname ${abs_bin_dir}`

log_dir=${abs_base_dir}/logs
data_dir=${abs_base_dir}/data
pid_file=${data_dir}/cassandra.pid

if [ ! -f "${pid_file}" ]; then
	echo "PID file '${pid_file}' cannot be found. Cassandra is likely not running!"
	exit 1
fi

pid=`cat ${pid_file}`

if [ "x" = "x${pid_file}" ]; then
 	echo "PID file '${pid_file}' is empty! Cannot is likely not running!"
	exit 2
fi

kill -0 ${pid} >/dev/null 2>&1

if [ $? -ne 0 ]; then
	echo "PID ${pid_file} not alive. Cassandra may have died out. Deleting PID file ..."
	rm -f ${pid_file}
	exit 3
fi

echo "Stopping Cassandra  "

kill ${pid}

# Waiting 30s for Cassandra to stop gracefully (before we force with kill -9)
let "i=0"
while [ /bin/true ]; 
do
    sleep 1
    let "i=$i+1"

    if [ $i -gt 30 ]; then
        echo " FORCED"
        kill -9 ${pid}
        rm -f "${pid_file}"
	break
    fi

    if [ ! -f "${pid_file}" ]; then
        echo -n "."
 	continue
    fi

    echo " Ok"
    break

done
```

## 3.3 Modify System Limits

### 3.3.1 Modify /etc/security/limits.conf  

```config
* soft nofile 1000000
* hard nofile 1000000
# Limiting the number of processes to 4096 to avoid (accidental) fork bomb.
* soft nproc  4096
* hard nproc  4096
* soft memlock 65536
* hard memlock unlimited

# Special settings for Cassandra
cassandra - memlock unlimited
cassandra - nofile 1000000
cassandra - nproc  32768
cassandra - as unlimited


# To setup a limit for root, * is not taken into account. You have to explicitly
# use setup the limit for 'root' account!
root - memlock unlimited
root - nofile 1000000
root - nproc  32768
root - as unlimited

# End of file
```

### 3.3.2 Append to end of /etc/sysctl.conf  

```ini
# Kernel sysctl configuration file for Red Hat Linux
#
# For binary values, 0 is disabled, 1 is enabled.  See sysctl(8) and
# sysctl.conf(5) for more details.
#
# Use '/sbin/sysctl -a' to list all possible parameters.

# Controls IP packet forwarding
net.ipv4.ip_forward = 0

# Controls source route verification
net.ipv4.conf.default.rp_filter = 1

# Do not accept source routing
net.ipv4.conf.default.accept_source_route = 0

# Controls the System Request debugging functionality of the kernel
kernel.sysrq = 0

# Controls whether core dumps will append the PID to the core filename.
# Useful for debugging multi-threaded applications.
kernel.core_uses_pid = 1

# Controls the use of TCP syncookies
net.ipv4.tcp_syncookies = 1

# Controls the default maxmimum size of a mesage queue
kernel.msgmnb = 65536

# Controls the maximum size of a message, in bytes
kernel.msgmax = 65536

# Controls the maximum shared segment size, in bytes
kernel.shmmax = 68719476736

# Controls the maximum number of shared memory segments, in pages
kernel.shmall = 4294967296


##############################################################
# KaiOS Specific Optimization
# RS - 2017/11/14
#
fs.nr_open = 1000000
fs.file-max = 1000000
vm.max_map_count = 1048575

```

### 3.3.3 To force the new settings from being taken into account:   
```bash
sysctl -p
```


# 3.3 Security / Encryption key setup

We are going to activate On Disk encryption but won't make use of inter-node communication encryption yet. This is something we will have to do at some point. These notes are just here for future reference.

# 3.3.1 Generate keys

Save the keystore password into /tmp/keystore and key password into /tmp/keypw by using a simple text editor and making sure such passwords will never appear into the command history.  

Then execute:  

```bash
kspwd=`cat /tmp/keystore`
rm /tmp/keystore
kpwd=`cat /tmp/keypw`
rm /tmp/keypw

# NOTE: We use size of 128 due to the limitation of the JCE
keytool -genseckey -alias cass_stage -keyalg AES -keystore conf/.keystore -keysize 128 -storetype JCEKS -storepass $kspwd -keypass $kpwd
```

## 3.3.2 Specify current Node Data Center and Rack

Edit 'conf/cassandra-rackdc.properties' and specify what is the current node's data center
name and rack.

conf/cassandra-rackdc.properties:
```config
dc=us-virginia
rack=1a
```


## 3.4 Prepare AMI

### 3.4.1 Modify /etc/rc.local

When we will create a new instance, we would like it to prepare all the work.

Edit /etc/rc.local   

```bash
#!/bin/sh
#
# This script will be executed *after* all the other init scripts.
# You can put your own initialization stuff in here if you don't
# want to do the full Sys V style init stuff.


# RS - 2018/04/21 Auto install script
# This below scripts will prepare the Cassandra instance to minimize the amount
# of work required to start new instances.
/root/.auto_setup/setup.sh >/root/.auto_setup/setup.log

# Turn off swap (required for Cassandra)
swapoff --all

touch /var/lock/subsys/local
```

### 3.4.2 Create Auto Install Script

```bash
mkdir /root/.auto_setup/
vi /root/.auto_setup/setup.sh
```

/root/.auto_setup/setup.sh:   
```bash
#!/bin/sh

current_rel_dir=`dirname $0`
abs_tool_dir=`cd ${current_rel_dir}; pwd`
abs_base_dir=`dirname ${abs_tool_dir}`

CASS_ARCHIVE=${abs_tool_dir}/cassandra.tar.bz2

# Creating partition

# Disk Device Name
DEV=/dev/nvme0n1

# Partition Device Name
PDEV=/dev/nvme0n1p1

# Cleaning up partition in case it already contained a file system.
# If we don't do that, then fdisk below might block to ask for confirmation.
echo "Clearning Disk device from eventual previous file system trace ..."
dd  if=/dev/zero of=$DEV bs=1024 count=10000

if [ $? -ne 0 ]; then
 	echo "Failed to clean device $DEV. Aborting ..."
	exit 1
fi


echo "Creating partition ..."

echo -e "\nn\np\n1\n\n\nw\n" | fdisk $DEV

if [ $? -ne 0 ]; then
 	echo "Failed to creation partition. Aborting ..."
	exit 2
fi

echo "Formatting partition ..."
mkfs.ext4 $PDEV

if [ $? -ne 0 ]; then
	echo "Failed to format partition. Aborting ..."
	exit 3
fi

echo "Mounting $PDEV on /data ..."
echo "${PDEV}      /data    ext4      rw,noatime   0 0"  >>/etc/fstab
mkdir -p /data && mount /data

if [ $? -ne 0 ]; then
	echo "Failed to mount $PDEV on /data. Aborting ..."
	exit 4
fi


if [  ! -f ${CASS_ARCHIVE} ]; then
	echo "Failed to find archive '${CASS_ARCHIVE}'. Aborting ..."
	exit 5
fi


cd /data && tar -jxf ${CASS_ARCHIVE}

if [ $? -ne 0 ]; then
        echo "Failed to decompress archive '${CASS_ARCHIVE}' into /data. Aborting ..."
        exit 6
fi
```

### 3.4.3 Create Archive to be used by auto install

```bash
cd /data
tar -jcf /root/.auto_setup/cassandra.tar.bz2 tools
```

### 3.4.4 Clear Instance for AMI creation

```bash
rm -Rf /data/tools
umount /data

dd  if=/dev/zero of=/dev/nvme0n1 bs=1024 count=10000
```

### 3.4.5 Create AMI

Go to EC2 Console, shutdown the instance and create an AMI.

NOTE: All the valuable data are found into the EBS partition. It will be used to create the /data folder on the ephemeral storage once instantiated.



# 4. Setting Up Cassandra Cluster

**IMPORTANT NOTE:**
The instance of i3 family are using ephemeral storage. This means:
* you cannot reboot the instance else the storage is lost (i.e. the data content is reset)  
* if the instance is lost or unreachable then you have no other choice but replace it  
* if the instance is corrupted or hard disk is corrupted, then you have no other choice but replace it  


## 4.1 Very First Node Case 

This section describes how to add the very first node which will become a seed.

### 4.1.1 Manual

* Use the latest AMI (cassandra-3.11.2-jre-1.8.0_162-20180422) to instantiate a new node.  
* Make sure to select i3.xlarge instance (any other instance type will not work and will required some manual steps to make it work)  
* Login to the node:  
* Modify the configuration file '/data/tools/repository/apache-cassandra/conf/cassandra.yaml' as follow:  

**cluster_name**: give the name of the cluster
**seeds**:  Just list the PRIVATE IP address of the current node.  
**auto_bootstrap**: false  

* Make sure to configure the Data Center name and Rack in '/data/tools/repository/apache-cassandra/conf/cassandra-rackdc.properties':  

**dc**: Data Center name  
**rack**: Rack name  


*  Then start the node:  
```bash
su - cassandra
cd /data/tools/repository/apache-cassandra
./bin/start.sh
```

* Check the status  
```bash
./bin/nodetool status 
```
Once the new node is up and in normal state, then you can consider this new node as properly bootstrapped and included into the cluster.  


### 4.1.2 Via AWS Parameter

All the steps before can be executed automatically by the AMI by providing the right data  parameters at instance creation in AWS console or command line (if using EC2 tools).   

* Use the latest AMI (cassandra-3.11.2-jre-1.8.0_162-20180422 or later) to instantiate a new node.  
* Make sure to select either i3.xlarge or i3.2xlarge instance (any other i3 instance type should work but won't use all the disks available while any other instance family won't work and will require some manual steps to make it work)  
* If using AWS Console, at 'Step 3: Configure Instance Details', go down and expand the 'Advanced Details' panel to show the User Data field. There make sure to select 'As Text' and copy/paste the below (adjust the cluster name, data center and rack value to your need):

```bash
#!/bin/sh
CLUSTER_NAME="KAIOS" AUTO_BOOTSTRAP="false" DATA_CENTER="us-virginia" RACK="1a" /root/.auto_setup/config_host.sh
```

## 4.2 Adding a new Node

### 4.2.1 Manual

NOTE: New nodes MUST be bootstrapped one after another. DON'T START several new nodes at the same time!  

* Use the latest AMI (cassandra-3.11.2-jre-1.8.0_162-20180422) to instantiate a new node.  
* Make sure to select i3.xlarge instance (any other instance type will not work and will required some manual steps to make it work)  
* Login to the node:  
* Modify the configuration file as follow:  

**cluster_name**: provide the cluster name  
**seeds**:  List the PRIVATE IP addresses of the seed nodes of the cluster.  
**auto_bootstrap**: true  

* Make sure to configure the Data Center name and Rack in '/data/tools/repository/apache-cassandra/conf/cassandra-rackdc.properties':  

**dc**: Data Center name  
**rack**: Rack name  

*  Then start the node:  
```bash
su - cassandra
cd /data/tools/repository/apache-cassandra
./bin/start.sh
```

* Check the status  
```bash
./bin/nodetool status 
```
Once the new node is up and in normal state, then you can consider this new node as properly bootstrapped and included into the cluster.  

```bash
su - cassandra
cd /data/tools/repository/apache-cassandra
./bin/start.sh
```
Then use
```bash
./bin/nodetool status 
```
to see the status. Once the new node is up and in normal state, then you can consider this
new node as properly bootstrapped and included into the cluster.



### 4.2.2 Via AWS Parameter

* Use the latest AMI (cassandra-3.11.2-jre-1.8.0_162-20180422 or later) to instantiate a new node.  
* Make sure to select either i3.xlarge or i3.2xlarge instance (any other i3 instance type should work but won't use all the disks available while any other instance family won't work and will require some manual steps to make it work)  
* If using AWS Console, at 'Step 3: Configure Instance Details', go down and expand the 'Advanced Details' panel to show the User Data field. There make sure to select 'As Text' and copy/paste the below (adjust the cluster name, data center, seeds and rack value to your need):

```bash
#!/bin/sh
CLUSTER_NAME="KAIOS" SEEDS="172.31.45.67,172.31.23.76,172.31.98.8" AUTO_BOOTSTRAP="true" DATA_CENTER="us-virginia" RACK="1a" /root/.auto_setup/config_host.sh
```

### 4.3 Adding a new Seed

Follow the process of adding a new simple node.  

Once the node has been properly bootstrapped connect to that new node and modify the configuration:  

**seeds**: add the IP address of this newly inserted node.  

Stop and start cassandra
```bash
su - cassandra
cd /data/tools/repository/apache-cassandra
./bin/stop.sh
./bin/start.sh
```

A new seed should be added manually to EVERY NODE of the cluster one by one.  
This has to be done with a rolling modification and restart of every node of the cluster as summarized below:  

On each other node of the cluster:  
* modify configuration file by adding the new seed IP address into the seeds list  
* stop the service  
* start the service  
* wait 2 min


## 4.4 Replace a dead node

### 4.4.1 Manual

NOTE: Dead nodes MUST be bootstrapped one after another. DON'T START several new nodes at the same time!  

* Connect on the dead node and make sure Cassandra IS NOT RUNNING   

You can also use
```bash
./bin/nodetool status 
```
and make sure the node to replace is in DN state.  

If it is still running or in UN state, then STOP. This node is NOT dead and you cannot follow current process to replace it (see how to upgrade a node below instead).  


* Use the latest AMI (cassandra-3.11.2-jre-1.8.0_162-20180422) to instantiate a new node.  
* Make sure to select i3.xlarge instance (any other instance type will not work and will required some manual steps to make it work)  
* Login to the node:  
* Modify the configuration file as follow:  

**cluster_name**: provide the cluster name  
**seeds**:  List the PRIVATE IP addresses of the seed nodes of the cluster.  
**auto_bootstrap**: true  

* Make sure to configure the Data Center name and Rack in '/data/tools/repository/apache-cassandra/conf/cassandra-rackdc.properties':  

**dc**: Data Center name  
**rack**: Rack name  

* Modify '/data/tools/repository/apache-cassandra/conf/cassandra-env.sh'   
At the end, add the following line and make sure to put the IP address of the dead node to replace (use the same IP address as shown in the nodetool status output in first step):  

JVM_OPTS="$JVM_OPTS -Dcassandra.replace_address=172.31.45.65"

*  Then start the node:  
```bash
su - cassandra
cd /data/tools/repository/apache-cassandra
./bin/start.sh
```

* Check the status  
```bash
./bin/nodetool status 
```
Once the new node is up and in normal state, then you can consider this new node as properly bootstrapped and included into the cluster.  


* Modify '/data/tools/repository/apache-cassandra/conf/cassandra-env.sh'  
and remove the last line added previously  

**CAUTION: to avoid any issue, make sure to remove the newly added line else in case you need to make a rolling restart of the cluster, you may have irreversible problems**

### 4.4.2 Via AWS Parameter

* Connect on the dead node and make sure Cassandra IS NOT RUNNING   

You can also use
```bash
./bin/nodetool status 
```
and make sure the node to replace is in DN state.  

If it is still running or in UN state, then STOP. This node is NOT dead and you cannot follow current process to replace it (see how to upgrade a node below instead).  


* Use the latest AMI (cassandra-3.11.2-jre-1.8.0_162-20180422 or later) to instantiate a new node.  
* Make sure to select either i3.xlarge or i3.2xlarge instance (any other i3 instance type should work but won't use all the disks available while any other instance family won't work and will require some manual steps to make it work)  
* If using AWS Console, at 'Step 3: Configure Instance Details', go down and expand the 'Advanced Details' panel to show the User Data field. There make sure to select 'As Text' and copy/paste the below (adjust the cluster name, data center, seeds and rack value to your need) and make sure to put the right IP address of the node to replace in the REPLACE_ADDRESS parameter:

```bash
#!/bin/sh
CLUSTER_NAME="KAIOS" SEEDS="172.31.45.67,172.31.23.76,172.31.98.8" AUTO_BOOTSTRAP="true" DATA_CENTER="us-virginia" RACK="1a" REPLACE_ADDRESS="172.31.45.65" /root/.auto_setup/config_host.sh
```

**NOTE: no need to manually remove the -Dcassandra.replace_address directive in the env file of cassandra as this is done automatically**


## 4.5 Upgrade an active node

You may want to pro-actively upgrade a node with a new version or pro-actively replace a node that is known to have problem with its hardware.  

* Just stop cassandra on this node.
* Follow the 'Replace a Dead Node' procedure above



## 5 Cassandra Post Installation

**CAUTION**: these below operations should be performed on a freshly installed cluster only. IF already performed once, it is not required to do it again.

### 5.1 Make system_auth tables replicated on the cluster

Modify the system_auth replication factor.  

According to [2]:  
**"It is recommended to set the replication factor for the system_auth keyspace equal to the number of nodes in each data center."**  

So if you have 12 nodes in 'us-virginia', 9 nodes in 'eu-ireland', 7 nodes in 'ap-singapore', then you should execute:

```sql
alter keyspace "system_auth" with replication = { 'class': 'NetworkTopologyStrategy', 'us-virginia': 12, 'eu-ireland': 9, 'ap-singapore': 7 };
```

Then, on any node run:

```bash
./bin/nodetool repair -full system_auth 
```

### 5.2 Modify Default Cassandra password and remove admin access

Refer to [1] for details

Create a new user with Super User power.

```
CREATE ROLE kaiadmin WITH PASSWORD = 'xxxxxxxxxxxxxxxxxxx' 
    AND SUPERUSER = true 
    AND LOGIN = true;
```

### 5.3 Give a passwordless access to cassadmin user

In order to make access to Cassandra passwordless for cassadmin, create the file /home/cassadmin/.cassandra/cqlshrc with below content:

```
[authentication]
username = kaiadmin
password = xxxxxxxxxxxxxxxxxxx

[connection]
hostname = 172.31.24.160
port = 9042

[csv]
field_size_limit = 1000000000
```

Where:
* 172.31.24.160 is the private IP address attached to eth0 network card of the current node 
* and xxxxxxxxxxxxxxxxxxx is the password of kaiadmin user.

### 5.4 Disable cassandra default user

Switch to cassadmin Linux account and connect to Cassandra with cqlsh.
 
Disable default Admin user with below command:

```
ALTER ROLE cassandra WITH PASSWORD='xxxxSomeNonsenseThatNoOneWillThinkOfxxxx' AND SUPERUSER=false;
```

From now on, the cassandra user cannot access the database anymore as admin and with the default 'cassandra' password.


### 5.5 Create Application Users

Once the key space has been created, you can create a specific account for that specific keyspace. Each keyspace should have his own user.

```
CREATE ROLE kaicloud WITH PASSWORD = 'UhWD0lsAZvTtbe7t2X3g' AND LOGIN = true;
CREATE ROLE antitheft WITH PASSWORD = 'rcrkTuGiotah5r9xsWWz' AND LOGIN = true;
CREATE ROLE autopush WITH PASSWORD = 'lfOE2qMW9mvbdupNRZ10' AND LOGIN = true;
```

### 5.6 Create the new key spaces and assign permissions for each role 

```
CREATE KEYSPACE kaicloud_stage WITH replication = {'class': 'NetworkTopologyStrategy', 'us-virginia': 3};
CREATE KEYSPACE app_metrics_stage WITH replication = {'class': 'NetworkTopologyStrategy', 'us-virginia': 3};
CREATE KEYSPACE antitheft_stage WITH replication = {'class': 'NetworkTopologyStrategy', 'us-virginia': 3};
CREATE KEYSPACE autopush_stage WITH replication = {'class': 'NetworkTopologyStrategy', 'us-virginia': 3};


GRANT ALL PERMISSIONS on KEYSPACE kaicloud_stage to kaicloud;
GRANT ALL PERMISSIONS on KEYSPACE app_metrics_stage to kaicloud;
GRANT ALL PERMISSIONS on KEYSPACE antitheft_stage to antitheft;
GRANT ALL PERMISSIONS on KEYSPACE autopush_stage to autopush;
```




