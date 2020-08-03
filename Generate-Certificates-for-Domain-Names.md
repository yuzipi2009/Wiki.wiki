If you need to generate certificates for the domain names pointing to one of our Haproxy server, then you might have a hard time figuring out how to do.

This Wiki is here to help .


We are using Letsencrypt to generate our certificates. Because Letsencrypt (and actually everybody) generates certificates for a limited amount of time, you need to resolve 2 problems:

1. Generate the certificate for the very first time

2. Renew the certificates periodically

Over time, you may also encounter:

3. Add a new domain name in the list of already managed domain names.


For all the 3 above, we are going to make use of certbot-auto (https://certbot.eff.org/)



# 1. Generate the certificates for the very first time

## 1.1 Log to HAProxy

You must do that on the Server that is going to resolve the IP addresses of all the domain names for which you would like to generate the certificates for.

The reason for that is because Letsencrypt wants to make sure you are the true owner of the domain names and you have the full control of the DNS. There is no work around.

## 1.2 Install certbot-auto

git clone https://github.com/certbot/certbot

Documentations can be found on https://certbot.eff.org


## 1.3 Turn Off IPv6

You have to turn off IPv6 on HAProxy since certbot won't work very well.

```bash
# disable ipv6 on all interfaces
echo 1 > /proc/sys/net/ipv6/conf/eth0/disable_ipv6
echo 1 > /proc/sys/net/ipv6/conf/eth1/disable_ipv6
echo 1 > /proc/sys/net/ipv6/conf/eth2/disable_ipv6
echo 1 > /proc/sys/net/ipv6/conf/eth3/disable_ipv6
echo 1 > /proc/sys/net/ipv6/conf/lo/disable_ipv6
```

## 1.4 Make sure there is no remain of old letsencrypt certs

Remove any remain of letsencrypt

```
mv /etc/letsencrypt /etc/letsencrypt.backup
```

## 1.5 Define all the domain names in the DNS

Make sure to have defined ALL the domain names into the DNS before executing
the next step. For example, the below command is going to output the actual IP addresses of all the requested domain names:

```
root@kaios5-haproxy001 ~/certbot # dn_list="kaiostech.com,api.kaiostech.com,auth.kaiostech.com,detectportal.kaiostech.com,lbs.kaiostech.com,push.kaiostech.com,sc.kaiostech.com,services.kaiostech.com,storage.kaiostech.com,update.kaiostech.com"
root@kaios5-haproxy001 ~/certbot # for i in `echo ${dn_list} | sed 's/,/ /g'`; do dig $i | grep -P 'kaiostech.com.\s+\S+\s+IN\s+A\s+\S+'; done
kaiostech.com.		60	IN	A	34.206.195.150
api.kaiostech.com.	60	IN	A	34.206.195.150
auth.kaiostech.com.	60	IN	A	34.206.195.150
detectportal.kaiostech.com. 60	IN	A	34.206.195.150
lbs.kaiostech.com.	60	IN	A	34.206.195.150
push.kaiostech.com.	60	IN	A	34.206.195.150
sc.kaiostech.com.	60	IN	A	34.206.195.150
services.kaiostech.com.	60	IN	A	34.206.195.150
storage.kaiostech.com.	60	IN	A	34.206.195.150
update.kaiostech.com.	60	IN	A	34.206.195.150
root@kaios5-haproxy001 ~/certbot # 
```

In the example above, you can see that all the domain names are pointing to the same IP address (which is the HAProxy Public IP Address).


## 1.6 Stop HAProxy (if it is already running)

Certbot is going to create his own socket to listen on ports 80 and 443.

If HAPRoxy is already running, then it will occupy these ports preventing certbot
from being executed.

IMPORTANT NOTE: This section is supposed to talk about a very first setup where HAProxy is still not in production. So shutting down HAProxy shouldn't disrupt any service in use. If it is, then you are looking at the wrong place. See other sections below.


```
killall haproxy
```

## 1.7 Generate the certs

```
root@kaios5-haproxy001 ~/certbot # ./certbot-auto certonly --standalone -d kaiostech.com,api.kaiostech.com,auth.kaiostech.com,detectportal.kaiostech.com,lbs.kaiostech.com,push.kaiostech.com,sc.kaiostech.com,services.kaiostech.com,storage.kaiostech.com,update.kaiostech.com
Saving debug log to /var/log/letsencrypt/letsencrypt.log
Plugins selected: Authenticator standalone, Installer None
Enter email address (used for urgent renewal and security notices) (Enter 'c' to
cancel): raffi.semerciyan@kaiostech.com

-------------------------------------------------------------------------------
Please read the Terms of Service at
https://letsencrypt.org/documents/LE-SA-v1.2-November-15-2017.pdf. You must
agree in order to register with the ACME server at
https://acme-v01.api.letsencrypt.org/directory
-------------------------------------------------------------------------------
(A)gree/(C)ancel: A

-------------------------------------------------------------------------------
Would you be willing to share your email address with the Electronic Frontier
Foundation, a founding partner of the Let's Encrypt project and the non-profit
organization that develops Certbot? We'd like to send you email about EFF and
our work to encrypt the web, protect its users and defend digital rights.
-------------------------------------------------------------------------------
(Y)es/(N)o: No
Obtaining a new certificate
Performing the following challenges:
http-01 challenge for kaiostech.com
http-01 challenge for api.kaiostech.com
http-01 challenge for auth.kaiostech.com
http-01 challenge for detectportal.kaiostech.com
http-01 challenge for lbs.kaiostech.com
http-01 challenge for push.kaiostech.com
http-01 challenge for sc.kaiostech.com
http-01 challenge for services.kaiostech.com
http-01 challenge for storage.kaiostech.com
http-01 challenge for update.kaiostech.com
Waiting for verification...
Cleaning up challenges

IMPORTANT NOTES:
 - Congratulations! Your certificate and chain have been saved at:
   /etc/letsencrypt/live/kaiostech.com/fullchain.pem
   Your key file has been saved at:
   /etc/letsencrypt/live/kaiostech.com/privkey.pem
   Your cert will expire on 2018-05-21. To obtain a new or tweaked
   version of this certificate in the future, simply run certbot-auto
   again. To non-interactively renew *all* of your certificates, run
   "certbot-auto renew"
 - Your account credentials have been saved in your Certbot
   configuration directory at /etc/letsencrypt. You should make a
   secure backup of this folder now. This configuration directory will
   also contain certificates and private keys obtained by Certbot so
   making regular backups of this folder is ideal.
 - If you like Certbot, please consider supporting our work by:

   Donating to ISRG / Let's Encrypt:   https://letsencrypt.org/donate
   Donating to EFF:                    https://eff.org/donate-le

root@kaios5-haproxy001 ~/certbot # 
```

## 1.8 Generate the combo.pem file.

If everything went well so far, then you should have:

```
root@kaios5-haproxy001 ~ # cd /etc/letsencrypt/live/kaiostech.com
root@kaios5-haproxy001 /etc/letsencrypt/live/kaiostech.com # ll
total 16
drwxr-xr-x 2 root root   104 Feb 20 20:52 .
drwx------ 3 root root    26 Feb 20 20:51 ..
-rw-r--r-- 1 root root   543 Feb 20 20:51 README
lrwxrwxrwx 1 root root    37 Feb 20 20:51 cert.pem -> ../../archive/kaiostech.com/cert1.pem
lrwxrwxrwx 1 root root    38 Feb 20 20:51 chain.pem -> ../../archive/kaiostech.com/chain1.pem
lrwxrwxrwx 1 root root    42 Feb 20 20:51 fullchain.pem -> ../../archive/kaiostech.com/fullchain1.pem
lrwxrwxrwx 1 root root    40 Feb 20 20:51 privkey.pem -> ../../archive/kaiostech.com/privkey1.pem
root@kaios5-haproxy001 /etc/letsencrypt/live/kaiostech.com # 
```

This is where the combo.pem file is expected (HAProxy is actually expecting it here - see HAProxy configuration file).


This combo file is easily generated by concatenating several files together as shown below:

```
export ROOT_CA=/root/root_ca
export CERT_DIR=/etc/letsencrypt/live
export DN=kaiostech.com

cat $CERT_DIR/${DN}/fullchain.pem \
    $CERT_DIR/${DN}/privkey.pem \
    $ROOT_CA/root.pem \
    $ROOT_CA/x3.pem \
    $ROOT_CA/x4.pem > ${CERT_DIR}/${DN}/combo.pem
```


where /root/root_ca contains the root and intermediate certificates of Let's encrypt.

```
root@kaios5-haproxy001 ~ # ll /root/root_ca/
total 24
drwxr-xr-x  2 root root   66 Jun 27  2017 .
dr-xr-x--- 12 root root 4096 Feb 15 19:55 ..
-rwxr-xr-x  1 root root 1939 Jun 27  2017 root.pem
-rwxr-xr-x  1 root root 1647 Jun 27  2017 x3.pem
-rwxr-xr-x  1 root root 1647 Jun 27  2017 x4.pem
root@kaios5-haproxy001 ~ # 

```

These files should be publicly available and can be downloaded from Letsencrypt.

At the time writing this document, they were available at:

https://letsencrypt.org/certificates/

You would need:

root.pem is called **ISRG Root X1 (self-signed)**  
x3.pem is called **Let’s Encrypt Authority X3 (IdenTrust cross-signed)**  
x4.pem is called **Let’s Encrypt Authority X4 (IdenTrust cross-signed)**

Names may change in future and if their certificates get compromised they may 
even create new ones like X5 and X6. So you have to adapt and adjust accordingly.


## 1.9 Start HAProxy

You can now start HAProxy with it configuration pointing to that combo file like:


```config
frontend kaiostech_443
        bind *:443 ssl crt /etc/letsencrypt/live/"${DN}"/combo.pem
 ```


# 2. Renew the certificates periodically

Once certificates are generated, renewing them is easy with certbot.

# 2.1 Cronjob

Renewing once a week is more than enough (don't try too often because you have quota. IF you exceed quota, you might not be able to generate certificates in urgency).

Hence the following cronjob (every Monday a 7PM UTC)

```
root@kaios5-haproxy001 ~ # crontab -l
0 19 * * MON /data/tools/repository/haproxy/sbin/renew_cert.sh
root@kaios5-haproxy001 ~ # 
```

# 2.2 renew_cert.sh

For renew_cert.sh script content, refer to [Fine Tuning HAProxy](http://dev.empowerthings.com/tct/empowerthings/wikis/fine-tuning-haproxy#9-haproxy-starter-script-restart-haproxysh)  



If things get wrong, then a full regeneration in urgency might be the solution depending on your case.


# 3. Add a new domain name in the list of already managed domain names

We failed so far. The script just hangs or lead to an error. 

Write and complete this section if you know how to do and you read this!

At the time writing this document, the only way is to start from scratch as describe in first section above ... .

```
root@kaios5-haproxy001 ~/certbot # ./certbot-auto certonly --standalone -d kaiostech.com -d api.kaiostech.com -d auth.kaiostech.com -d detectportal.kaiostech.com -d lbs.kaiostech.com -d push.kaiostech.com -d sc.kaiostech.com -d services.kaiostech.com -d storage.kaiostech.com -d update.kaiostech.com
Saving debug log to /var/log/letsencrypt/letsencrypt.log
Plugins selected: Authenticator standalone, Installer None
Obtaining a new certificate
Performing the following challenges:
http-01 challenge for kaiostech.com
http-01 challenge for api.kaiostech.com
http-01 challenge for auth.kaiostech.com
http-01 challenge for detectportal.kaiostech.com
http-01 challenge for lbs.kaiostech.com
http-01 challenge for push.kaiostech.com
http-01 challenge for sc.kaiostech.com
http-01 challenge for services.kaiostech.com
http-01 challenge for storage.kaiostech.com
http-01 challenge for update.kaiostech.com
Waiting for verification...
Cleaning up challenges                   **# <== it get stuck forever here ...** 
```




```
root@kaios5-haproxy001 ~/certbot # ./certbot-auto certonly --standalone -d kaiostech.com -d api.kaiostech.com -d auth.kaiostech.com -d detectportal.kaiostech.com -d lbs.kaiostech.com -d push.kaiostech.com -d sc.kaiostech.com -d services.kaiostech.com -d storage.kaiostech.com -d update.kaiostech.com
Saving debug log to /var/log/letsencrypt/letsencrypt.log
Plugins selected: Authenticator standalone, Installer None
Obtaining a new certificate
Performing the following challenges:
http-01 challenge for kaiostech.com
http-01 challenge for api.kaiostech.com
http-01 challenge for auth.kaiostech.com
http-01 challenge for detectportal.kaiostech.com
http-01 challenge for lbs.kaiostech.com
http-01 challenge for push.kaiostech.com
http-01 challenge for sc.kaiostech.com
http-01 challenge for services.kaiostech.com
http-01 challenge for storage.kaiostech.com
http-01 challenge for update.kaiostech.com
Waiting for verification...
Cleaning up challenges
Failed authorization procedure. sc.kaiostech.com (http-01): urn:acme:error:connection :: The server could not connect to the client to verify the domain :: Fetching http://sc.kaiostech.com/.well-known/acme-challenge/A8KKePdQ71enYVH2ckHYPIWydVhOLxX8bMeBvBK97FI: Connection reset by peer

IMPORTANT NOTES:
 - The following errors were reported by the server:

   Domain: sc.kaiostech.com
   Type:   connection
   Detail: Fetching
   http://sc.kaiostech.com/.well-known/acme-challenge/A8KKePdQ71enYVH2ckHYPIWydVhOLxX8bMeBvBK97FI:
   Connection reset by peer

   To fix these errors, please make sure that your domain name was
   entered correctly and the DNS A/AAAA record(s) for that domain
   contain(s) the right IP address. Additionally, please check that
   your computer has a publicly routable IP address and that no
   firewalls are preventing the server from communicating with the
   client. If you're using the webroot plugin, you should also verify
   that you are serving files from the webroot path you provided.
root@kaios5-haproxy001 ~/certbot # 

```
