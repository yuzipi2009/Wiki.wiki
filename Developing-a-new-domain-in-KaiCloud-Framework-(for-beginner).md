This Wiki page will teach anything to know about implementing a new RESTFUL API  /samples/v1.0/cars into our KaiCloud framework. It is intended not only for new comers but also for senior developers that need a reference design. 


# 1. Introduction  

KaiCloud is just a RESTFUL API front end. At the date writing this doc, it is exposing 150 APIs. It encompasses:  
* Account Management     
* Authentication      
* Kai Store Device Facing API   
* Kai Store Backend API   
* Antitheft API for web site   
* Antitheft API for device   


One important point to understand is that KaiCloud is NOT A WEB SITE. If a web site is required, then implement the RESTFUL API first and then develop the web site calling the RESTFUL API.   

Example:   
* Service Center (now deprecated)  
* Submission Portal   
* Antitheft   

## 1.1 Location 

Once an account has been created into our Gitlag system, register your public SSH key (generate it first if you don't have one yet), fork the empowerthings project to your own sand box and clone it locally.

For example, if you are John Smith, then you should have forked the repo into the john.smith group and clone it this way:  

```
git clone  git@git.kaiostech.com:john.smith/empowerthings.git  
```

This document is not introducing the development process. For developement process, please refer to [Cloud Development Process](https://git.kaiostech.com/cloud/empowerthings/wikis/kaios-git-and-bugzilla-dev-process)   


## 1.2 Required Environment 

### 1.2.1 Operating System  

We use CentOS 7.x.   

Although it is not mandatory to use the same OS as development platform, it is strongly encouraged as the target deployment OS will be the one mentioned above. Working in the same environment will insure smooth deployment and no bad surprises.  

### 1.2.1 Tools 

The following core tools are required and should be installed together with the OS:  
* Make (3.82)
* gcc/g++  (4.8.5)
* libtool (2.4.2)



For other tools mentioned below, we like to separate the tools from the OS. Below is the list of additional required tools in order to compile our cloud:   
```
/data/tools/repository/
                      |
                      +--- apache-maven -> apache-maven-3.3.3
                      +--- apache-maven-3.3.3
                      +--- go -> go-1.12.2
                      +--- go-1.12.2
                      +--- java -> jdk1.8.0_181
                      +--- jdk1.8.0_181
```

NOTES: These tools are either downloaded from Internet or generated directly from their source code.   

An archive containing the latest versions of the above mentioned tools can be found in:  

[Development Tools](https://kaios-my.sharepoint.com/:u:/g/personal/raffi_semerciyan_kaiostech_com/Ed_OTzOZ5nBLrMGfO9CSl70B2HVOP63705AzlMTq9ul4Ag?e=WUi1k8)   

Additional tools are required to build the documentation:  
* nodejs 
* raml2html 


Below is a typical PATH setup on CentOS 7.x machine to put into our .bashrc or similar:  
```bash
export PATH=/data/tools/repository/go/bin:/data/tools/repository/apache-maven/bin:/data/tools/repository/java/jre/bin:/data/tools/repository/java/bin:$PATH
```   


## 1.3 Architecture Overview  

Please refer to slide 35 of presentation below for an introduction of the KaiCloud architecture:  

[Kai Architecture](https://kaios-my.sharepoint.com/:p:/g/personal/raffi_semerciyan_kaiostech_com/EVWlKBFzojlNha8iilUWLGcBAp6FZsc3piNizv7FnNV8aw?e=EjU3xI)


You will need to understand the following modules:  

### 1.3.1 FE (or Front End)

Don't be mistaken by its name, this component is not a web page but rather the actual implementation of the RESTFUL API.  

The functions of FE are:  

* Validate the credential of the user   
* Validate the permission of the user to access this API (**API Permission** validation)    
* Validate any input (either provided as query parameters or in the HTTP body)   
* Pass the request for execution to the Logic Layer  
* Once the response from the Logical Layer is received, returning it back to the client that performed the request.    

### 1.3.2 LL (Logical Layer)  

The Logical Layer is the place where the actual request is executed when it comes to business logic. Not all RESTFUL API have a business logic. For most of them, LL will just be a pass-through (i.e. forward the request to Data Layer directly). 

The functions of LL are:  
* If no business logic is attached, then the request is forwarded directly to DL (Data Layer)  
* If a business logic is attached, then LL will contain the implementation of the business logic and eventually make use of DL to fetch whatever information is required.  
* Once the execution is completed or is aborted (due to error), then returning the response/status back to FE.  

 
### 1.3.3 DL (Data Layer)  

The Data Layer is the place for Data Management and more particularly for Data Persistency. It is the **ONLY LAYER** having direct connection with the database.

The functions of DL are:
* Data reading/writing     
* Data access management (applying the **Data Permission** access) which basically consist of filtering out data that the user performing the requests should not see.  
* Data Pagination (in case of huge amount of data, DL is going to device how to split data via the usage of cursors to use for the next call in order to get the next chunk of the list).  


### 1.3.4 NATS (Messaging Queue)  

NATS is a clustered messaging queue. The particularity of NATS are the following:  

* Subscriber (read) / publisher (write) logic to particular subjects
* Very fast and nervous  
* No persistency  

The reason why persistency is not required is due to the fact that we are implementing a RESTFUL API. The RESTFUL client will wait a limited amount of time for a response. So it doesn't care that its request is going to be executed at some points, it just need a yes or a no now whether it has been executed. Hence pseudo real time result is more important than persistency in our context.  

A successful implementation should take into consideration the fact that the NATS cluster may fail. This is the reason why a timeout is implemented at FE level for waiting a response back from LL or DL. If these layers don't response in time, then FE is going to respond back to the client with an TIMEOUT error.  


Another thing to understand is the way response are received with the Publish/Subscribe logic only. In a clustered context, there will be several FEs. Each of the FE will run hundreds if not thousands of parallel goroutines that are going to Publish a request to LL for execution.  

How does LL knows how to respond back to that exact goroutine running on that particular FE node?  

The way it is done is as follow:  

* Step 1: FE generate a random string and subscribe to it on NATS. This is the **response subject** (or channel) that will need to be used by LL to send the response back.  
* Step 2: The request is modified by adding the response subject generated in step 1 above  
* Step 3: FE send its request for execution to LL  
* Step 4: When LL is ready to respond back, it will use the response subject from the original request to Publish the response message.    
* Step 5: FE receives the response and return it back to the RESTFUL client.  

### 1.3.5 Minio Storage Facility  

Minio is a S3 compatible distributed file storage system. The only difference with AWS is that it is entirely managed by us and lies very close to the other nodes of our KaiCloud system.   

We use Minio for the following:  

* Storing Zip file from apps  
* Storing Icons or other static artifacts of apps  
* Offload NATS if the message to send it bigger than 1 MB. If such thing happens, then the MQ module is going to automatically upload the data of the message into Minio and send the Internal URL into the message. On reception of the message, the recipient will get the URL, fetch the data from Minio and do whatever it needs to do with the data.  


**NOTE** : We don't expose Minio directly to Internet. Instead, it is behind FE. In order to fetch a file from Minio (like a Zip or icon), the request has to go through FE which will verify the credentials as explained above before fetching the data from Minio and returning it to the client.   


### 1.3.6 Device Credential (a story about Redis and Hawk)  

As mentioned above, FE is going to verify the credential of every request. This is achieved by using the Mozilla HAWK protocol (https://github.com/hueniverse/hawk) which is basically a HMAC based mechanism (signed HTTP requests).  

```
Device      RESTFUL      FE
Client    < ====== >    Layer
             Hawk         ^
                          |
                          | Nonce check
                          |
                          V
                        Redis
```

One particularity of Hawk is the usage of Nonce. Nonces are random string that are supposed to be used only once. This is to avoid replay attacks (so if we receive another request with the exact same nonce then we will reject it).   

How do we know whether a nonce has been used or not already? This is even more complicated as we are working in a cluster environment. One FE may receive a request and a replayed attack may land on another FE node. So FE in-memory nonce management is not possible. It should be centralized ... .   

Hence this is where Redis comes into the picture in order to build a database of **used nonces**. FE is able to access Redis directly to verify the existence of a nonce and eventually create a record if it doesn't find it (no need to make any request over NATS).  

There is an issue with Nonce database: it will grow forever ... .  

Fortunately for us, Hawk has another feature which is expiration date of the message. A generated message (i.e. a signature), is only valid 2 minutes. After this period of time, if the message is sent and even if the nonce was never used, then the message will be rejected by FE due to expiration time. This means we don't need to store any given nonce more than 2 minutes into Redis. Hence, each nonce record has a TTL of 2 minutes.  

### 1.3.7 Intra-layer Credential (another story with Redis and now JWT)  

In order to make our system robust and secure, every request will come with the actual permissions of the request all along the layers. This is achieved by sending the permission list together with the request.   

Where is the permission of the request stored?   

The answer is in the JWT token that has been generated at login time (either password based or device based).   

At login time, LL is generating:   
* a Hawk Id and Key secret   
* a JWT token (containing permissions and several information about the user/device that logged in)  

However only Hawk ID and Hawk Key secret is returned back to the client. We will never return back the JWT. Instead, we save the JWT into Redis and use the Hawk Id as key. This is the way FE is able to fetch back the associated JWT and forward it to LL in the request so that even DL is able to receive it and check what the user can access and what it can't.   
 
```
Device      RESTFUL      FE         NATS       LL         NATS       DL
Client    < ====== >    Layer    < ====== >   Layer    < ====== >   Layer
             Hawk         ^         JWT                    JWT
                          |
                          | Nonce Check 
                          | Fetch JWT
                          V
                        Redis
``` 

### 1.3.8 JWT Claims  

We defined a JWT object into our Kaicloud system but its name is misleading.   

**NOTE**: To be more accurate, we won't send the actual JWT but just only the claims found into the original JWT.   

JWT will contain the following information:  

```go

type Claims map[string]interface{}
...
...
...
type JWT Claims
...
...
...
// User ID
func (jwt JWT) Uid() string {
	return jwt.to_string("uid")
}

// Application ID (now deprecated and replaced by Service ID)
func (jwt JWT) Aid() string {
	return jwt.to_string("aid")
}

// Device ID
func (jwt JWT) Did() string {
	return jwt.to_string("did")
}

// Device HNI (i.e. MCC + MNC)
func (jwt JWT) Hni() string {
	return jwt.to_string("net_mcc") + jwt.to_string("net_mnc")
}

//net_mcc and net_mnc separated
func (jwt JWT) Net_mcc() string {
	return jwt.to_string("net_mcc")
}

func (jwt JWT) Net_mnc() string {
	return jwt.to_string("net_mnc")
}

// Device OS Version
func (jwt JWT) Osv() string {
	return jwt.to_string("osv")
}

// Device CURef
func (jwt JWT) Cu() string {
	return jwt.to_string("cu")
}

// User Partner ID
// (might be empty if none assigned)
func (jwt JWT) Pid() string {
	return jwt.to_string("pid")
}

// Scope: i.e. string containing all the permissions of the user. 
// For example, a standard user will have the following content:
// u|oauth2:cruds core:cruds sc#metrics:c sc#apps:rs payment#products:r payment#purchases:crud
func (jwt JWT) Scp() string {
	return jwt.to_string("scp")
}
```

## 1.4 Permission introduction  

This section is an attempt of making a summary of [User roles and permissions](https://git.kaiostech.com/cloud/empowerthings/wikis/user-roles-and-permissions).   

### 1.4.1 Domains and Subdomains  

The RESTFUL API is going to be split by domains.  

For example: we will have core (which contains the basic API for account, device, etc ...), oauth2 (for authentication), sc (for Service Center/kaicloud), payment (for all payment API), etc ... .  

Each new application will basically introduce a new domain.   

Domain if found too large can itself optionally be split into subdomains.  

For example 'core' domain is split into:  
* 'account'  
* 'device'  
* 'push'  
* 'lbs'.   

The target of splitting a domain into subdomains is to reach a granularity of ONE TABLE so that all the CRUD operations (Create, Read, Update, Delete) of a RESTFUL API can apply to the domain/subdomain.  

### 1.4.2 API Permission 

We actually define the following RESTFUL operations:  
* 'c' for Create and apply to a set (i.e. /cars)    
* 'r' for Read (one) and apply to a single record (i.e. /cars/{id})  
* 'u' for Update and apply to a single record (i.e. /cars/{id})   
* 'd' for Delete and apply to a single record (i.e. /cars/{id})  
* 's' for Scan and apply to a set (i.e. /cars)  
* 'i' for Info and is reserved for future usage (RESTFUL API documentation access)  


Hence if we suppose we have a /samples domain and a /cars subdomain (which means /samples/cars is pointing to a table) then we can define the following permissions:   

samples#cars:rs

With such a permission, a user will only be able to execute the following:  
* GET /samples/cars/{id}   (samples#cars:r)
* GET /samples/cars        (samples#cars:s)

Any attempt of the following will fail with 401:  
* POST   /samples/cars
* PUT    /samples/cars/{id}
* DELETE /samples/cars/{id}
* INFO   /samples/cars


Providing or preventing access to an API is application dependent and should be decided by developer.  

In the rest of this tutorial page, we will finally protect the access to the whole subdomain cars with the following API permissions:  

```
samples#cars:cruds  
```

### 1.4.3 API Versioning  

Actually, during the lifetime of the API, we may have to change the structure of the underlying records. This can't be done without disruption if we don't use versioning.  

This is the reason why we will need to version the API.   

In the original design, we created all the APIs from /v3.0/{domain}/{subdomain}. 


(Historically, we had a v1.0 and and v2.0 that are not maintained anymore.)  


Having a top version may impede the evolution of domains and sub domains which may have a faster pace. So we will also accept the new format: 

```
/{domain}/{version} 
/{domain}/{version}/{subdomain} 
```

In our example for cars, we are going to use:  

```
/samples/v1.0/cars
```

This is also much desired URI partition for RAML documentation. So we can directly jump to the samples specific section in the API documentation.  

### 1.4.4 Data Permission  

Granting access to the FULL /cars subdomain with the 'samples#cars:cruds' API permission doesn't mean the user is the king of the world (or actually 'cars').   

API Permission only allows or prevents a RESTFUL client to access a RESTFUL API at FE level.  

On top of API permission, the Data permission restrict what the client is able to access and see in term of data in /cars set (or table). This happens in DL.  

We define the following 3 data permission levels:  
* 'u': User permission. This is the weakest permission possible. With such permission, the user should only see (and create if the API allows) his own records. Even if he is able to get a record ID of another user, he shouldn't be able to read that data or modify it. However, this is how DL is supposed to be implemented. There might be some differences in behavior depending on the application. 

**NOTE**: Also if a record has been created without a User ID attached to it (or null), then whether or not to return it to the user is application dependent.  

* 'p': Partner permission. This permission is usually followed by a Partner ID. With such data permission, the user will be able to access all its own data + the data created by users having same partner ID as himself. This kind of permission can be regarded as a 'group' permission. We may be required at some point to create groups of users that will be able to share data only among them.  

* 'r': Root permission. This permission grant all visibility. It should only be given to the admin account.  


### 1.4.5 Permission Notation

The Scope of the JWT is going to have the form:  

{data permission} | { api permission}  

For example this is what a standard user may have (note the samples#cars domain/subdomain as well added for the sake of tutorial), 
```
u|oauth2:cruds core:cruds sc#metrics:c sc#apps:rs payment#products:r payment#purchases:crud samples#cars:cruds
```

Permissions are assigned via roles.  

Roles are attached to API and Data permissions. There are tables in database for that. Everything about permission is managed at database level.  

Just attach a user to one or several roles and it will have the UNION of all the API permissions + the strongest level of Data permission of the roles.   


# 2. API Record structure   

## 2.1 Golang Structure Specification 

So you want to create an API about cars ... ? Then you should first define its structure.  

As we are going to create a new domain 'sample', we are going to create a new file:  

[common/go/src/empowerthings.com/cumulis/model/samples/car.go](https://git.kaiostech.com/cloud/empowerthings/blob/master/common/go/src/empowerthings.com/cumulis/model/samples/car.go)

**NOTE**: since the domain name 'sample' was not previously existing, we had to create the directory first.   

We define **json** but also **doc** annotation tags for documentation. The latter will be used for document generation.  

For field names in json annotation tag specification, we are going to use snake case notation (all lower case).  


Also note the SelfCheck method on the T_Car class to verify the wellformedness of a car object. You can also have a 2 modes processing with strict or not depending on whether you would like to enforce the presence of some fields or not depending on the situation.  


## 2.2 API Documentation functions  

**NOTE**: Documentation only happens in Golang part. 

Create 

[common/go/src/empowerthings.com/cumulis/model/samples/car_doc.go](https://git.kaiostech.com/cloud/empowerthings/blob/master/common/go/src/empowerthings.com/cumulis/model/samples/car_doc.go)


for documentation generation. Each Input/Output request/response should be considered for different HTTP verbs. Below functions are going to be defined to be used at a later step. 

These examples specified in these functions will be used as examples in the documentation.  

## 2.3 Java Structure Specification 

We need to define the same on java side as well. But there will be some small differences due to database specific requirements.  

In particular, we will need the User ID and Partner ID attached to each record to be able to filter out data based on Data Permission. This is a general/generic implementation rule. Requirement may change from application to application.  

In our case, we are supposing each user will create his own records for himself only and never share it with someone else unless he belongs to the same partner.  

Create:  

[cumulis_dl3/src/main/java/com/empowerthings/model/samples/T_Car.java](https://git.kaiostech.com/cloud/empowerthings/blob/master/cumulis_dl3/src/main/java/com/empowerthings/model/samples/T_Car.java)


# 3. Defining the RESTFUL API routes   

Routes are playing important roles for multiple reasons:  

* API declaration for the Golang web server going to run the RESTFUL API  
* API Permission specifications  
* Documentation  
* Test Automation  

# 3.1 Route declaration  

Routes declaration is done in   
```
cumulis_fe3/src/empowerthings.com/cumulis/cumulis_fe3/router
```

We will create one file per domain. So we will create the file 'reg_samples.go' for 'sample' domain:

[cumulis_fe3/src/empowerthings.com/cumulis/cumulis_fe3/router/reg_samples.go](https://git.kaiostech.com/cloud/empowerthings/blob/master/cumulis_fe3/src/empowerthings.com/cumulis/cumulis_fe3/router/reg_samples.go)


Finally, make sure to call the routes initialization function to properly register your new routes on initialization:  

[cumulis_fe3/src/empowerthings.com/cumulis/cumulis_fe3/router/routes.go](https://git.kaiostech.com/cloud/empowerthings/blob/master/cumulis_fe3/src/empowerthings.com/cumulis/cumulis_fe3/router/routes.go)

```go
func Init() {

	DEFAULT_EP = config.GetFEConfig().FrontLayer.DefaultEP
	LBS_EP = config.GetFEConfig().FrontLayer.LBSEP
	FXPUSH_EP = config.GetFEConfig().FrontLayer.PushEP
        ...
        ... Omitted for clarity
        ...
    // CAR SAMPLE
    // Do not forget to call your route initialization function in order to
    // register your own routes.
	init_samples()
}
```

# 4. Create new Domain/Subdomain  

If you are adding a new Domain or even a subdomain, you have to update the file and declare them in:  

[common/go/src/empowerthings.com/cumulis/perms/modules.go](https://git.kaiostech.com/cloud/empowerthings/blob/master/common/go/src/empowerthings.com/cumulis/perms/modules.go)


We are going to add the following. Adjust to your own case.  

``` go
	// This represents the full structure model of permission with Modules and Submodules
	SUB_MODULES_STRUCTURE map[string]map[string]int = map[string]map[string]int{
        "samples": {
            "car": 1,  // samples#car
        },
		"oauth2": {
			"": 1,
		},
    ... 
    ... omitted for clarity
    ...
```

# 5. Create new MQScopes

Before implementing the handlers, we will need to create the right channels to allow FE, LL and DL communication.  

This is done in 2 files. One in Golang and one in Java.  

[common/go/src/empowerthings.com/cumulis/mq/mqscope.go](https://git.kaiostech.com/cloud/empowerthings/blob/master/common/go/src/empowerthings.com/cumulis/mq/mqscope.go)  

```go
   ...
   ...  omitted for clarity 
   ...
   // Used for automatic testing to activate created test accounts without
    // the need to provide a valid email address.
	MQSCOPE_ACCOUNT_ACTIVATE  = MQScope(71)

	// Mapping of curef hni combination to partner/carrier.
	MQSCOPE_CUREF_HNI_MAPPING  = MQScope(72)

	// DO NOT DELETE: this is for sample purpose. For new comer.
    // Make sure to define exact same value in 
    // cumulis_dl3/src/main/java/com/empowerthings/mq/MQRequestScope.java
	MQSCOPE_SAMPLES_CAR  = MQScope(73)


	///////////////////////////////////////////////////////////////////
	// CAUTION: MAKE SURE TO KEEP THIS ITEM AT THE VERY END OF
	// THE LIST. THIS IS USED IN THE AUTOMATA FOR PROPERLY SIZING
	// THE AUTOMATA STRUCTURE.

	MQSCOPE_LAST = MQScope(74)
)
```
[cumulis_dl3/src/main/java/com/empowerthings/mq/MQRequestScope.java](https://git.kaiostech.com/cloud/empowerthings/blob/master/cumulis_dl3/src/main/java/com/empowerthings/mq/MQRequestScope.java)   

```java
   ...
   ...  omitted for clarity 
   ...
         // Used for automatic testing to activate created test accounts without
        // the need to provide a valid email address.
        MQRS_ACCOUNT_ACTIVATE(71),

        // Mapping of curef hni combination to partner/carrier.
        MQRS_CUREF_HNI_MAPPING(72),


        // DO NOT DELETE: this is for sample purpose. For new comer.
        // Make sure to define exact same value in 
        // common/go/src/empowerthings.com/cumulis/mq/mqscope.go
        MQRS_SAMPLES_CAR(73),

        ///////////////////////////////////////////////////////////////////
        // CAUTION: MAKE SURE TO KEEP THIS ITEM AT THE VERY END OF
        // THE LIST WITH THE UPDATED VALUE. THIS IS USED IN THE
        // AUTOMATA FOR PROPERLY SIZING THE AUTOMATA STRUCTURE.
        MQRS_LAST(74);
   ...
   ... 
   ...

```

You have to make sure the newly created SCOPE will have the same Integer value in both files.   

**Another important rules to observe is that you MUST ALWAYS APPEND NEW VALUES AT THE END. Never insert and shift values to avoid strange behavior in case of heterogeneous version deployment**.  

So insert the new scope just before the LAST record. Assign the current value of LAST to the newly created scope and increment the LAST value by one.    
 
# 6. Implementing the HTTP Handlers

Golang HTTP Handler should follow a specific signature. This is the handler that will perform all the required verifications before sending to LL.   

Handlers are found in:   
```
cumulis_fe3/src/empowerthings.com/cumulis/cumulis_fe3/handlers
```

We actually create a directory there with the domain name and then create the handlers into one or several files. 

We are going to create:  
[cumulis_fe3/src/empowerthings.com/cumulis/cumulis_fe3/handlers/samples/car_handler.go](https://git.kaiostech.com/cloud/empowerthings/blob/master/cumulis_fe3/src/empowerthings.com/cumulis/cumulis_fe3/handlers/samples/car_handlers.go)


There are many details that need to be understood and are difficult to list here. So please pay careful attention to comments found into the reference code of the handlers.   


# 7. Implementing the LL Actions for samples#car subdomain   

## 7.1 Registering Actions into Automata   

Anticipate the creation of samples action and import it	("empowerthings.com/cumulis/cumulis_ll3/actions/samples/car") into 
[cumulis_ll3/src/empowerthings.com/cumulis/cumulis_ll3/actions/automata.go](https://git.kaiostech.com/cloud/empowerthings/blob/master/cumulis_ll3/src/empowerthings.com/cumulis/cumulis_ll3/actions/automata.go).   

Also register the automata for samples/car at the end of the file:  

```go
    // CAR SAMPLE
    // Register the automata line for the new SAMPLE CAR scope.
    a.action_mapping[int(mq.MQSCOPE_SAMPLES_CAR)] = car.GetAutomataLine()
```

## 7.2 Implementing Automata Actions  

In previous section, we anticipated the creation of the automata action implementation. We have to actually implement it. 

Create [cumulis_ll3/src/empowerthings.com/cumulis/cumulis_ll3/actions/samples/car_actions.go](https://git.kaiostech.com/cloud/empowerthings/blob/master/cumulis_ll3/src/empowerthings.com/cumulis/cumulis_ll3/actions/samples/car/car_actions.go).  

The LL actions is where the Business Logic takes place.   

For RESTFUL API like the one we are currently implementing (cars), there is no business logic at all. It is a pure database mapping. In such a case, LL is just a passthrough layer and forward all to DL. This is what the current implementation of car_actions.go will show.   

If business logic is required, then you can check and follow the examples of [cumulis_ll3/src/empowerthings.com/cumulis/cumulis_ll3/actions/oauth2_action/oauth2_actions.go](https://git.kaiostech.com/cloud/empowerthings/blob/master/cumulis_ll3/src/empowerthings.com/cumulis/cumulis_ll3/actions/oauth2_action/oauth2_actions.go) or [cumulis_ll3/src/empowerthings.com/cumulis/cumulis_ll3/actions/account/account_actions.go](https://git.kaiostech.com/cloud/empowerthings/blob/master/cumulis_ll3/src/empowerthings.com/cumulis/cumulis_ll3/actions/account/account_actions.go).   

Ideally, it would be better to have a business logic that is making at most 2 round trip with DL with the following steps:   

```
1. Fetch all the required data from DL with a SampleCarRequest message containing all the information to fetch all the data. DL will response with a SampleCarResponse message containing all the required data to make business processing and decision. 
2. Make business processing and decision
3. If the DB needs to be updated, then send another request to DL to finally update the Database.
4. Return result to FEs.
```

Some other business logic may even require some interactions with remote system like Push system, payment processors, etc ... . 


# 8. Implementing the DL Actions for samples#car subdomain   

## 8.1 Registering Actions into Automata

DL is using the same Automata principle as LL with actions. The only difference is that it is written in Java with a slightly different implementation.  

We are going to register the actions attached to the new domain/subdomain in [cumulis_dl3/src/main/java/com/empowerthings/cumulis_dl3/Automata.java](https://git.kaiostech.com/cloud/empowerthings/blob/master/cumulis_dl3/src/main/java/com/empowerthings/cumulis_dl3/Automata.java)   

```java
       ...
       ...
       // CAR SAMPLE
       // Registering the actions for the Samples/Car subdomain.
       _action_mapping[MQRequestScope.MQRS_SAMPLES_CAR.getValue()] = Cars.getInstance().getAutomataLine();
       ...
       ...
```

## 8.2 Implementing Actions 


In previous section, we anticipated the creation of the actions, so now we have to actually implement them. This is done in [cumulis_dl3/src/main/java/com/empowerthings/cumulis_dl3/actions/samples_actions/CarActions.java](https://git.kaiostech.com/cloud/empowerthings/blob/master/cumulis_dl3/src/main/java/com/empowerthings/cumulis_dl3/actions/samples_actions/CarActions.java).   

Note the usage of the CarDB object which is a proxy to the 'samples_car' table only. This object won't have access to any other table than 'samples_car' and the table name will be hardcoded into the source code to prevent any kind of NoSQL injections. If an injection happens, it should only affect the 'samples_car' table.

Also note that this **CarActions class is also managing the Data Permission**. This is the best place to do it as we may not want to declare the pid and uid as particular keys of the table.  

Finally, an important aspect of this CarActions class is the management of pagination. We are using cursor based pagination. A cursor is just an integer ranging from 0 to a value of a power of 64 (because our IDs are base 64, so 64^1, 64^2, 64^3 or 64^4 - more would be infeasible). If the caller doesn't provide any cursor, then the default value of 0 is taken. The list is generated on the fly into memory (data that cannot be seen by the user depending on his Data Permission are filtered out) and the result is returned to the caller with the eventual new cursor into a **Kai-Navigation-Links** header. The caller will need to specify that cursor value into the next request with the 'cursor={value} query parameter to get the continuation of the data. This process continue until there is no more 'next' cursor value returned into the **Kai-Navigation-Links** header.   

The **Kai-Navigation-Links** header will support the following format:   
```
Kai-Navigation-Links:  next={next value}, prev={prev value}, first={first value}, last={last value}
```

**NOTE**: to avoid any dependency between the device and the current implementation, the device SHOULD NOT BE ABLE TO CALCULATE the next cursor by itself. All cursor value should come from DL. To avoid such capability, in future we will encrypt the cursor value and make it a cryptic string that the application on device won't be able to decode. This will help enforcing such rule. **For forward compatibility sake, the device should handle the cursor as if it is a string without any meaning**.      

## 8.3 Implementing Database connector 

Finally to complete the implementation, the last piece would be the database connector. This is implemented in this file [cumulis_dl3/src/main/java/com/empowerthings/db/CarDB.java](https://git.kaiostech.com/cloud/empowerthings/blob/master/cumulis_dl3/src/main/java/com/empowerthings/db/CarDB.java).  


Note that this class provides very basic methods for accessing the database:   
* create   
* get one  
* get list   
* delete  
* update   

Also note the get list method which is implementing pagination mechanism using a cursor. The cursor value is driven by the calling CarActions class.   

# 9. Installing Local Test Environment (backbone)


Please follow the steps from the following WIKI page [How to install an all in one node](https://git.kaiostech.com/cloud/empowerthings/wikis/how-to-install-an-all-in-one-node).   


# 10. Testing  

## 10.1 Compiling   

To generate an archive for deployment, from the git repo base directory:   

```bash
make deploy
```
 
This will generate empowerthings-X.Y.Z.tar.bz2 in current folder. This archive can be used to deploy this version.   


If you want to perform some local tests or debugging, then you will also need to generate the local utilities:   

```bash
make utils
```

This will populate the bin folder with many binaries.   

The most important ones:   

```
./bin/gen_onepw     // Takes 2 args: login  pwd . It generates the ONEPW password
                    // This tool is required to create new test accounts

./bin/test_hawk     // It is a curl like tool that implements HAWK!
```
Please refer more information about the two tools and service authentication at:
[Service authentication( only for beginner)](https://git.kaiostech.com/cloud/empowerthings/wikis/Service-authentication(-only-for-beginner))

## 10.2 Deploying on your local   

### 10.2.1 Layout 

All the components should be installed in:   
```
/data/tools/repository
```

You can have as many empowerthings-X.Y.Z version as you want there. But you should have only one single empowerthings folder.   

### 10.2.2 Step 1: Make sure the cloud is not running 

As 'cumulis' user, from/data/tools/repository/empowerthings:

```bash
[cumulis@iot-micro-raffi empowerthings]$ ./bin/stop_service.sh fe3
Success: stopped fe3 (..6332
6335
6336
...
...
6346
6347)
[cumulis@iot-micro-raffi empowerthings]$ ./bin/stop_service.sh fe
Success: stopped fe (...6210
6213
6214
6215
...
...
6239
6244
6245)
[cumulis@iot-micro-raffi empowerthings]$ ./bin/stop_service.sh ll3
Failed: ..............................Failed to kill one or several of the processes 6100
6104
6105
...
...
6119
6120
6121. Aborting ...
[cumulis@iot-micro-raffi empowerthings]$ ./bin/stop_service.sh dl3
Success: stopped dl3 (5996
6007
6008
6009
...
...
6302
6356
6586
6587)
[cumulis@iot-micro-raffi empowerthings]$
```

### 10.2.3 Step 2: Extract your archive in the folder above:  

**NOTE**: If you are updating an already existing version, then you won't be able to overwrite the running binaries due to Linux lock mechanism (it will be a silent error). So make sure the cloud is not running before extracting.    

As root from /data/tools/repository:  

```bash
cd /data/tools/repository
tar -jxf   ${PATH_TO_MY_GIT_REPO}/empowerthings-X.Y.Z.tar.bz2
```

This should create (or overwrite) a new folder empowerthings-X.Y.Z.   


You can double check that the right version has been properly installed by using the --version and paying attention to the date/version/commit id:   

```
[cumulis@iot-micro-raffi empowerthings]$ ./bin/cumulis_fe3 --version
        Version: 0.110.0
       Build ID: e8fc798d297f321c0db5e4de41308029cbc3f6ab-20190403172254
     Build Date: Wed Apr  3 17:22:54 PDT 2019
        Builder: raffi
     Build Host: iot-micro-raffi
 Kernel Version: Linux iot-micro-raffi 3.10.0-957.10.1.el7.x86_64 #1 SMP Mon Mar 18 15:06:45 UTC 2019 x86_64 x86_64 x86_64 GNU/Linux
 Kernel Release: CentOS Linux release 7.6.1810 (Core) 

[cumulis@iot-micro-raffi empowerthings]$ ./bin/cumulis_ll3 --version
        Version: 0.110.0
       Build ID: e8fc798d297f321c0db5e4de41308029cbc3f6ab-20190403172254
     Build Date: Wed Apr  3 17:22:54 PDT 2019
        Builder: raffi
     Build Host: iot-micro-raffi
 Kernel Version: Linux iot-micro-raffi 3.10.0-957.10.1.el7.x86_64 #1 SMP Mon Mar 18 15:06:45 UTC 2019 x86_64 x86_64 x86_64 GNU/Linux
 Kernel Release: CentOS Linux release 7.6.1810 (Core) 

[cumulis@iot-micro-raffi empowerthings]$ ./bin/run3.sh com.empowerthings.cumulis_dl3.CumulisDL --version
ERROR StatusLogger No log4j2 configuration file found. Using default configuration: logging only errors to the console.
        Version: 0.110.0
       Build ID: e8fc798d297f321c0db5e4de41308029cbc3f6ab-20190403172255
     Build Date: Wed Apr  3 17:22:55 PDT 2019
        Builder: raffi
     Build Host: iot-micro-raffi
 Kernel Version: Linux iot-micro-raffi 3.10.0-957.10.1.el7.x86_64 #1 SMP Mon Mar 18 15:06:45 UTC 2019 x86_64 x86_64 x86_64 GNU/Linux
 Kernel Release: CentOS Linux release 7.6.1810 (Core) 

[cumulis@iot-micro-raffi empowerthings]$
```

### 10.2.4 Step 2: Update pointed version

Then enter /data/tools/repository/empowerthings folder. Inside this folder, you should find:  

```bash
root@iot-micro-raffi /data/tools/repository/empowerthings # ll
total 36
drwxr-xr-x. 10 cumulis cumulis 4096 Apr 10 12:44 .
drwxr-xr-x. 65 root    root    4096 Apr 10 12:47 ..
lrwxrwxrwx.  1 cumulis cumulis   28 Mar 24 10:06 bin -> ../empowerthings-0.110.0/bin
drwxr-xr-x.  4 root    root    4096 Feb 23 21:14 conf
drwxr-xr-x.  2 root    root      22 Jan 22 15:42 keys
root@iot-micro-raffi /data/tools/repository/empowerthings # 
```

The bin symbolic link actually allows you to select which version to install. Change it to whatever you need to be pointing to.   

```bash
root@iot-micro-raffi ~ # cd /data/tools/repository/empowerthings
root@iot-micro-raffi /data/tools/repository/empowerthings # rm -f bin
root@iot-micro-raffi /data/tools/repository/empowerthings # ln -s ../empowerthings-X.Y.Z/bin bin
```

### 10.2.5 Step 3: Update configuration  


The conf folder of empowerthings should contain the latest version of the configuration files:   


```bash
root@iot-micro-raffi /data/tools/repository/empowerthings # ll conf
total 152
drwxr-xr-x.  4 root    root     4096 Feb 23 21:14 .
drwxr-xr-x. 10 cumulis cumulis  4096 Apr 10 12:44 ..
drwxr-xr-x.  2 raffi   raffi      88 Aug 23  2018 certificates       // Ignore
-rw-r--r--.  1 root    root    13102 Feb 19 18:01 cumulis.conf       // v2 conf file
-rw-r--r--.  1 raffi   raffi   10572 Sep 13  2018 cumulis.conf.dev   // v2 Dev Env conf file
-rw-r--r--.  1 raffi   raffi   10051 Sep 13  2018 cumulis.conf.local // v2 Local env conf file (should normally be same as cumulis.conf) 
-rw-r--r--.  1 raffi   raffi   12744 Sep 13  2018 cumulis.conf.prod  // v2 Prod env conf file
-rw-r--r--.  1 raffi   raffi   12386 Sep 13  2018 cumulis.conf.stage // v2 Stage env conf file
-rw-r--r--.  1 raffi   raffi   11802 Sep 13  2018 cumulis.conf.test  // v2 Test env conf file
-rw-r--r--.  1 root    root    16163 Feb 23 21:14 cumulis3.conf      // v3 Conf File
-rw-r--r--.  1 raffi   raffi   16823 Sep 19  2018 cumulis3.conf.dev  // v3 Dev Env Conf File
-rw-r--r--.  1 raffi   raffi    1168 Aug 23  2018 cumulis_fe3_log.xml // FE v3 Logger conf file
-rw-r--r--.  1 raffi   raffi    1167 Aug 23  2018 cumulis_fe_log.xml  // FE (v2) Logger conf file
-rw-r--r--.  1 raffi   raffi    1168 Aug 23  2018 cumulis_ll3_log.xml // LL v3 Logger conf file
-rw-r--r--.  1 raffi   raffi    1675 Aug 23  2018 jwt_key.priv        // Private key for JWT signature
-rw-r--r--.  1 raffi   raffi     451 Aug 23  2018 jwt_key.pub         // Public key for JWT verification
-rw-r--r--.  1 raffi   raffi    1164 Aug 23  2018 log4go.xml          // DL v3 Logger conf file
drwxr-xr-x.  2 raffi   raffi      64 Aug 23  2018 root_ca             // Ignore
root@iot-micro-raffi /data/tools/repository/empowerthings #
```

You should just pay attention to cumulis.conf and cumulis3.conf.  

cumulis.conf is for FE version 2. It is a deprecated version. We just keep it for backward compatibility with old devices.   

cumulis3.conf is for FE3, LL3, DL3 (basically all version 3). This is where you should put your focus.  

If one of the file doesn't exist, then take the cumulis.conf.local as model to create it but you will need to adjust the content accordingly.   


If you are installing a new release with changes made by others, refer to the RELEASE.txt  file for eventual changes in the configuration file.  

Apply the required changes to configuration files.   

### 10.2.6 Step 4: Update Database  

If you are installing a new release with changes made by others, refer to the RELEASE.txt  file for eventual changes in the database structure.   

Eventually, apply the required changes.   


### 10.2.7 Step 5: Start Cloud services

As 'cumulis' user from /data/tools/repository/empowerthings folder (following order preferred):   

```bash
[cumulis@iot-micro-raffi empowerthings]$ ./bin/start_service.sh dl3 keys/keys.json 
Success: Service dl3 started with PID 633
[cumulis@iot-micro-raffi empowerthings]$ ./bin/start_service.sh ll3 keys/keys.json 
Success: Service ll3 started with PID 1658
[cumulis@iot-micro-raffi empowerthings]$ ./bin/start_service.sh fe3 keys/keys.json 
Success: Service fe3 started with PID 2790
[cumulis@iot-micro-raffi empowerthings]$
```

## 10.3 Generating Doc  

It is possible to generate a RAML and HTML files out of the routes you declared and the samples data you provided at that moment.  

Before executing below command, make sure to have nodejs installed, in your path and that you also installed the raml2html tool with nodejs installer (raml2html is a nodejs application).   

```bash
raffi@iot-micro-raffi ~/work/dev/empowerthings > make doc
sh -c 'rm -f utils/bin/gen_doc;cd ./utils; make bin/gen_doc'
make[1]: Entering directory `/home/raffi/work/dev/empowerthings/utils'
========== Compiling bin/gen_doc ==========
sh -c 'export GOPATH=/home/raffi/work/dev/empowerthings/utils; go install -v -p 1 empowerthings.com/utils/gen_doc && cp bin/gen_doc ../bin'
make[1]: Leaving directory `/home/raffi/work/dev/empowerthings/utils'
# sh -c 'rm -f ./bin/gen_doc;cd ./utils/src/empowerthings.com/utils/gen_doc; make bin/gen_doc'
sh -c './bin/gen_doc'
RAML file './kaicloud.raml' Generated 158 routes, 130 end points and 156 operations in 50.038779ms.
sh -c 'raml2html kaicloud.raml > kaicloud.html'
raffi@iot-micro-raffi ~/work/dev/empowerthings >
```

It will generate both kaicloud.raml and kaicloud.html (actually generated from the previous RAML file).  

You can visualize the HTML with a web browser.  


## 10.4 Generating Automated Tests 

To learn how to write Automated Tests, please refer to [How to write Test Cases](https://git.kaiostech.com/cloud/empowerthings/wikis/how-to-write-test-cases).   


The tester executable can be generated as below:   


```bash
raffi@iot-micro-raffi ~/work/dev/empowerthings > make aat
sh -c 'cd utils; make aat'
make[1]: Entering directory `/home/raffi/work/dev/empowerthings/utils'
./bin/gen_aat -out kaicloud_aat.go
AAT file 'kaicloud_aat.go' Generated 102 API Automated Tests for API version 0.110.0 in 201.454763ms.
sh -c 'export GOPATH=/home/raffi/work/dev/empowerthings/utils; go build kaicloud_aat.go  && cp kaicloud_aat bin && mv kaicloud_aat ../bin'
make[1]: Leaving directory `/home/raffi/work/dev/empowerthings/utils'
raffi@iot-micro-raffi ~/work/dev/empowerthings > 
```

This will generate bin/kaicloud_aat binary.   

If you followed the steps in section 9. above, then you should be able to run the binary without any parameter.  

```bash

raffi@iot-micro-raffi ~/work/dev/empowerthings > ./bin/kaicloud_aat       
    1 fake_dev3_developer_creation                            201   [Ok            ] srSUKd7hqg-WgNtFOUis    249.049652ms
    2 fake_dev3_developer_activation                          302   [Ok            ] PEYuhakzeft7gfq1XqQp    22.505237ms
    3 fake_dev3_login                                         201   [Ok            ] C-xcTLFLPY0XGVicS12i    254.336607ms
    4 fake_dev3_developer_get_one                             200   [Ok            ] F987UJgXiAIGDqjN1zHG    17.384317ms
    5 fake_dev3_developer_get_list                            200   [Ok            ] zuSWjRcCew3mtX0V4Xvu    28.861002ms
...
...  Omitted for clarify
...
  100 fake_dev4_developer_get_one                             200   [Ok            ] 9TSSdymz9EuWhc8tQ0n6    25.16902ms
  101 fake_dev4_developer_get_list                            200   [Ok            ] OrCYVMi6gU6C9sGrkOkQ    34.254651ms
  102 fake_dev4_developer_delete                              204   [Ok            ] 6yBOhhMdOM4UWZ7fHi8p    37.579831ms
=========================================
Total:102, Time:9.64735663s, Ok:102, Fail:0, ExecFail:0, Skip:0, NotGen:0, Unknown:0
raffi@iot-micro-raffi ~/work/dev/empowerthings > 
```


## 10.5 Debugging in local environment  



