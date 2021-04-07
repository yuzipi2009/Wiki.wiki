# Edit Log

2020-07-22: removed keys.json from the api to simplify the operaion.  
2020-07-23: the gen_key and sign api need one more parameter "platform=mtk" or "platform=unisoc" which is used to distinguish different platform  (tag 0.6)  
2020-07-23: add database infrastructure chapter 6.3.

2020-07-28: **Note: The running version is tag0.6.**  

## In this intruduction I talk about 6 parts:
*  Flow of Generate Private keys for new project (Gen_Key)
*  Flow of Signature package for new project (Signature)
*  Sercurity Concern
*  How to USE （for CPM）
*  How to USE （for Operation Team）
*  Configuration details

Explain some key words used in this page

* `"DB"`: We use mysql as database, it is on signature_server.
* `"package"`: odm upload the unsigned package to sftp_server and download signed package from sftp_server, this package must be ziped.
* `"sftp_server"`: odm upload unsigned package to it, download signed_package and public_key from it.
* `"signature_server"`: the server which used generate_keys and sign package.
* `"haproxy"`: load-balance server which will redirect the api request to the real back-end server.
* `"pid"` : project id. we can get odm_name and project_name by querying pid, "pid-odm-project" mapping can be found in [http://display.kaiostech.com/pid2project.html](http://display.kaiostech.com/pid2project.html).
* `"kaios_admin"` : the person who is eigible to run the apis of ```gen_key``` and ```signature```, normally it is cpm.  
* `"operation_team"` : the person who is eligible to run the ```create_user.sh``` script to create sftp account for odm or ```kaios_admin```.
* `"sftp_account"`: ```kaios_admin``` and ```odm``` will have ```sftp_account``` which is used to login to sftp server, they have different permissions, kaios_admin
is able to view all projects, odm is only able to view his own projects
* `"programe"`: it runs on signature_server which is used to gen_key and signature.
* `"platform"`: the value of ```platform``` is ```mtk``` or ```unisoc```, this is used to switch different scripts.

    

## 1.Gen_Key
Suppose there comes a new project and we plan to generate public/private keys for it. 

* step1: The preparations:
    * kaios_admin(CPM) provides the project_id of this project to operation_team.
    * Operation_team create the sftp account for odm and directories to save the public_key, (the account is used to login sftp server).

* step2-3. Kaios_admin run the API of ```gen_key``` on windows or Linux, the API needs paramters ```"pid"``` and ```"platform"```.  
for example: ```curl -X POST https://internal.sh.kaiostech.com/key -d 'pid=100&platform=unisoc'```

* step4. Programe query database with the ```pid``` to get the ```Odm_name``` and ```Project_name```.  
* step5-6. Programe call ```Gen_key``` api and save all the origin keys files in signature_server and database(base64 format).  
* step7. programe send the ziped public_keys to sftp server, saved in directory SWbuild_Release.
* step8. Programe send back the response to Client.   


```mermaid
sequenceDiagram
    autonumber
    participant Kaios_admin
    participant Haproxy
    participant Signature_Server/DB
    participant Sftp_Server
	

    Sftp_Server ->> Sftp_Server: operation_team create odm account and directories. 
    Kaios_admin->>Haproxy:  run api of gen_key
    Haproxy->>Signature_Server/DB:  redirect the request to signature_server. 
    Signature_Server/DB->>Signature_Server/DB:  Query pid to get project_name and odm_name
    Signature_Server/DB->>Signature_Server/DB:  Gen_keys and saved all origin keys on the server.
    Signature_Server/DB->>Signature_Server/DB:  Save all private root_keys into mysql with base64 format
    Signature_Server/DB->>Sftp_Server: send the ziped public_keys to sftp server
    Signature_Server/DB-->>Kaios_admin:  Send Back the api response success or failed via haproxy
   
```


## 2.Signature 

Suppose there comes a new project and alreday generated keys, now we plan to sign its package. 

* step0: Preparations:
    * Kaios_admin must know the infomration and requirement of this project, for example: pid, preloader or not, signda or not. 
    * Odm upload the unsigned packgae to sftp server.
* step1-2: Kaios_admin run the API on windows or Linux, the API needs several paramters like ```"pid"```, ```preload```, ```da```, etc.
for example: ```curl -X POST https://internal.sh.kaiostech.com/sign -d 'preloader=preloader&signda=signda&efuse=efuse&platform=mtk'```
* step3: Programe Fetch the  unsigned package from sftp server to signature server.

* step4: Programe unzip the package and call ```Signature``` script. 
* step5: Programe insert the signature_history into database.
* step6: Programe send back the signed package to sftp server and save in a directory SWbuild_Candidate which odm doesn't have read/wtire and access permission.
* step7: Programe send back the response to Client.
* step8-9: Kaios_admin test the version and manually move it to directory SWbuild_Release which odm has read/write/access permission.
* step10: odm download the signed package ftom sftp_server:SWbuild_Release directory. 

```mermaid
sequenceDiagram
    autonumber
    
    participant ODM
	participant Kaios_admin
    participant Haproxy
	participant Sftp_Server
    participant Signature_Server/DB
	

    ODM->>Sftp_Server: upload the package(zip)(saved in SWbuild_Input)
	
	
    Kaios_admin->>Haproxy: run api of sign
    Haproxy->>Signature_Server/DB:  Redirect the request to Signature_Server
    Signature_Server/DB->> Signature_Server/DB:  Query pid to get project_name and odm_name.
	Sftp_Server->>Signature_Server/DB:  Fetch the unsigned package from sftp_server to signature_server
	
	Signature_Server/DB->>Signature_Server/DB:  unzip the package and sign the package  
	
	Signature_Server/DB->> Signature_Server/DB:  Insert the sign_history to mysql
	Signature_Server/DB->>Sftp_Server:  send back the signed package to sftp（saved in SWbuild_Candidate)
    Signature_Server/DB -->>Kaios_admin:  Send Back the api response success or failed via haproxy
    Sftp_Server->>Sftp_Server: test by kaios and move it to directory SWbuild_Release if pass.
    
    Sftp_Server->>ODM: odm download signed package from sftp_server:SWbuild_Release
    
```


## 3. How to USE (For kaios_admin)

### 3.1 How to login to sftp server

* Host setting

![Host setting](/version_sign/static/login.png)

* Input password

![Input password](/version_sign/static/input_password.png)

* Login success

![Login success](/version_sign/static/login_success.png )


### 3.2 How to use the api to generate private keys

*  Step1: Kaios_admin Provide the project_id of this project to operation_team.
*  Step2: operation_team search the pid from [http://display.kaiostech.com/pid2project.html](http://display.kaiostech.com/pid2project.html) to get odm_name and project_name.
*  step3: operation team created the sftp accound and upload/download directories for odm with a script and pass odm_name and project_name as the parameters.
*  Step4: Kaios_admin Run Api with the pid as the parameter(only in office or with vpn):
    * on Linux: ```curl -X POST https://internal.sh.kaiostech.com/key -d 'pid=100&platform=mtk'``` (for mtk platform)
    * on Linux: ```curl -X POST https://internal.sh.kaiostech.com/key -d 'pid=35&platform=unisoc'``` (for unisoc platform)
    * on Windows: Use postman

API example:

```shell
yuxiao@kaiosyu ~ > curl -X POST https://internal.sh.kaiostech.com/key -d 'pid=100&platform=mtk'

=====Start Gen_key for Waterworld-Erbium-E241S=====
STEP 1: Query DB.....OK
STEP 2: Generate Key.....OK
STEP 3: Insert keys into DataBase.....OK
STEP 4: Insert location to DataBase.....OK
STEP 5: Zip the Public_key directory.....OK
STEP 6: Uplode Zip to SFtp Server.....OK
=====Gen_key completed for Waterworld-Erbium-E241S=====
```

			 

### 3.3 How to use the api to sign package

*  Step1: Kaios_admin make sure this project has alreday generated the keys.
*  
*  Step2: Odm connect to sftp using the account created in chapter 3.1, and upload the unsigned package.
*  Step3: Kaios_admin Run Api  with the pid,preloader,da,efuse ad the parameter (only in office or with vpn):
    *  on Linux: ```curl -X POST https://internal.sh.kaiostech.com/sign -d 'preloader=preloader&signda=signda&efuse=efuse&platform=mtk'``` （for mtk platform）
    *  on Linux: ```curl -X POST https://internal.sh.kaiostech.com/sign -d 'pid=35&file_name=aaa.zip&product_name=sp9820e_1h20&build_type=userdebug&platform=unisoc'``` （for unisoc platform
    *  on Windows: Use postman


> change the pid, preloader, signda, efuse according to your projet. 

API example:

```shell
yuxiao@kaiosyu ~ > curl -X POST https://internal.sh.kaiostech.com/sign -d 'pid=35&file_name=aaa.zip&product_name=sp9820e_1h20&build_type=userdebug&platform=unisoc'

=====Start Signature for Sagetel-Koala=====
STEP 1: Parse Form.....OK
STEP 2: Define and Create Path.....OK
STEP 3: Fetch Zip File from FTP server.....OK
STEP 4: Unzip package.....OK
STEP 5: Signature.....OK
STEP 6: Insert DB: sign_history.....OK
STEP 7: Zip the Signed Files.....OK
STEP 8: Uplode Zip to Ftp Server.....OK
=====Signature completed for Sagetel-Koala=====
```


## 4. How to USE (For Operation team)

### 4.1 How to generate the accounts and directories for odm and cpm


There is a script on sftp server: /data/bin/create_user.sh

*  Create account for cpm
    *  ```./create_user.sh <cpm name> cpm```

```bash
[root@Hk-internal-ftp bin]# ./create_user.sh zhengyu cpm
Changing password for user zhengyu.
passwd: all authentication tokens updated successfully.
Created zhengyu and set password successfully
```
*  Create account for odm and directories for project
    * Get the pid from Kaios_admin;
    * Search the odm_name and project_name from [http://display.kaiostech.com/pid2project.html](http://display.kaiostech.com/pid2project.html)
    *  Run ```./create_user.sh <project name> odm <odm name>```
    
```bash
[root@Hk-internal-ftp bin]# ./create_user.sh drone odm FISE
Changing password for user drone.
passwd: all authentication tokens updated successfully.
(1/3) Created drone for FISE-drone and set password successfully
(2/3) Created diretories successfully
(3/3) Set diretories permission successfully
```
The account can be found in ```/data/bin/.history.txt```.

**important: The password is generated by ```project_name + <key> + aes-128-cbc + base64```， the **key** is only known by few people, and it is not saved on any server.**

click [Here](/version_sign/bin/create_user.sh) for the details of the script.

* How to find all accounts

```bash
[root@Hk-internal-ftp bin]# cat /data/bin/.history.txt
```

## 5. Sercurity Concern

### 5.1 Odm and Cpm permission restriction

* Each ODM has seperated accounts, upload files to sftp server with this account.
* ODM can only access and be locked at its own directories on sftp server, upload or download, no access to other odm's directory
* ODM can see 3 directories after connecting to sftp, ```SWbuild_Input```, ```SWbuild_Candidate``` and ```SWbuild_Release```.

```bash
|-- Waterworld #odm_name, this is also the user_name for odm, it will be locked here after login 
|   `-- Erbium-E241S #this is the project_name, odm is able to view all projects belong to it.
|       |-- SWbuild_Input #odm upload file to this directory with permission create and delete 
|       |-- SWbuild_Candidate  #the signed package will be saved here before release to odm, odm is unable to access
|       `-- SWbuild_Release #odm download signed package from here without delete premission

```
* each CPM has seperate account, they have  permissions to access, download and delete the files in  ```SWbuild_Input```, ```SWbuild_Candidate``` and ```SWbuild_Release``` of ```ALL PROJECTS```

* odm account is only able to connect to sftp server via 990 port,if odm account tries to connect to sftp sercer via 22 port, the access will be denied.


### 5.2 Data security

* SFTP and Mysql accounts/information are saved in a file which is used to start up this application and will be deleted if startup successfully, so it is impossible to find these sensive data from source code. 
example of this file:
```config
{
 "Db": {
    "host": "10.10.10.10",
    "username": "test",
    "password":"test",
    "port": "1000"
    },
 "TransFile": {
    "host": "10.10.10.11",
    "username": "test",
    "password": "test",
    "port":"2000"
    },
 "Salt": "YxQ9NtLlKatAGZq6MowUwg+8aE="
}
```
* The origin private keys files are saved in signature server and  also saved in database with base64 structure, for example

```config

*************************** 1. row ***************************
         pid: 100
project_name: Erbium-E241S
    odm_name: Waterworld
        prvk: LS0tLS1CRUdJTiBSU0EgUFJJVkFURSBLRVktLS0tLQpNSUlFbndJQkFBS0NBUUVBc2FvT0x4VVBBS2R2NTdEQ0NmUkVvZytTaDFYd1laOHpSVmMyMkl6WUowWlpLMTVtCmpmQ1VXdzczZnRwenhQRS9JbWU1WHBRUTNxakQwSUhwQ2t6b2F5MWRLWEZMdC9jaGRzVkYwRTRQZ1MrYVlOMTYKdkpLeS96N1hzajN0TWNUbmlHT0toSWgwblVwQzNKQ3dSOS9nSTFiRHQ1OFNxQTlQTkZVaHNKdjV2aVo5T1hTdgo5cklGWGlBTE5ZQXF5cFVkRUJqYXZyVHhGekpOd0gvNHVVNCtrN2JkQ0hXMTZiYi9pdmZISUZnbENWUnNDNDN6Clc2RDNlL29lR1FkRWQ2RlZRYnBRM3dLdHpCbm5BMlhWVkRBOWpFd0E1OFQ2K2EvbklMQmlPNXJkekVqbGtiN1QKV2R6RE1sbGNpQzBkbHNzSXlPMlJFd3lXa1E3OGRNWm83ZFlsSndJREFRQUJBb0lCQUYybDV0NFllcFQ4clRieQpiQVYxTld3N1N5QjlRejBoL3BPUldqNmhWeHEwc1RIMEM1akw5RmRmTjBRdGdCS1NtNVhXR05icXMwMjZwYVRWCnBYSWhnZTFrdHhPdVBaeFY3dFM5UFlTRWNSWEdjdGlXUmlqNkp0SDJYUm4rSEhZOGRWTG1MVkNZNE9jOENxeGEKdENEZXVEWEllVmZqeUtDL21SOWJ0R3QwZkJzbksxMFgzNTdGaTNmdHdnOCt0QjBmYjVwZ2xvdklDTUUxQXdqRApNZzZJRU1tV2xlUEFza2FDY1FvdkdmcktEWEh0bWIvTG1MUmp5cy9QSjR3a2pCdVRzeGJOc0l2cVdXK0FvNjlTCndsbmRSazRRSUFzYmt6dHRuMmpXb1ptcnFHaVRPSFlGS1dCMEVMZGF0WkxNbVJMc1NrRCtaM1ZRWkZNa1hWVXIKUmNsR1Zma0NnWUVBNHU3VUg2SnlJZS9zZFFuRVBNcnZZT2VWeW8veWw2MS96Mk5nTjRXaWJibkVvTzdEajRxTgpza3NHRWhteGlnY2NueWZvVmZIUGpnOWNzVElqN1VKN0UxUzZrb2hwSEc3Mm1xNWlDVmp0aVU2cWJDR1RmM3kvCjZlZkR2Tk5pVGRURGdqMzJJQXc0ZXdEOWVlK1o5WmF1T0cvZDBZcXVkT2tmWU95ZHUyYXVWbDBDZ1lFQXlHdXkKOVlZWG1qdHpybUdlVmg2Q01oZWhEOTVoRnBqTzdTZDkzUkZiNjJZVjlUVTFDeVRBdmI3dWUzZnQ2b3dLV0pHMApnYXpzeVFDR0dmMVpWS3daU3BtU1k4YW1OeFRQUklsUTAwTHlRTW5EVEhlTitNdFQveWtZVWpMSjF2T1d1SjhzCjBLTXIvN2loR2RTOWk4UUw5OXYzSG92ZndOeWtneDRJeG9NMGFWTUNmeXhTZVJ1MG5wWUNSaXlWdTc0ajVKMEkKbmpqeDVHKzdjenNPTGJ5cVhROFJPVlkxUy95OUV1Ky90Mi9SbE50Z2lEYU5sTk0wWjFWWHFzTHhDQk5PNkxyZAowWkxORWJwNzhhNUVZT0Z5ZlBKVWF2U3ptaHRNUWk5dEZNM01lMmE0SjNkSW9zbWZtV2hzeVJVSHR3cEFZOGFpCkVyRGFaVGh3VDdDZWhqQVQzZmtDZ1lFQWlpNS9IM3JKVVNSR1dPZWpKRnM2aHREMTBod1BzbVcrM1pISjNKNTQKVXE5NjJpcEtIUm5FN2MzelhSdE41TldTMklmMC9TYzl4a1BmTVpJVWdpVjU5bzQxZVNkZ09EL1h1N2cxQ3NOdwpoU3pXd3lUMnRKOXpsVXcvSVlVMDFrZnlGZTVoRnFRNTFNRDJDZm84aVYyc3BzSjQrZzJVUXNPZGhXMHl2Yk4rCmNsTUNmd1VjajlkTFduYURKbmtzcEdQbnlzd05qQURkL1p1dHFlbWR1aURkOFhiZmY2Y0g5Tnc1WU1ZQmk3Vy8KYXlJMDhhbVZiRHdNWCtkaXl0c0VITk4rZVlVZ1FQeXRPSkFsODRDVUN2aTJ6RVJmVzRBZk1Mb254RUVFNStXLwpyNjJPOW84YVdGUDh2ZHF0cXkzRWRubEhMOVhRZFlrSGNzYUR4WExsOWt0RGNpVT0KLS0tLS1FTkQgUlNBIFBSSVZBVEUgS0VZLS0tLS0K
   create_at: 2020-05-11 07:15:59
1 row in set (0.00 sec)
```

### 5.3 CPM and ODM account security

The password of sftp is generated by project_name + <Salt> + aes-128-cbc + base64， the key is only known by few people, and it is not saved on any server.

### 5.4 Database security

* Database is on signature server which can't be accessed from gk server only
* The inbound newtwork of signature_server is only haproxy.

### 5.5 API Permission

* The gen_key and signature api can only be run within shanghai office or with vpn.


## 6. Configuration details


### 6.1 Sftp Configuration

```config

#enable port 22 and port 990 for sshd service
Port 22  
Port 990 
HostKey /etc/ssh/ssh_host_rsa_key
HostKey /etc/ssh/ssh_host_ecdsa_key
HostKey /etc/ssh/ssh_host_ed25519_key
SyslogFacility AUTHPRIV
AuthorizedKeysFile	.ssh/authorized_keys
PasswordAuthentication yes
ChallengeResponseAuthentication no
GSSAPIAuthentication yes
GSSAPICleanupCredentials no
UsePAM yes
X11Forwarding yes
AcceptEnv LANG LC_CTYPE LC_NUMERIC LC_TIME LC_COLLATE LC_MONETARY LC_MESSAGES
AcceptEnv LC_PAPER LC_NAME LC_ADDRESS LC_TELEPHONE LC_MEASUREMENT
AcceptEnv LC_IDENTIFICATION LC_ALL LANGUAGE
AcceptEnv XMODIFIERS
Subsystem sftp internal-sftp

#when odm account connect via 990 port (sftp) trigger below parts
Match Group sign LocalPort 990 
    #each account has its own root_directory
	ChrootDirectory /data/var/packages/%u   
        PasswordAuthentication yes
	AllowTCPForwarding no
	X11Forwarding no
	#990 port is for sftp service
	ForceCommand internal-sftp
	
#when odm account connect via 22 port (ssh) trigger below parts
Match Group sign LocalPort 22   
    #deny access
    DenyGroups sign
    
#when cpm account connect via 990 port (sftp) trigger below parts
Match Group cpm LocalPort 990   
    #cpm account is able to view all projects
	ChrootDirectory /data/var/packages 
        PasswordAuthentication yes
        AllowTCPForwarding no
        X11Forwarding no
        ForceCommand internal-sftp
```

Test:

* connect 22 port is always invalid for odm account

```bash
yuxiao@kaiosyu ~ > sftp -P 22 FISE@10.81.74.99
FISE@10.81.74.99's password: 
Permission denied, please try again.
```


```bash
yuxiao@kaiosyu ~ > ssh FISE@10.81.74.99
FISE@10.81.74.99's password: 
Permission denied, please try again.
```
* connect 990 port is valid

```bash
yuxiao@kaiosyu ~ > sftp -P 990 FISE@10.81.74.99
FISE@10.81.74.99's password: 
Connected to 10.81.74.99.
sftp> exit
```

### 6.2 Network  


<table>
<thead>
<tr>
    <td>Server</td>
    <td>Description</td>
    <td>Inbound</td>
	<td>Outbound</td>
</tr>
</thead>
<tbody>

<tr>
    <td>Haproxy Server</td>
    <td>Haproxy is the only server communicate with client</td>
    <td><code>office -> 443, office -> 990</code></td>
	<td><code>sftp:990, sign:6000</code></td>
</tr>

<tr>
    <td>Sftp Server</td>
    <td>ODM upload unsigned package and download signed package</td>
    <td><code>haproxy -> 990</code></td>
	 <td><code>NUll</code></td>
</tr>

<tr>
    <td>Signature Server</td>
    <td>The real backend servers dealing with gen_ken and sign request</td>
    <td><code>haproxy -> 6000</code></td>
	 <td><code>sftp:990</code></td>
</tr>
</tbody>
</table>

### 6.3 Database infrastructure  
There are 2 mysql involved in this project
* ```mysql-1```: locate in signature_server:10.81.74.100：/data/tools/repository/mysql
    * database1: signature  
        *  ```prvk_location```: save the absolute path of keys  
        *  ```secret```: save keys as base64 platform 
        *  ```sign_history```: save the signature hisotory  
    * database2:```operators```  
        * a ```slave``` database which sync from eproject database  
* ```mysql-2```: locate in eproject_server:10.81.74.17：/data/tools/repository/mysql 
    * ```operators```: a ```master``` database which saves the project information

