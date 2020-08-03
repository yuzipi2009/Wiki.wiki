
# References:
https://medium.com/@pawilon/tuning-your-linux-kernel-and-haproxy-instance-for-high-loads-1a2105ea553e  

https://medium.freecodecamp.org/load-testing-haproxy-part-1-f7d64500b75d  
https://medium.freecodecamp.org/load-testing-haproxy-part-2-4c8677780df6  
https://medium.freecodecamp.org/how-we-fine-tuned-haproxy-to-achieve-2-000-000-concurrent-ssl-connections-d017e61a4d27  
https://www.linangran.com/?p=547  
 


# 1. See first how to compile HAProxy from source code.

[Compiling HAProxy from source code](http://dev.empowerthings.com/tct/empowerthings/wikis/compiling-haproxy-from-source-code)  

# 2. Modify /etc/security/limits.conf

```config
* soft nofile 1000000
* hard nofile 1000000
# Limiting the number of processes to 4096 to avoid (accidental) fork bomb.
* soft nproc  4096
* hard nproc  4096

# To setup a limit for root, * is not taken into account. You have to explicitly
# use setup the limit for 'root' account!
root soft nofile 1000000
root hard nofile 1000000
root soft nproc  4096
root hard nproc  4096
```

# 3. Append to end of /etc/sysctl.conf

```ini
# sysctl settings are defined through files in
# /usr/lib/sysctl.d/, /run/sysctl.d/, and /etc/sysctl.d/.
#
# Vendors settings live in /usr/lib/sysctl.d/.
# To override a whole file, create a new file with the same in
# /etc/sysctl.d/ and put new settings there. To override
# only specific settings, add a file with a lexically later
# name in /etc/sysctl.d/ and put new settings there.
#
# For more information, see sysctl.conf(5) and sysctl.d(5).

##############################################################
# KaiOS Specific Optimization
# RS - 2017/11/14
#

fs.nr_open = 1000000
fs.file-max = 1000000

# net.ipv4.tcp_rmem = 1024   4096   16384
# net.ipv4.tcp_wmem = 1024   4096   16384
net.ipv4.tcp_moderate_rcvbuf = 0

net.ipv4.tcp_max_syn_backlog = 32768
net.core.somaxconn = 32768
net.core.netdev_max_backlog = 32768
net.ipv4.ip_local_port_range=1024 65535

# Disable Syn Cookies check
net.ipv4.tcp_syncookies = 1
net.ipv4.tcp_abort_on_overflow = 1
net.ipv4.tcp_synack_retries = 3

# Allow reuse of sockets in TIME_WAIT state for new connections
# only when it is safe from the network stack perspective.
net.ipv4.tcp_tw_reuse = 1
```

To force the new settings from being taken into account:  
```bash
sysctl -p
```

# 4. Configure Rsyslog 

so that to save haproxy log into a separate file  
(by default, all haproxy log are going to /var/log/messages)  

Modify  /etc/rsyslog.conf as follow:  

@line 54: Change from:  
```
# Log anything (except mail) of level info or higher.
# Don't log private authentication messages!
*.info;mail.none;authpriv.none;cron.none                /var/log/messages
```
To:
```
# Log anything (except mail) of level info or higher.
# Don't log private authentication messages!
*.info;local0.none;mail.none;authpriv.none;cron.none                /var/log/messages
```

@line 75, Add:
```
# HAProxy
local0.*                                              /data/logs/haproxy.log
```


Change SELinux context of the directory to allow HAProxy creating a log file there:  
```
chcon system_u:object_r:var_log_t:s0 /data/logs
```

Restart Rsyslog to take the changes into account:   
```bash
systemctl restart rsyslog.service  
```

# 5. Configure logrotate 

In order to avoid the log file to grow indefinitely, we have to logrotate it  
from time to time.  

In /etc/logrotate.d, create a new file called haproxy with the below content:  

```
/data/logs/haproxy.log {
    daily 
    sharedscripts
    create 0644 root root
    rotate 1000
    size 10M
    dateext
    dateformat -%Y%m%d%H
    missingok
    postrotate
	/bin/kill -HUP `cat /var/run/syslogd.pid 2> /dev/null` 2> /dev/null || true
    endscript
}
```

To take the change into effect, restart crond:  
```
systemctl restart crond.service
```

# 7. Create Multiple Network Cards.

In order to work around the 64k limit per Ethernet network card, we are are  
going to create 3 more Ethernet network cards on AWS and assign it to the  
instance in SAME VPC and attach SAME SECURITY GROUP.  

For details, see:  
https://www.internetstaff.com/multiple-ec2-network-interfaces-on-red-hat-centos-7/  


To summarize:  

## 7.1 Add Network Card from AWS Console

Be aware that each instance has a limitation in term of number of supported network cards. We are using m4.2xlarge instances for HAProxy and it can support up to 4 network cards.

When adding them, make sure to wait 30 seconds after each attachment before going to the next as the AWS console may complain about "network card slot already in use" if too fast.

## 7.2 Modify /etc/sysconfig/network as follow:

Once the network cards attached, login to the server and modify the configuration as follow:


```ini
NETWORKING=yes
NOZEROCONF=yes
GATEWAYDEV=eth0
```


## 7.3 Create /etc/sysconfig/network-scripts/ifcfg-eth1:
```ini
BOOTPROTO="dhcp"
DEVICE="eth1"
ONBOOT="yes"
TYPE="Ethernet"
USERCTL="yes"
IPV6INIT="no"
PEERDNS="yes"
PERSISTENT_DHCLIENT="1"
```

## 7.4 Create /etc/sysconfig/network-scripts/ifcfg-eth2:
```ini
BOOTPROTO="dhcp"
DEVICE="eth2"
ONBOOT="yes"
TYPE="Ethernet"
USERCTL="yes"
IPV6INIT="no"
PEERDNS="yes"
PERSISTENT_DHCLIENT="1"
```

## 7.5 Create /etc/sysconfig/network-scripts/ifcfg-eth3:
```ini
BOOTPROTO="dhcp"
DEVICE="eth3"
ONBOOT="yes"
TYPE="Ethernet"
USERCTL="yes"
IPV6INIT="no"
PEERDNS="yes"
PERSISTENT_DHCLIENT="1"
```


## 7.6 Create /etc/sysconfig/network-scripts/route-eth1
```
default via 172.31.0.1 dev eth1 table 2
172.31.0.0/20 dev eth1 src 172.31.13.225 table 2
```

where:  
    - 172.31.0.1 is the gateway address (check the AWS settings and defaults
of eth0).  
    - 172.31.0.0/20 is the VPC subnet mask (check the VPC settings in AWS or
     what is set in eth0)  
    - 172.31.13.225 is the eth1 assigned IP address by AWS.  


## 7.7 With same logic, create /etc/sysconfig/network-scripts/route-eth2
```
default via 172.31.0.1 dev eth2 table 3
172.31.0.0/20 dev eth2 src 172.31.14.43 table 3
```

## 7.8 and create /etc/sysconfig/network-scripts/route-eth3
```
default via 172.31.0.1 dev eth3 table 4
172.31.0.0/20 dev eth3 src 172.31.15.86 table 4
```

(NOTE: the table index has been incremented for each network card)  


## 7.9 Create /etc/sysconfig/network-scripts/rule-eth1

```
from 172.31.13.225/32 table 2
```

where:  
    - 172.31.13.225 is the eth1 assigned IP address by AWS and 'table 2' is
      the table index assigned to eth1 by you at step 7.5 above.  

## 7.10 Create /etc/sysconfig/network-scripts/rule-eth2

```
from 172.31.14.43/32 table 3
```


## 7.11 Create /etc/sysconfig/network-scripts/rule-eth3

```
from 172.31.15.86/32 table 4
```


## 7.12 Restart the network

```bash
systemctl restart network
```

# 8. Modify NRPE configuration

In order to be monitored, NRPE should authorize Centreon to access it:  

Create /etc/nrpe.d/nrpe.cfg  

```ini
allowed_hosts=172.31.73.185/32
```

where:   
       - 172.31.73.185 is the IP address of Centreon server.  

Restart NRPE:   
```bash
systemctl restart nrpe
```

# 9. haproxy starter script (restart-haproxy.sh)  

Make sure to have the latest version of restart-haproxy.sh.  
  
At the date of this document (which might be old if you read this doc few or   
more months after February 2018), this is the content:  

```bash
#!/bin/bash -x

# Finding out the current script directory and name out of how we have been called
export HAPROXY_SBIN_DIR=`dirname $0`
export HAPROXY_BASE_DIR=`cd ${HAPROXY_SBIN_DIR}/..; pwd`

export HAPROXY=${HAPROXY_BASE_DIR}/sbin/haproxy

#echo "HAPROXY=${HAPROXY}"
#echo "HAPROXY_BASE_DIR=${HAPROXY_BASE_DIR}"

export IP1="172.31.1.177"
export IP2="172.31.11.74"
export IP3="172.31.13.149"
export IP4="172.31.11.190"

logger "haproxy restart ..."

sudo /sbin/iptables -I INPUT -p tcp -m multiport --dports 80,443,8080,8443 --syn -j DROP

sudo HAPROXY_BASE_DIR="${HAPROXY_BASE_DIR}" DN=kaiostech.com ENV_NAME=Kaios5-Prod IP1=${IP1} IP2=${IP2} IP3=${IP3} IP4=${IP4}  ${HAPROXY} -V -d -D -f "${HAPROXY_BASE_DIR}/etc/configuration.conf" -p "${HAPROXY_BASE_DIR}/var/run/haproxy.pid" >"${HAPROXY_BASE_DIR}/var/logs/haproxy.out" 2>&1

sudo /sbin/iptables -D INPUT -p tcp -m multiport --dports 80,443,8080,8443 --syn -j DROP

logger "haproxy has restarted ..."
```

# 10 Certificates Automatic Renewal 

## 10.1 Directory requirement

```bash
mkdir /var/lib/haproxy
chown -R haproxy:haproxy /var/lib/haproxy
```

## 10.2 renew-cert.sh

```bash
#!/bin/bash

# Finding out the current script directory and name out of how we have been called
export HAPROXY_SBIN_DIR=`dirname $0`
export HAPROXY_BASE_DIR=`cd ${HAPROXY_SBIN_DIR}/..; pwd`
export HAPROXY_RESTART="${HAPROXY_SBIN_DIR}/restart-haproxy.sh"

export CERTBOT_HOME=/root/certbot
export HAPROXY_HOME=${HAPROXY_BASE_DIR}
export ROOT_CA=/root/root_ca
export CERT_DIR=/etc/letsencrypt/live
export DN=kaiostech.com
export PIER=kaios5-haproxy002

# Run certbot to renew the cert, if successful, create the combo cert

${CERTBOT_HOME}/certbot-auto renew --preferred-challenges http --webroot --webroot-path /var/lib/haproxy && \

echo "========================================"
echo "Creating the combo file ..."
cat $CERT_DIR/${DN}/fullchain.pem \
    $CERT_DIR/${DN}/privkey.pem \
    $ROOT_CA/root.pem \
    $ROOT_CA/x3.pem \
    $ROOT_CA/x4.pem > ${CERT_DIR}/${DN}/combo.pem

#
# Gracefully restart HAPROXY
#
${HAPROXY_RESTART}

#
# copy the cert to the keepalived pier
#
scp /$CERT_DIR/${DN}/combo.pem ${PIER}:/${CERT_DIR}/${DN}/combo.pem

# copy to 002
scp /etc/letsencrypt/live/${DN}/combo.pem ${PIER}:/etc/letsencrypt/live/${DN}/combo.pem
ssh ${PIER} "cd /data/tools/repository/haproxy/ && ./restart-haproxy.sh"
```

## 10.3 Crontab Job Setup

As root:
```bash
crontab -e
```

and input the following line:

```
0 19 * * MON /data/tools/repository/haproxy/sbin/renew_cert.sh
```

# 11. haproxy/configuration.conf

```config
global
	log /dev/log	local0
        maxconn 100000
	user haproxy
	group haproxy
	daemon
	ssl-default-bind-ciphers kEECDH+aRSA+AES:kRSA+AES:+AES256:RC4-SHA:!kEDH:!LOW:!EXP:!MD5:!aNULL:!eNULL
	lua-load "${HAPROXY_BASE_DIR}"/etc/acme-http01-webroot.lua
        tune.ssl.cachesize 1000000


	# Turn on stats unix socket. 
	# Yes, for each process we have to assign a unix socket.
	stats socket /var/lib/haproxy/stats1 uid 0 gid 0 mode 0440 level admin process 1
	stats socket /var/lib/haproxy/stats2 uid 0 gid 0 mode 0440 level admin process 2
      	stats socket /var/lib/haproxy/stats3 uid 0 gid 0 mode 0440 level admin process 3
	stats socket /var/lib/haproxy/stats4 uid 0 gid 0 mode 0440 level admin process 4
	stats socket /var/lib/haproxy/stats5 uid 0 gid 0 mode 0440 level admin process 5
	stats socket /var/lib/haproxy/stats6 uid 0 gid 0 mode 0440 level admin process 6

	#chroot "${HAPROXY_BASE_DIR}"
	# Mapping process to CPU
        nbproc 6
	cpu-map 1 0
	cpu-map 2 1
	cpu-map 3 2
	cpu-map 4 3
	cpu-map 5 4
	cpu-map 6 5

defaults
	log global
        balance roundrobin
#        balance leastconn
	option dontlognull
        backlog 32768
	timeout http-request 5m
	timeout client 30000
	timeout connect 30000
	timeout server 30000
	option forwardfor

listen haproxy
       bind *:1080 process 1
       bind *:1081 process 2
       bind *:1082 process 3
       bind *:1083 process 4
       bind *:1084 process 5
       bind *:1085 process 6

       mode http
       stats show-node
       stats refresh 10s
       stats enable
       stats uri /stats
       stats hide-version
       stats show-desc "${ENV_NAME}"
       stats auth admin:7310Miramar!

frontend kaiostech_443
        bind *:443 ssl crt /etc/letsencrypt/live/"${DN}"/combo.pem
        maxconn 100000
	mode http
        option httplog
        option http-server-close
	option http-keep-alive

        timeout client 30m

        # Protection against DDOS attack (limit to 5 TPS per source IP addresses)
        stick-table type ip size 200k expire 30s store conn_rate(5s)

        # Allow clean known IPs to bypass the filter
        tcp-request connection accept if { src -f etc/whitelist.lst }

        # Shut the new connection if over use is detected
        tcp-request connection reject if { src_conn_rate ge 20 }
        tcp-request connection reject if { src_conn_cur ge 10 }
        tcp-request connection track-sc1 src

	acl url_api2	   path_beg  /v2.0
	acl url_api3	   path_beg  /v3.0
	acl url_sc_mani    path_beg  /apps/manifest
	acl url_sc_app	   path_beg  /sc
	acl url_mdm_app    path_beg  /mdm
	acl url_assets_app path_beg  /assets
	acl url_idm_www    path_beg  /idm

	acl host_kaiospartners	hdr(host) -i kaiospartners.com

        acl host_api     hdr(host) -i api."${DN}"
        acl host_api     hdr(host) -i api."${DN}":443
        acl host_auth    hdr(host) -i auth."${DN}"
        acl host_auth    hdr(host) -i auth."${DN}":443
        acl host_service hdr(host) -i services."${DN}"
        acl host_service hdr(host) -i services."${DN}":443
        acl host_storage hdr(host) -i storage."${DN}"
        acl host_storage hdr(host) -i storage."${DN}":443
        acl host_lbs  	 hdr(host) -i lbs."${DN}"
        acl host_lbs  	 hdr(host) -i lbs."${DN}":443
        acl host_dp   	 hdr(host) -i detectportal."${DN}"
        acl host_dp   	 hdr(host) -i detectportal."${DN}":443
        acl host_cep  	 hdr(host) -i push."${DN}"
        acl host_cep  	 hdr(host) -i push."${DN}":443

        acl host_www  	 hdr(host) -i "${DN}"
        acl host_www  	 hdr(host) -i "${DN}:443"

        # In case the user input just kaiostech.com in their browser then it should be
	# redirected to www.kaiostech.com.
        redirect prefix https://www.kaiostech.com code 301 if host_www

	use_backend tomcat_idm_nodes      if host_service url_idm_www
	use_backend nginx_nodes           if host_service url_sc_app
	use_backend nginx_nodes      	  if host_service url_mdm_app
	use_backend nginx_nodes      	  if host_service url_assets_app

	use_backend hmd3_nodes        	  if host_kaiospartners host_service url_api3 
	use_backend hmd3_nodes        	  if host_kaiospartners host_api url_sc_mani
	use_backend hmd3_nodes        	  if host_kaiospartners host_api url_api3
	use_backend hmd3_nodes        	  if host_kaiospartners host_auth url_api3
	use_backend hmd3_nodes        	  if host_kaiospartners host_storage url_api3

	use_backend fe3_nodes        	  if host_service url_api3 
	use_backend fe3_nodes        	  if host_api url_sc_mani
	use_backend fe3_nodes        	  if host_api url_api3
	use_backend fe3_nodes        	  if host_auth url_api3
	use_backend fe3_nodes        	  if host_storage url_api3

	use_backend fe2_nodes	     	  if host_service url_api2
	use_backend fe2_nodes	     	  if host_api url_api2
	use_backend fe2_nodes	     	  if host_auth url_api2
	use_backend fe2_nodes        	  if host_storage url_api2

	use_backend fe2_nodes        	  if host_lbs

	use_backend tomcat_services_nodes if host_service
	use_backend dp_nodes         	  if host_dp
	use_backend cep_nodes        	  if host_cep


frontend kaiostech_80
        bind *:80
        mode http
        option httplog
        option http-server-close
	option http-keep-alive

        # Protection against DDOS attack (limit to 5 TPS per source IP addresses)
        stick-table type ip size 200k expire 30s store conn_rate(5s)

        # Allow clean known IPs to bypass the filter
        tcp-request connection accept if { src -f etc/whitelist.lst }

        # Shut the new connection if over use is detected
        tcp-request connection reject if { src_conn_rate ge 20 }
        tcp-request connection reject if { src_conn_cur ge 10 }
        tcp-request connection track-sc1 src

	acl url_acme_http01 path_beg /.well-known/acme-challenge/

        acl host_www  	 hdr(host) -i "${DN}"
        acl host_www  	 hdr(host) -i "${DN}:80"

	http-request use-service lua.acme-http01 if METH_GET url_acme_http01

        # In case the user input just kaiostech.com in their browser then it should be
	# redirected to www.kaiostech.com.
        redirect prefix https://www.kaiostech.com code 301 if host_www

        acl host_dp   	 hdr(host) -i "detectportal.${DN}"
        acl host_dp   	 hdr(host) -i "detectportal.${DN}:80"

	# Only Detect Portal can be accessed via port 80
	use_backend dp_nodes         if host_dp

frontend kaiostech_8443
	bind *:8443 ssl crt "/etc/letsencrypt/live/${DN}/combo.pem"
	mode http
        option httplog
        option http-server-close
	option http-keep-alive

        # Protection against DDOS attack (limit to 5 TPS per source IP addresses)
        stick-table type ip size 200k expire 30s store conn_rate(5s)

        # Allow clean known IPs to bypass the filter
        tcp-request connection accept if { src -f etc/whitelist.lst }

        # Shut the new connection if over use is detected
        tcp-request connection reject if { src_conn_rate ge 20 }
        tcp-request connection reject if { src_conn_cur ge 10 }
        tcp-request connection track-sc1 src


        acl url_ams        path_beg  /messages
        acl url_ams        path_beg  /message

        acl host_rep hdr(host) -i "push.${DN}:8443"
        acl host_rep hdr(host) -i "update.${DN}:8443"

        use_backend ams_nodes  if host_rep url_ams
        use_backend rep_nodes  if host_rep


backend cep_nodes
	mode http
        option httplog
        option http-server-close
	option http-keep-alive

#	balance leastconn
	balance roundrobin
	timeout server 30m

	# We want to know the original client IP address, port and used scheme at application level.
	option forwardfor
	http-request add-header X-Forwarded-Proto https if { ssl_fc }
	http-request set-header X-Forwarded-Port %[dst_port]
#	http-request replace-value Host (.*):.* \1

	server kaios5-cep-a-001a kaios5-cep-a-001:8080 source "${IP1}" check inter 30s
	server kaios5-cep-a-001b kaios5-cep-a-001:8080 source "${IP2}" check inter 30s
	server kaios5-cep-a-001c kaios5-cep-a-001:8080 source "${IP3}" check inter 30s
	server kaios5-cep-a-001d kaios5-cep-a-001:8080 source "${IP4}" check inter 30s

	server kaios5-cep-c-001a kaios5-cep-c-001:8080 source "${IP1}" check inter 30s
	server kaios5-cep-c-001b kaios5-cep-c-001:8080 source "${IP2}" check inter 30s
	server kaios5-cep-c-001c kaios5-cep-c-001:8080 source "${IP3}" check inter 30s
	server kaios5-cep-c-001d kaios5-cep-c-001:8080 source "${IP4}" check inter 30s

backend rep_nodes
	balance leastconn
	mode http
        option httplog
        option http-server-close
	option http-keep-alive
#
	option redispatch
        timeout server 2m
        timeout connect 30s

	# We want to know the original client IP address, port and used scheme at application level.
	server kaios5-rep-a-001a kaios5-rep-a-001:8080  source "${IP1}" check inter 30s
	server kaios5-rep-a-001b kaios5-rep-a-001:8080  source "${IP2}" check inter 30s
	server kaios5-rep-a-001c kaios5-rep-a-001:8080  source "${IP3}" check inter 30s
	server kaios5-rep-a-001d kaios5-rep-a-001:8080  source "${IP4}" check inter 30s

	server kaios5-rep-c-001a kaios5-rep-c-001:8080 source "${IP1}" check inter 30s
	server kaios5-rep-c-001b kaios5-rep-c-001:8080 source "${IP2}" check inter 30s
	server kaios5-rep-c-001c kaios5-rep-c-001:8080 source "${IP3}" check inter 30s
	server kaios5-rep-c-001d kaios5-rep-c-001:8080 source "${IP4}" check inter 30s


backend fe2_nodes
	mode http
        option httplog
        option http-server-close
	option http-keep-alive

        balance leastconn

	# We want to know the original client IP address, port and used scheme at application level.
        option forwardfor
        http-request set-header X-Forwarded-Port %[dst_port]
        http-request add-header X-Forwarded-Proto https if { ssl_fc }

        server kaios5-fe001v2a kaios5-fe-a-001:8080 source "${IP1}" check inter 30s
        server kaios5-fe001v2b kaios5-fe-a-001:8080 source "${IP2}" check inter 30s
        server kaios5-fe001v2c kaios5-fe-a-001:8080 source "${IP3}" check inter 30s
        server kaios5-fe001v2d kaios5-fe-a-001:8080 source "${IP4}" check inter 30s

        server kaios5-fe002v2a kaios5-fe-c-001:8080 source "${IP1}" check inter 30s
        server kaios5-fe002v2b kaios5-fe-c-001:8080 source "${IP2}" check inter 30s
        server kaios5-fe002v2c kaios5-fe-c-001:8080 source "${IP3}" check inter 30s
        server kaios5-fe002v2d kaios5-fe-c-001:8080 source "${IP4}" check inter 30s

backend fe3_nodes
	mode http
        option httplog
        option http-server-close
	option http-keep-alive

        balance leastconn

	# We want to know the original client IP address, port and used scheme at application level.
        option forwardfor
        http-request set-header X-Forwarded-Port %[dst_port]
        http-request add-header X-Forwarded-Proto https if { ssl_fc }

        server kaios5-fe001v3a kaios5-fe-a-001:8090 source "${IP1}" check inter 30s
        server kaios5-fe001v3b kaios5-fe-a-001:8090 source "${IP2}" check inter 30s
        server kaios5-fe001v3c kaios5-fe-a-001:8090 source "${IP3}" check inter 30s
        server kaios5-fe001v3d kaios5-fe-a-001:8090 source "${IP4}" check inter 30s

        server kaios5-fe002v3a kaios5-fe-c-001:8090 source "${IP1}" check inter 30s
        server kaios5-fe002v3b kaios5-fe-c-001:8090 source "${IP2}" check inter 30s
        server kaios5-fe002v3c kaios5-fe-c-001:8090 source "${IP3}" check inter 30s
        server kaios5-fe002v3d kaios5-fe-c-001:8090 source "${IP4}" check inter 30s

backend hmd3_nodes
	mode http
        option httplog
        option http-server-close
	option http-keep-alive

	# We want to know the original client IP address, port and used scheme at application level.
        option forwardfor
        http-request set-header X-Forwarded-Port %[dst_port]
        http-request add-header X-Forwarded-Proto https if { ssl_fc }

        server kaios5-hmd001v3 kaios5-hmd001:8090 check

backend dp_nodes
	mode http
        option httplog
        option http-server-close
	option http-keep-alive

        mode http
        balance leastconn

	# We want to know the original client IP address, port and used scheme at application level.
        option forwardfor
        http-request set-header X-Forwarded-Port %[dst_port]
        http-request add-header X-Forwarded-Proto https if { ssl_fc }

        server kaios5-fe001a kaios5-fe-a-001:8081 source "${IP1}" check inter 30s
        server kaios5-fe001b kaios5-fe-a-001:8081 source "${IP2}" check inter 30s
        server kaios5-fe001c kaios5-fe-a-001:8081 source "${IP3}" check inter 30s
        server kaios5-fe001d kaios5-fe-a-001:8081 source "${IP4}" check inter 30s

        server kaios5-fe002a kaios5-fe-c-001:8081 source "${IP1}" check inter 30s
        server kaios5-fe002b kaios5-fe-c-001:8081 source "${IP2}" check inter 30s
        server kaios5-fe002c kaios5-fe-c-001:8081 source "${IP3}" check inter 30s
        server kaios5-fe002d kaios5-fe-c-001:8081 source "${IP4}" check inter 30s

backend tomcat_services_nodes
	mode http
        option httplog
        option http-server-close
	option http-keep-alive

        balance source
	cookie JSESSIONID prefix nocache
        hash-type consistent # optional


	# We want to know the original client IP address, port and used scheme at application level.
        option forwardfor
        http-request set-header X-Forwarded-Port %[dst_port]
        http-request add-header X-Forwarded-Proto https if { ssl_fc }

        server kaios5-service001a kaios5-www001:8080 source "${IP1}" check cookie www inter 30s
        server kaios5-service001b kaios5-www001:8080 source "${IP2}" check cookie www inter 30s
        server kaios5-service001c kaios5-www001:8080 source "${IP3}" check cookie www inter 30s
        server kaios5-service001d kaios5-www001:8080 source "${IP4}" check cookie www inter 30s

        server kaios5-service002a kaios5-www002:8080 source "${IP1}" check cookie www inter 30s
        server kaios5-service002b kaios5-www002:8080 source "${IP2}" check cookie www inter 30s
        server kaios5-service002c kaios5-www002:8080 source "${IP3}" check cookie www inter 30s
        server kaios5-service002d kaios5-www002:8080 source "${IP4}" check cookie www inter 30s


backend tomcat_idm_nodes
	mode http
        option httplog
        option http-server-close
	option http-keep-alive

        balance source
	cookie JSESSIONID prefix nocache
        hash-type consistent # optional

	# We want to know the original client IP address, port and used scheme at application level.
        option forwardfor
        http-request set-header X-Forwarded-Port %[dst_port]
        http-request add-header X-Forwarded-Proto https if { ssl_fc }

	server kaios5-idm001a kaios5-www001:8081 source "${IP1}" check inter 30s
	server kaios5-idm001b kaios5-www001:8081 source "${IP2}" check inter 30s
	server kaios5-idm001c kaios5-www001:8081 source "${IP3}" check inter 30s
	server kaios5-idm001d kaios5-www001:8081 source "${IP4}" check inter 30s

        server kaios5-idm002a kaios5-www002:8081 source "${IP1}" check inter 30s
        server kaios5-idm002b kaios5-www002:8081 source "${IP2}" check inter 30s
        server kaios5-idm002c kaios5-www002:8081 source "${IP3}" check inter 30s
        server kaios5-idm002d kaios5-www002:8081 source "${IP4}" check inter 30s


backend nginx_nodes
	mode http
        option httplog
        option http-server-close
	option http-keep-alive

	# We want to know the original client IP address, port and used scheme at application level.
        option forwardfor
        http-request set-header X-Forwarded-Port %[dst_port]
        http-request add-header X-Forwarded-Proto https if { ssl_fc }

	server kaios5-www001a kaios5-www001:8082 source "${IP1}" check inter 30s
	server kaios5-www001b kaios5-www001:8082 source "${IP2}" check inter 30s
	server kaios5-www001c kaios5-www001:8082 source "${IP3}" check inter 30s
	server kaios5-www001d kaios5-www001:8082 source "${IP4}" check inter 30s

        server kaios5-www002a kaios5-www002:8082 source "${IP1}" check inter 30s
        server kaios5-www002b kaios5-www002:8082 source "${IP2}" check inter 30s
        server kaios5-www002c kaios5-www002:8082 source "${IP3}" check inter 30s
        server kaios5-www002d kaios5-www002:8082 source "${IP4}" check inter 30s


backend ams_nodes
        mode http
        option httplog
        option http-server-close
        option http-keep-alive

        # We want to know the original client IP address, port and used scheme at application level.
        option forwardfor
        http-request set-header X-Forwarded-Port %[dst_port]
        http-request add-header X-Forwarded-Proto https if { ssl_fc }

        server kaios5-ams-a-001a kaios5-ams-a-001:8080 source "${IP1}" check inter 30s
        server kaios5-ams-a-001b kaios5-ams-a-001:8080 source "${IP2}" check inter 30s
        server kaios5-ams-a-001c kaios5-ams-a-001:8080 source "${IP3}" check inter 30s
        server kaios5-ams-a-001d kaios5-ams-a-001:8080 source "${IP4}" check inter 30s

        server kaios5-ams-c-001a kaios5-ams-c-001:8080 source "${IP1}" check inter 30s
        server kaios5-ams-c-001b kaios5-ams-c-001:8080 source "${IP2}" check inter 30s
        server kaios5-ams-c-001c kaios5-ams-c-001:8080 source "${IP3}" check inter 30s
        server kaios5-ams-c-001d kaios5-ams-c-001:8080 source "${IP4}" check inter 30s
```

# 12. haproxy/etc/whitelist.lst

This file contains the IP addresses that won't be limited by the DDOS protection.
This is usually the test servers IP addresses used to run some stress load to 
test the system.

```config
34.204.78.116
10.200.163.146
```
