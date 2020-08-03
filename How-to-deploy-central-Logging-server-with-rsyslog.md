# Uppdate history

*  2019/04/15 : Add the function of filter Req

*  2019/05/06:  Add the function of filter Req and req 


I will tell about how to aggregate logs from different servers to a central server with rsyslog in this page.


# 1. Client side configuration 

I will use haproxy and fe server as example.

## 1.1  Haproxy settings

Haproxy doesn't have separate log file, it uses /var/log/message file to output its log message by default.

edit /etc/rsyslog.conf file , add or active below lines into the file.

```config
#/etc/rsyslog.conf:

# provides support for local system logging (e.g. via logger command)
$ModLoad imuxsock 

# provides access to the systemd journal
$ModLoad imjournal 

$IMJournalStateFile imjournal.state

$OmitLocalLogging on

# this line is to use facility local0 output haprox logs and save to a local file  
local0.*                          /data/logs/haproxy.log

# this line is to transfer message from facility local0 to remote server with TCP
# protocol, the port of remote server is 514 by default

local0.*                          @@efk.k3.kaiostech.com:514

```
** Note: @@ is for TCP protocol, @is for UDP protocol.

## 1.2  FE server settings

FE server has its separate log file cumulis_fe3.log and cumulis_fe3.out, we need to create one more conf file to specify them.

Create a fe.conf in the directory /etc/rsyslog.d/, write below lines into it.

```config
#fe.conf:


# file path
$InputFileName /data/var/cumulis_fe3.log

# state file
$InputFileStateFile cumulis_fe3.state

# the tag is important, it is used to distinguish different client logs, the tag will be sent to server side along with the cumulis_fe3.log.
$InputFileTag fe3

# use facility local0 to input the file
$InputFileFacility local0
$InputRunFileMonitor

# update state file after dealing with 1000lines, if you set this parameter to a 
# small number, it will increase the Write IO
$InputFilePersistStateInterval 1000

```

then edit /etc/rsyslog.conf, we don't want all the log lines sent to EFK, we need to filter out the lines only contain keyword.

```config
#/etc/rsyslog.conf

$ModLoad imuxsock 
$ModLoad imjournal 

# imfile module support filename and state file
$ModLoad imfile

# include fe.conf file
$IncludeConfig /etc/rsyslog.d/*.conf

$OmitLocalLogging on

$IMJournalStateFile imjournal.state

# if you use below line, all the cumulis.fe3 log will be sent to efk server
# local0.*                                                 @@efk.k3.kaiostech.com:514

# if you use below line, only the log lines which contain "Req" will be sent to EFK.
if $syslogfacility-text == 'local0' and ($msg contains 'Req #' or $msg contains 'Req #') then @@efk.k3.kaiostech.com:514

# local5 is for cumulis_fe3.out file
local5.*                                                 @@efk.k3.kaiostech.com:514

```
# 2. Server side condiguration

On server side , we only need to edit /etc/rsyslog.conf file.

```config
# /etc/rsyslog.conf

$ModLoad imuxsock 
$ModLoad imjournal

# ModLoad is to receive remote message 
$ModLoad imtcp
$InputTCPServerRun 514

# Provides UDP syslog reception, we used tcp so ignore UDP.
#$ModLoad imudp
#$UDPServerRun 514


$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat


$IncludeConfig /etc/rsyslog.d/*.conf

$OmitLocalLogging on

$IMJournalStateFile imjournal.state

########################################################################

#Below part is to create different template to save logs from different client #server.

# efk, efk_anti is the template name
$template efk, "/data/efk_logs/%HOSTNAME%.log"

$template efk_out, "/data/efk_logs/%HOSTNAME%.out"

$template efk_devlogin, "/data/efk_logs/tomcat/%HOSTNAME%.access.log"

$template efk_anti, "/data/efk_logs/tomcat/%HOSTNAME%.antitheft.log"

$template efk_subpo, "/data/efk_logs/nginx/%HOSTNAME%.subpo.log"

# filter out logs from different client and save to different file.
# out, devl, anti is the tag we set in section 1.2
# if the source log is cumulis_fe3.out, then save to /data/efk_logs/%HOSTNAME%.out

if $programname contains "out" then ?efk_out
else if $programname == "devl" then ?efk_devlogin
else if $programname == "anti" then ?efk_anti
else if $programname == "subpo" then ?efk_subpo

# if the log file is not from tomcat or nginx server, it will be fe/ll/dl/ 
# sa/haproxy/nats, we save them all in the directory /data/efk_logs/%HOSTNAME%.log
# 172.31.0.0/16 is the VPC of k3
else if $fromhost-ip startswith "172.31" then ?efk

```

at last, restart rsyslog service:

```
systemctl restart rsyslog

# check if restart is successful
systemctl status rsyslog -l 
```
# 3. Post check.

Server side TCP connection:

```bash
[root@k3-na2-efk-a-001 efk_logs]# lsof -i:514
COMMAND    PID USER   FD   TYPE  DEVICE SIZE/OFF NODE NAME
rsyslogd 27768 root    3u  IPv4 2096322      0t0  TCP *:shell (LISTEN)
rsyslogd 27768 root    4u  IPv6 2096323      0t0  TCP *:shell (LISTEN)
rsyslogd 27768 root   15u  IPv4 2098448      0t0  TCP k3-na2-efk-a-001:shell->k3-na2-ha-a-001:60224 (ESTABLISHED)
rsyslogd 27768 root   18u  IPv4 2099438      0t0  TCP k3-na2-efk-a-001:shell->k3-na2-dl-a-001:56912 (ESTABLISHED)
rsyslogd 27768 root   20u  IPv4 2099440      0t0  TCP k3-na2-efk-a-001:shell->k3-na2-dl-b-001:56664 (ESTABLISHED)
rsyslogd 27768 root   22u  IPv4 2097460      0t0  TCP k3-na2-efk-a-001:shell->k3-na2-fe-a-001:60334 (ESTABLISHED)
rsyslogd 27768 root   24u  IPv4 2097462      0t0  TCP k3-na2-efk-a-001:shell->k3-na2-fe-b-001:36458 (ESTABLISHED)
rsyslogd 27768 root   26u  IPv4 2097466      0t0  TCP k3-na2-efk-a-001:shell->k3-na2-nats-b-001:60374 (ESTABLISHED)
rsyslogd 27768 root   28u  IPv4 2098456      0t0  TCP k3-na2-efk-a-001:shell->k3-na2-ll-b-001:38834 (ESTABLISHED)
rsyslogd 27768 root   30u  IPv4 2097468      0t0  TCP k3-na2-efk-a-001:shell->k3-na2-nats-a-001:56790 (ESTABLISHED)
rsyslogd 27768 root   32u  IPv4 2097470      0t0  TCP k3-na2-efk-a-001:shell->k3-na2-nats-c-001:42298 (ESTABLISHED)
rsyslogd 27768 root   34u  IPv4 2097472      0t0  TCP k3-na2-efk-a-001:shell->k3-na2-ll-a-001:43644 (ESTABLISHED)
rsyslogd 27768 root   36u  IPv4 2097475      0t0  TCP k3-na2-efk-a-001:shell->k3-na2-tomc-c-001:35756 (ESTABLISHED)
rsyslogd 27768 root   39u  IPv4 2284176      0t0  TCP k3-na2-efk-a-001:shell->k3-na2-sa-d-001:55238 (ESTABLISHED)
rsyslogd 27768 root   40u  IPv4 2290929      0t0  TCP k3-na2-efk-a-001:shell->k3-na2-ngin-a-001:58482 (ESTABLISHED)
rsyslogd 27768 root   42u  IPv4 2291025      0t0  TCP k3-na2-efk-a-001:shell->k3-na2-ngin-c-001:40180 (ESTABLISHED)
rsyslogd 27768 root   45u  IPv4 2399253      0t0  TCP k3-na2-efk-a-001:shell->k3-na2-tomc-a-001:35492 (ESTABLISHED)
```

Check client logs on central server:

```bash
[root@k3-na2-efk-a-001 efk]# cd /data/efk_logs/

[root@k3-na2-efk-a-001 efk_logs]# tree -f
.
├── ./k3-na2-fe-b-001.log
├── ./k3-na2-ll-a-001.log
├── ./k3-na2-tomc-a-001.log
├── ./kaios3-dl001.log
├── ./kaios3-dl002.log
├── ./kaios3-fe001.log
├── ./kaios3-fe001.out
├── ./kaios3-haproxy001.log
├── ./kaios3-ll002.log
├── ./kaios3-nats-a.log
├── ./kaios3-nats-b.log
├── ./kaios3-nats-c.log
├── ./kaios3-sa-001.log
├── ./nginx
│   ├── ./nginx/k3-na2-ngin-a-001.subpo.log
│   └── ./nginx/k3-na2-ngin-c-001.subpo.log
└── ./tomcat
    ├── ./tomcat/k3-na2-tomc-a-001.access.log
    ├── ./tomcat/k3-na2-tomc-a-001.antitheft.log
    ├── ./tomcat/k3-na2-tomc-c-001.access.log
    └── ./tomcat/k3-na2-tomc-c-001.antitheft.log

3 directories, 28 files
```

# 4. rotation

We must clean the logs timely in case of the logs grow too large.

At first, I want to use the linux inbuild ”logrotate“ to achive rotation, but the mechanism of lograte is to delete the source log or recreate a file with the same name, but I notice that client will become unable to send log lines if the log file on server side is delete even if you create a new one with the same name. only restart rsyslog could recover.

so we have to write a rotation script to achive this:

```bash
#! /bin/bash

# run the script as root user
log_dir=$1
today=`date +%Y%m%d`


function backup_log(){

# Must excude the backup log files
for stuff in `ls ${log_dir}/|grep -v "[0-9]$"`;do

    # if the ${stuff} is the log file
    if [ -f ${log_dir}/${stuff} ];then
    record=`du -sb ${log_dir}/${stuff}`
    size_byte=`echo ${record}|awk '{print $1}'`
    size=$[${size_byte}/1024]
        if [ ${size} -gt 10240 ];then
        echo -n "${log_dir}/${stuff} is larger than 10MB, deleting..  "
        cp ${log_dir}/${stuff} ${log_dir}/${stuff}.${today} && \
        cat /dev/null > ${log_dir}/${stuff}
        [ $? -eq 0 ] && echo "OK" || echo "Failed"
        fi
  
    # if the ${stuff} is tomcat or nginx directory
    elif [ -d ${log_dir}/${stuff} ] && [ "${stuff}" != "not_match" ] && [ "${stuff}" != "pos" ];then
        log_dir=${log_dir}/${stuff}
        backup_log ${log_dir}
        log_dir=$1
    fi

done
}

#====================================================================

echo -e "====================${today}==================\n"

# Abort invalid input
if [ ! -d ${log_dir} ] || [ "${log_dir}x" == "x" ] || [[ ${log_dir} =~ /$ ]];then
echo "The 1st parameter must have and must be a directory which is not end with "/", Aborting.."
exit 1
fi

# delete the backuped log whose mtime is lagger than 10
echo "=========Below file is created 10 days ago, delete======"

files=`find ${log_dir} -mtime +10 -name "*.log.*"|awk -F '/' '{print $NF}'`
[ "x${files}" == "x" ] && [ $? -eq 0 ]
echo "No such file  is found"

[ "x${files}" != "x" ] && [ $? -eq 0 ]
echo "${files}"


find ${log_dir} -mtime +10 -name "*.log.*" -exec rm -rf {} \;

# Cp the log file to .log.<date +%Y%m%d> when the size is bigger than 15MB
# clean the log file but don't delete it
# just run the function defined top

backup_log ${log_dir}

echo "EFK source log rotation complete."

```
and set a crontab to run it every Monday and Thursday:

```bash
0 0 * * 1,4 /data/bin/rotation.sh /data/efk_logs >> /data/bin/rotation.log 2>&1
```

The script will do :

* copy(backup) the log which is bigger than 10MB and clean up the source file without delete it .

* delete the backuped log whose mtime is larger than 10days.

```
[root@k5-na2-efk-a-001 bin]# ./rotation.sh /data/efk_logs
====================20190610==================

=========Below file is created 5 days ago, delete======
k5-na2-fe-0.log.20190603
k5-na2-fe-b-001.log.20190602
k5-na2-fe-0.log.20190604
k5-na2-fe-b-001.log.20190605
k5-na2-ll-c.log.20190606
k5-na2-ll-0.log.20190604
k5-na2-ll-c.log.20190604
k5-na2-ll-c.log.20190602
k5-na2-fe-c-001.log.20190605
k5-na2-dl-0.log.20190606
k5-na2-fe-b-001.log.20190604
k5-na2-ha-b-001.log.20190604
k5-na2-fe-b-001.log.20190606
k5-na2-fe-c-001.log.20190602
k5-na2-dl-0.log.20190604
k5-na2-ll-0.log.20190602
k5-na2-dl-0.log.20190605
k5-na2-ll-0.log.20190603
k5-na2-dl-0.log.20190603
k5-na2-fe-0.log.20190602
k5-na2-ha-b-001.log.20190605
k5-na2-fe-c-001.log.20190603
k5-na2-fe-c-001.log.20190606
k5-na2-fe-0.log.20190606
k5-na2-fe-b-001.log.20190603
k5-na2-fe-c-001.log.20190604
k5-na2-fe-0.log.20190605
k5-na2-ha-b-001.log.20190606
k5-na2-ll-c.log.20190603
k5-na2-ll-0.log.20190606
k5-na2-ha-a-001.log.20190606
k5-na2-ll-c.log.20190605
k5-na2-dl-0.log.20190602
k5-na2-ha-a-001.log.20190604
k5-na2-ll-0.log.20190605
k5-na2-ha-a-001.log.20190605
/data/efk_logs/k5-na2-dl-0.log is larger than 2GB, saving..  OK
/data/efk_logs/k5-na2-fe-0.log is larger than 2GB, saving..  OK
/data/efk_logs/k5-na2-fe-b-001.log is larger than 2GB, saving..  OK
/data/efk_logs/k5-na2-fe-c-001.log is larger than 2GB, saving..  OK
/data/efk_logs/k5-na2-ha-a-001.log is larger than 2GB, saving..  OK
/data/efk_logs/k5-na2-ha-b-001.log is larger than 2GB, saving..  OK
/data/efk_logs/k5-na2-ll-0.log is larger than 2GB, saving..  OK
/data/efk_logs/k5-na2-ll-c.log is larger than 2GB, saving..  OK
EFK source log rotation complete.

```