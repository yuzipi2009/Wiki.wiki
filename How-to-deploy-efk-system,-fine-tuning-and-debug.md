# Uppdate history

*  2019/04/15 : Add the function of filter Req

*  2019/05/06:  Add the function of filter Req and req 

*  2019/06/04： Add index management and debug 

# Procedure

If you only want to find a EFK deploy procedure, please refer to:

https://git.kaiostech.com/cloud/empowerthings/wikis/procedure-of-deploying-efk

# 1. What is EFK

From network:

* Elasticsearch is a real-time, distributed, and scalable search engine which allows for full-text and structured search, as well as analytics. It is commonly used to index and search through large volumes of log data, but can also be used to search many different kinds of documents.

* Elasticsearch is commonly deployed alongside Kibana, a powerful data visualization frontend and dashboard for Elasticsearch. Kibana allows you to explore your Elasticsearch log data through a web interface, and build dashboards and queries to quickly answer questions and gain insight into your Kubernetes applications.

* Fluentd to collect, transform, and ship log data to the Elasticsearch backend. Fluentd is a popular open-source data collector that we'll set up on our Kubernetes nodes to tail container log files, filter and transform the log data, and deliver it to the Elasticsearch cluster, where it will be indexed and stored.


The basic flow of EFK mechanism is like below

```       
FE Logs  -->  Fluentd input pulugin  -->  calculate logs to small chunks  

                                                      |
                                                      |  (Fluentd output pulugin)
                                                      V

               GUI display   <--  Kibana   <--  Elasticsearch Queue
                                         
```

# 2. Kernel tuning

Refer to ：

https://git.kaiostech.com/cloud/empowerthings/wikis/fine-tuning-haproxy

# 3. Fluentd configuration

Fluentd has many input and output plugins, pleaser refer to:

https://docs.fluentd.org/v0.12/articles/input-plugin-overview

https://docs.fluentd.org/v0.12/articles/output-plugin-overview

In our enviroment, I used input plugin "tail" and output plugin "elasticsearch". the reason is we have already aggregated all the cloud logs into efk server, we can read these logs from local directly.

Please refer to below links to find "How to deploy central logging server with rsyslog".

https://git.kaiostech.com/cloud/empowerthings/wikis/How-to-deploy-central-Logging-server-with-rsyslog

```config

<source> 
  @type tail 
  path /fluentd/logs/*fe*.log
  pos_file  /fluentd/logs/pos/fe.pos
  tag fe
  format /^(?<Time_in_log>\S+\s+\d+\s+\S+)\s+(?<Host>k\S+)\s+(?<Node>\S+)[\s\S]+[Req|req] (?<Req>#\S+):\s*(?<Log>[\s\S]*)$/
  time_format %Y-%m-%dT%H:%M:%S+%z
  read_from_head true
</source>

<source>
  @type tail
  path /fluentd/logs/*fe*.out
  pos_file  /fluentd/logs/pos/fe_out.pos
  tag out.*
  format /^(?<Time_in_log>\S+\s+\d+\s+\S+)\s+(?<Host>k\S+)\s+(?<Node>\S+)\s+(?<Log>[\s\S]*)$/
  time_format %Y-%m-%dT%H:%M:%S+%z
  read_from_head true
</source>

<source>
  @type tail
  path /fluentd/logs/*ll*.log
  pos_file  /fluentd/logs/pos/ll.pos
  tag ll
  format /^(?<Time_in_log>\S+\s+\d+\s+\S+)\s+(?<Host>k\S+)\s+(?<Node>\S+)[\s\S]+[Req|req] (?<Req>#\S+):\s*(?<Log>[\s\S]*)$/
  time_format %Y-%m-%dT%H:%M:%S+%z
  read_from_head true
</source>

<source>
  @type tail
  path /fluentd/logs/*dl*.log
  pos_file  /fluentd/logs/pos/dl.pos
  tag dl
  format /^(?<Time_in_log>\S+\s+\d+\s+\S+)\s+(?<Host>k\S+)\s+(?<Node>\S+)[\s\S]+[Req|req] (?<Req>#\S+):\s*(?<Log>[\s\S]*)$/
  time_format %Y-%m-%dT%H:%M:%S+%z
  read_from_head true
</source>

<source>
  @type tail
  path /fluentd/logs/*sa*.log
  pos_file  /fluentd/logs/pos/sa.pos
  tag sa
  format /^(?<Time_in_log>\S+\s+\d+\s+\S+)\s+(?<Host>k\S+)\s+(?<Node>\S+)\s+(?<Log>[\s\S]*)$/
  time_format %Y-%m-%dT%H:%M:%S+%z
  read_from_head true
</source>

<source>
  @type tail
  path /fluentd/logs/*ha*.log
  pos_file  /fluentd/logs/pos/haproxy.pos
  tag ha
  format /^(?<Time_in_log>\S+\s+\d+\s+\S+)\s+(?<Host>k\S+)\s+(?<Node>\S+)\[\d+\]:\s+(?<Log>[\s\S]*)$/
  time_format %Y-%m-%dT%H:%M:%S+%z
  read_from_head true
</source>

<source>
  @type tail
  path /fluentd/logs/*nats*.log
  pos_file  /fluentd/logs/pos/nats.pos
  tag nats
  format /^(?<Time_in_log>\S+\s+\d+\s+\S+)\s+(?<Host>k\S+)\s+(?<Node>\D+)\[\d+\][\s\S]+\[DBG\](?<Log>[\s\S]*)$/
  time_format %Y-%m-%dT%H:%M:%S+%z
  read_from_head true
</source>

<source>
  @type tail
  path /fluentd/logs/tomcat/*devl*.log
  pos_file  /fluentd/logs/pos/devl.pos
  tag devl.access
  format /^(?<Time_in_log>\S+\s+\d+\s+\S+)\s+(?<Host>k\S+)\s+(?<Node>\S+)\s+(?<Log>[\s\S]*)$/
  time_format %Y-%m-%dT%H:%M:%S+%z
  read_from_head true
</source>

<source>
  @type tail
  path /fluentd/logs/tomcat/*antitheft*.log
  pos_file  /fluentd/logs/pos/anti.pos
  tag anti.*
  format /^(?<Time_in_log>\S+\s+\d+\s+\S+)\s+(?<Host>k\S+)\s+(?<Node>\S+)\s+(?<Log>[\s\S]*)$/
  time_format %Y-%m-%dT%H:%M:%S+%z
  read_from_head true
</source>

<source>
  @type tail
  path /fluentd/logs/nginx/*subpo*.log
  pos_file  /fluentd/logs/pos/subpo.pos
  tag subpo.*
  format /^(?<Time_in_log>\S+\s+\d+\s+\S+)\s+(?<Host>k\S+)\s+(?<Node>\S+)\s+(?<Log>[\s\S]*)$/
  time_format %Y-%m-%dT%H:%M:%S+%z
  read_from_head true
</source>

<match fe>
  @type elasticsearch
  host elasticsearch
  port 9200 
  logstash_format true
  logstash_prefix logstash
  <buffer>
    @type file
    path /fluentd/buffer/fe3
    num_threads 4
    total_limit_size 10G
    chunk_limit_size 32m
    flush_interval 2s
    retry_wait 30s
  </buffer>
</match>

<match out>
  @type elasticsearch
  host elasticsearch
  port 9200
  logstash_format true
  logstash_prefix logstash
  <buffer>
    @type file
    path /fluentd/buffer/fe3_out
    num_threads 4
    total_limit_size 10G
    chunk_limit_size 32m
    flush_interval 2s
    retry_wait 30s
  </buffer>
</match>



<match ll>
  @type elasticsearch
  host elasticsearch
  port 9200
  logstash_format true
  logstash_prefix logstash
  <buffer>
    @type file
    path /fluentd/buffer/ll
    num_threads 4
    total_limit_size 10G
    chunk_limit_size 32m
    flush_interval 2s
    retry_wait 30s
  </buffer>
</match>

<match dl>
  @type elasticsearch
  host elasticsearch
  port 9200
  logstash_format true
  logstash_prefix logstash
  <buffer>
    @type file
    path /fluentd/buffer/dl
    num_threads 4
    total_limit_size 10G
    chunk_limit_size 32m
    flush_interval 2s
    retry_wait 30s
  </buffer>
</match>

<match sa>
  @type elasticsearch
  host elasticsearch
  port 9200
  logstash_format true
  logstash_prefix logstash
  <buffer>
    @type file
    path /fluentd/buffer/sa
    num_threads 4
    total_limit_size 10G
    chunk_limit_size 32m
    flush_interval 2s
    retry_wait 30s
  </buffer>
</match>

<match ha>
  @type elasticsearch
  host elasticsearch
  port 9200
  logstash_format true
  logstash_prefix logstash
  <buffer>
    @type file
    path /fluentd/buffer/haproxy
    num_threads 4
    total_limit_size 10G
    chunk_limit_size 32m
    flush_interval 2s
    retry_wait 30s
  </buffer>
</match>

<match nats>
  @type elasticsearch
  host elasticsearch
  port 9200
  logstash_format true
  logstash_prefix logstash
  <buffer>
    @type file
    path /fluentd/buffer/nats
    num_threads 4
    total_limit_size 10G
    chunk_limit_size 32m
    flush_interval 2s
    retry_wait 30s
  </buffer>
</match>

<match devl.**>
  @type elasticsearch
  host elasticsearch
  port 9200
  logstash_format true
  logstash_prefix logstash
  <buffer>
    @type file
    path /fluentd/buffer/devlogin
    num_threads 4
    total_limit_size 10G
    chunk_limit_size 32m
    flush_interval 2s
    retry_wait 30s
  </buffer>
</match>

<match anti>
  @type elasticsearch
  host elasticsearch
  port 9200
  logstash_format true
  logstash_prefix logstash
  <buffer>
    @type file
    path /fluentd/buffer/anti
    num_threads 4
    total_limit_size 10G
    chunk_limit_size 32m
    flush_interval 2s
    retry_wait 30s
  </buffer>
</match>

<match subpo>
  @type elasticsearch
  host elasticsearch
  port 9200
  logstash_format true
  logstash_prefix logstash
  <buffer>
    @type file
    path /fluentd/buffer/subpo
    num_threads 4
    total_limit_size 10G
    chunk_limit_size 32m
    num_threads 4
    flush_interval 2s
    retry_wait 30s
  </buffer>
</match>

<match *.**>
  @type file
  path /fluentd/logs/not_match/logs
  time_slice_format %Y%m%d
  time_slice_wait 32m
  time_format %Y%m%dT%H%M%S%z
  utc
</match>

```
Note:

* The default size of chunk is 256mb, you must change it to smaller, because if you send many 256m files to elasticsearch, it will crash due to hard to read.

* If the chunk size reach to the value you set or reach to the flush_interval value you set, chunks will be pushed into elasticsearch queue, elasticsearch read it and write to Kibana.

* format ```^(?<Time>\S+ \d+ \S+)\s+(?<Host>k\S+)\s+(?<Node>\D+)\[\d+\]:\s+(?<Log>[\s\S]*)$``` is to set the log format which could be used to filter logs in Kibaka, I use the haproxy log as an example:

```
Apr 11 12:13:21 kaios3-haproxy001 haproxy[22015]: 223.119.56.162:47336 [11/Apr/2019:12:13:21.627] kaiostech_8443~ rep_nodes/kaios3-pushrep002 0/0/1/11/12 201 140 - - ---- 14/1/0/0/0 0/0 "POST /wpush/v1/gAAAAABcrWHBpyjRDMjG3E1WKJ3_6Q9RzKvRZxmpTbdtrPgwh4alroW9F2P3ccmd6CH0-ceUb7hTascTitAjeUe-YPpkbfm0K6UU9mj0qn3CbbP7-stRPVbRwqznOuRcCx8BPaFgqZ-h HTTP/1.1"
```
Formate  parse the logs to below record, kibana will read it as a json file.you can use “Node is haproxy” to filter haproxy logs on Kibana GUI. 

```
Key 	Value
Time 	Apr 11 12:13:21
Host 	kaios3-haproxy001
Node 	haproxy
Log 	223.119.56.162:47336 [11/Apr/2019:12:13:21.627] kaiostech_8443~ rep_nodes/kaios3-pushrep002 0/0/1/11/12 201 140 - - ---- 14/1/0/0/0 0/0 "POST /wpush/v1/gAAAAABcrWHBpyjRDMjG3E1WKJ3_6Q9RzKvRZxmpTbdtrPgwh4alroW9F2P3ccmd6CH0-ceUb7hTascTitAjeUe-YPpkbfm0K6UU9mj0qn3CbbP7-stRPVbRwqznOuRcCx8BPaFgqZ-h HTTP/1.1"
```
# 4. Elasticsearch configuration

If we set the elasticsearch as a single node, we can just use the default settings.

# 5. Start up dockerized EFK system

## 5.1 docker-compose yml configuration 

```config
version: '3'
services:
  elasticsearch:
    hostname: elasticsearch
    image: elasticsearch_stage
    # Map, host path：container path
    volumes:
      - /data/var/elasticsearch:/usr/share/elasticsearch/data
    ports:
      - "9200:9200"
      - "9201:9201"
 # ulimts and sysctls items is to change the kernel parameter
    ulimits:
       nproc: 4096
       nofile:
         soft: 1000000
         hard: 1000000
    sysctls:
       net.core.somaxconn : 32768

       # "1" is to enable the reuse the "Time_Wait" sockets
       net.ipv4.tcp_tw_reuse : 1

       # speed up the tcp socket close
       net.ipv4.tcp_fin_timeout : 30


  kibana:
    image: nexus.infra.kaiostech.com:8123/kibana-efk
    links:
      - "elasticsearch"
    ports:
      - "5601:5601"
    ulimits:
       nproc: 4096
       nofile:
         soft: 1000000
         hard: 1000000
    sysctls:
       net.core.somaxconn : 32768
       net.ipv4.tcp_tw_reuse : 1
       net.ipv4.tcp_fin_timeout : 30


  fluentd:
    image: nexus.infra.kaiostech.com:8123/fluentd-efk
    volumes:
      - ./fluentd/conf:/fluentd/etc
      - /data/efk_logs:/fluentd/logs
      - /data/buffer:/fluentd/buffer
    links:
      - "elasticsearch"
    ports:
      - "5140:5140"

# fluentd reads the chunk message and save them into its logging file, if you 
#don't control its size, it will expand infinitely.
    logging:
            driver: "json-file"
            options:
                max-size: "1024m"

    ulimits:
      nproc: 4096
      nofile:
        soft: 1000000
        hard: 1000000
    sysctls:
       net.core.somaxconn : 32768
       net.ipv4.tcp_tw_reuse : 1
       net.ipv4.tcp_fin_timeout : 30
```

## 5.2 start docker-compose

```
docker-compose up -d
```

## 5.3 GUI login

http://efk.k3.kaiostech.com:5601

Select "Node" and "Log" from left panel.

# 6. Useful command and Note

```bash 
curl -XGET localhost:9200/_cat/indices?v
curl -XDELETE 'http://localhost:9200/fluentd-20190408'
curl -XGET localhost:9200/_cat/shards?v
curl -XGET localhost:9200/_cat/health?v
curl -XGET localhost:9200/_cat/master?v    # check your cluster status
curl -XGET localhost:9200/         #check version info
curl -XGET localhost:9200/_all/_mapping?pretty=1   #check index pattern
curl -XPOST 'localhost:9200/logstash-*/_close'
curl -XPOST 'localhost:9200/logstash-*/_open'
curl -XGET 'localhost:9200/logstash-*'   #check your index settings including replicas and shards

```   

# 7. Errors may meet when deploy

* increase kernel limit if log says " peer reset" or too many "Time_wait" or   "Close_wait" or "vm.max_map_countis too low"

* buffer directory must be unique for each <match> item. it can't be shared.

* Regarding "ulimits" and "sysctls" in docker-compose file， please check below link，
only namespaced sysctls are supported.

https://www.alibabacloud.com/blog/practical-exercises-for-docker-compose-part-2_594414

# 8. Debug

## 8.1 GUI is normal but I can't find the fe logs. 

  if you can't find the log of one server, you should debug by following the below steps (take fe as example):

* 1. Check on client side if the logs are sent to EFK server.

  If you can't find *.state file means your rsyslog configuration is not activated.

  ```bash
  find / -name "cumulis_fe3.state"  
  ``` 

* 2. Check if tcp socket is established on port 514 

  ```bash
  root@k5-na2-fe-0 ~ # lsof -i:514
  COMMAND    PID USER   FD   TYPE    DEVICE SIZE/OFF NODE NAME
  rsyslogd 21631 root    1u  IPv4 542188664      0t0  TCP        ip-172-31-10-219.ec2.internal:56872->efk.k5.kaiostech.com:shell (ESTABLISHED

  ```
* 3. Check EFK server side if the log is in "/data/efk_logs

  The permission of the log should be ec2-user:root

* 4. Check EFK server side:/data/efk_logs/not_match/<log file>

  If 1 to 3 is normal, then it maybe the line in log can't match the regular expression set in section 5.1, the hint will be in the log, actually this file contains all error and warning message from fluentd.

* 4.1. Check EFK server side:/data/buffer/fe3 directory

  The directory in /data/buffer/ contains all the buffer chunks which are waiting for being pushed to elasticsearch, if you set "flush_interval=2s" according to section 5.1, it means chunks will be pushed one by one every 2 seconds, so basicly you shouldn't see too many chunks there, if there are over 50 chunks there which means fluentd unable to deal with chunks correctly.


## 8.2 GUI is down, it has red or yellow warning

* 1.  check is the docker container is up or exit.

```bash
[root@k5-na2-efk-a-001 efk]# docker-compose ps
       Name                      Command               State                 Ports              
------------------------------------------------------------------------------------------------
efk_elasticsearch_1   /docker-entrypoint.sh elas ...   Up      0.0.0.0:9200->9200/tcp,          
                                                               0.0.0.0:9201->9201/tcp, 9300/tcp 
efk_fluentd_1         /bin/entrypoint.sh /bin/sh ...   Up      24224/tcp, 0.0.0.0:5140->5140/tcp
efk_kibana_1          /docker-entrypoint.sh kibana     Up      0.0.0.0:5601->5601/tcp 
```

* 2. Check index status (elasticsearch container must be up)

```bash
[root@k5-na2-efk-a-001 ~]# curl -XGET localhost:9200/_cat/indices?v
health status index               uuid                   pri rep docs.count docs.deleted store.size pri.store.size
green  open   .kibana             e4thVNZlQP2FWWnD0ir3Xw   1   0          4            1     21.4kb         21.4kb
green  open   logstash-2019.06.04 mlH142TUSAKZ4DXwxqB6sg   5   0   97244804            0     28.2gb         28.2gb
green  open   logstash-2019.06.05 tt5li-MbRoisxgbzAGt1Ag   1   0   31454622            0      7.9gb          7.9gb
```

  Index is the core of EFK system, if index is in red status which means the log chunks is failed to assign to elasticsearch node and kibana can't get log jsons to display.

```
  pri: the number of shards, if pri is set to 2 and you have a elasticsearch cluster of 2 nodes which means 10 lines of logs will be divide to 5:5 and assign to 2 nodes equally, we only have single node elasticsearch, so I set it to 1.

  rep: the number of replicas, it is like the concept of redis master and slave, we only have one elasticsearch, so I set it to 0. 

```

**NOTE: if the rep is not 0 but you only have one elasticsearch, the index status will be yellow wich means no node can backup this node.**

* 3. Check shards status (elasticsearch container must be up)

```bash
[root@k5-na2-efk-a-001 ~]# curl -XGET localhost:9200/_cat/shards?v
index               shard prirep state       docs  store ip        node
.kibana             0     p      STARTED        4 21.4kb 127.0.0.1 -cNVK0S
logstash-2019.06.05 0     p      STARTED 32394317  8.8gb 127.0.0.1 -cNVK0S
logstash-2019.06.04 4     p      STARTED 19445388  5.6gb 127.0.0.1 -cNVK0S
logstash-2019.06.04 1     p      STARTED 19453902  5.6gb 127.0.0.1 -cNVK0S
logstash-2019.06.04 3     p      STARTED 19441753  5.6gb 127.0.0.1 -cNVK0S
logstash-2019.06.04 2     p      STARTED 19451121  5.6gb 127.0.0.1 -cNVK0S
logstash-2019.06.04 0     p      STARTED 19452640  5.6gb 127.0.0.1 -cNVK0S
```

  The state of each shard should be "STARTED", "UNASSIGN" will be a issue.


* 4. Check elasticsearch healthy (elasticsearch container must be up)
 
```bash
[root@k5-na2-efk-a-001 ~]# curl -XGET localhost:9200/_cat/health?v
epoch      timestamp cluster       status node.total node.data shards pri relo init unassign pending_tasks max_task_wait_time active_shards_percent
1559722212 08:10:12  elasticsearch green           1         1      7   7    0    0        0             0                  -                100.0%
```
  gree and 100% assigned is normal.

# 8. How to create a index template 

  The default logstash is not suit for us, because the default "number_of_shards" and "number_of_replicas" is set to 5 and 1 and they can't be changed, if we use it on single elasticsearch node, the index will always be yellow, because we don't have other nodes to shard and backup the chunks.

  The only way to permantly change "number_of_shards" and "number_of_replicas" is to create a index template and apply it to elasticsearch output pulugin (section 3)

*  Create a index template

  ```bash
 curl -XPUT http://localhost:9200/_template/kaios -d '{"template": "logstash*","order": -1,"settings": {"number_of_shards": "1","number_of_replicas": "0"},"mappings" : {"fluentd": {"properties": {"@timestamp": {"type": "date"}}}}}'
  ```

  ```
  kaios: template name
  logstash*: index name (yes, the same as default logstash)
  ```

*  Check template settings

```bash

[root@k5-na2-efk-a-001 ~]# curl -XGET http://localhost:9200/_template/kaios |jq '.'
{
  "kaios": {
    "order": -1,
    "template": "logstash*",
    "settings": {
      "index": {
        "number_of_shards": "1",
        "number_of_replicas": "0"
      }
    },
    "mappings": {
      "fluentd": {
        "properties": {
          "@timestamp": {
            "type": "date"
          }
        }
      }
    },
    "aliases": {}
  }
}
```

*  Delete the current index 

```bash
curl -XDELETE 'localhost:9200/logstash-2019.06.05'
```
  No need to restart elasticsearch, it will apply new index soon. check the value of pri and rep.

## 8.1 Clean old index

elasticsearch will keep all the history index if we don't clean it, it will occupy large capacity of disks, for example we only keep last 10 days index.

elasticsearch has provides a tool "curator" to manage index.

* Create 2 yml files

curator-config.yml and curator-action.yml

```bash
[root@k5-na2-efk-a-001 curator]# cat curator-config.yml
client:
  hosts:
    - localhost
  port: 9200
  url_prefix:
  use_ssl: False
  certificate:
  client_cert:
  client_key:
  aws_key:
  aws_secret_key:
  aws_region:
  ssl_no_validate: False
  http_auth:
  timeout: 30
  master_only: False
logging:
  loglevel: INFO
  logfile: /data/tools/repository/efk/var/curator.log
  logformat: default
  blacklist: [‘elasticsearch’]
```

```bash
actions:

  1:
    action: delete_indices
    description: >-
      Delete indices older than 10 days (based on index name).
    options:
      ignore_empty_list: True
      timeout_override:
      continue_if_exception: False
      disable_action: False
    filters:
    - filtertype: pattern
      kind: prefix
      value: index_kaios
      exclude:
    - filtertype: age
      source: name
      direction: older
      timestring: ‘%Y.%m.%d’
      unit: days
      unit_count: 10

```

* cli

```bash
curator --config curator-config.yml curator-action.yml
```
```bash
0 1 * * 1,4,6 cd /data/tools/repository/efk/curator; curator --config curator-config.yml curator-action.yml
```