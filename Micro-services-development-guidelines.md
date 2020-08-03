# 1. Introduction  
## 1.1 Purpose  

This WIKI provides some guidelines to developers:
* to avoid issues that we experienced already   
* or to prevent issues that we know for sure we are going to experience  
* or to minimally standardize for micro services inter-operability sake   
* or to minimally standardize for maintainability sake   
* or in order for everyone (and particularly new comers) to quickly pickup with new development.   

## 1.2 Acronyms  

| Abbr.|  Meaning                                                            | 
|------|---------------------------------------------------------------------|
| MS   | Micro-service or Micro-services depending on the context            |
| FE   | Front-End API in the context of Device/Consumer/End-User Facing API |
| BE   | Back-End API in the context of Portal/System Facing API             |


# 2. Ownership  

## 2.1 Each MS should have an owner   

**Issue**:    
Experience many regressions in new version release of micro services.  

**Rationale**:    
Having many people without the knowledge of the original requirements and business process are going to make breaking changes that will lead to regressions.  

**Actions**:    
* Ideally, only the owner of the MS should be authorized to perform changes.  


## 2.2 The MS owner should at least be the reviewer of each MR

**Issue**: 
Experience many regressions in new version release of micro services.  

**Rationale**  
Having many people without the knowledge of the original requirements and business process making breaking changes that will lead to regressions.  

**Actions**:  
* If the owner cannot perform the changes, then at least it must be the reviewer of the MRs.

## 2.3 Respect shared/common repositories   

**Issue**:  
Not all repositories have owner. common and kc_common_java don't have owner.   

**Rationale**:  
Common and kc_common_java contain: 
* Object definitions shared across MS   
* Function Utilities   
* Common modules (like Messaging Queue, Minio, Errors, etc ...)    


**Actions**:  
* Be nice to others and only add what is shared at least between two MS.   
* When reviewer the MR of someone, consider the 'be nice' policy.   
   


# 3. Design  

## 3.1 Front-End vs Back-End MS API  

**Issue**:  
Mixing FE / BE API and having one single API implementation to serve both devices and portals. 

**Rationale**:  
We might be tempted to originally use one single API for both FE and BE. But later, we may discover that we would need to have a convoluted/complex implementation to keep both in one single API making the implementation errors prone and full of complex corner cases.   

It is important to distinguish these two different API families.  
The reasons for separating are:  
* Devices usually needs device dependent results/logics. We expect having different behavior depending on the country of the device and/or device model.  
* Portals/Systems usually needs to care about data owners and backend business logic only.  

**Action**:  
Prefer to separate APIs that access the same database but has to take into consideration different access/filtering logic. Identify the ones to be used by Portals/Systems exclusively and the ones used by Devices exclusively. Making such distinction since the beginning will avoid a lot of suffering and refactoring.   

## 3.2 Have a clearly MS based API Endpoint definition so it can be easily HAProxy routable

**Issue**:  
The API Endpoints definition all starting with /v3.0/xxxx where xxxx can take something like 180 different values make it difficult to route with HAProxy. It involves 3 lines per route in HAProxy configuration. So for 180 different routes, we expect to write 540 lines of HAProxy configuration.   

**Rationale**: 
The monolithic version of the cloud only had one process. The routing rules to write in HAProxy was pretty straight forward. But now having split this monolithic process into 14 MS, we must be able to easily write routing rules in HAProxy. Ideally, we would like to write 3 lines per MS. So with 14 MS, we would like to ideally write no more than 3x14 = 42 lines into HAProxy configuration file.     

**Action**:  
Since we cannot change the device facing API easily, we expect at least the below:  
* For all new device facing API, define /xxxx/v1.0/  prefix where xxxx is the name identifying the MS FE API.  
* For all existing device facing API, consider mapping the same implementation (i.e. handler) to new endpoint following the /xxxx/v1.0/ prefix rules and ask device team to change their software to use these new end points. The more we wait doing that, the more devices we are going to have using the old end points and the more difficult it will be to get rid of them.   
* For all Portal/System facing API, since we have control on these system, consider switching them to the /xxxx/v1.0 API ASAP.   

## 3.3 Follow the **Clean Release** process  

**Issue**  
Have a non compilable/working release.   

**Rationale**  
We don't want to introduce a non compilable/working module that will disturb all the other developers.   

**Actions**:   
* Make sure your new version is compilable   
  (you may use the **replace** directives in go.mod for the purpose of testing compilation but do not forget to remove it). 
* It is forbidden to check-in a go.mod with replace directives in it.  
* Make sure your new version is running/works. This can be done by writing Unit Tests. When checking-in new code, the **Test Coverage** should at worst be stable (i.e. keep same level). It should not decrease. You are welcome to increase Test coverage. 
   **NOTE**: This rule will be enforced by Gitlab (you won't be able to merge if the test coverage decreased).  
  
## 3.4 Avoid Go Module Cyclic Dependencies (**Blind Release**)  

**Issue**:  
After someone updated a common repository, we find that some or all MS won't compile anymore. And the only way to work with such cyclic dependencies when things break is by making **Blind Releases**.     

**Rationale**:  
Dependencies management is as old as programming. One of the early evil is the cyclic dependency management. With MS, it will become very easy to create Golang module cyclic dependencies. 

For example:  

A => B => A   
(Golang module A depends on Golang module B itself depending on Golang module A). 
 
or indirectly: 

A => B => C => A  

**NOTE**: The above indirect dependency example can be generalized to any N indirect path levels.  

The problem related to cyclic dependencies is exponentially compounded when you consider module versioning: 
 
A (version 8)  =>  B (version 6) => A (version 4) => B (version 5) => A (version 3) => B (version 2) => A (version 1) => B (version 1) => A (version 1) => .... .   

So every time an MS includes v8 of A for compilation, it actually also indirectly depends on v4,v3,v1 of same Golang module A and v6, v5, v2 and v1 of Golang module B!    

If you make a breaking change in A v9, then the MS is likely not going to compile anymore as you need to point to so many different versions of A and B.   

The worst thing is that you won't even be able to easily correct. Ideally, you would like to have something like:  

A (version 8) => B (version 6) => A (version 8)   

But then, how can you even reach that state? You need to be able to have a compilable B v6 that points to the v8 of Golang module A which itself would need a compilable version of B v6 which itself ... etc ... . This is the computer science equivalent of the Chicken and Egg paradox.  

The only way to achieve this state is to make **Blind Releases** where basically, you make the changes you need in both A and B but without be able to compile both nor be able to test them. All you can do is pray for the best. Once both are reviewed, merged and tagged, then only then you can test them. If you find out that it doesn't compile or if your tests fails, then you have to start over and repeat a new **blind release** cycle.  

Of course, the above is the easiest case (only two inter-dependent modules). Things can get much more complicated if you have several indirect levels of cyclic dependencies. The more inter-dependent Golang modules you have, the more **blind releases** you will have to do.   

So the point here is that **blind releases** are definitely NOT the way to go and is contradictory to our own development process.  

Instead, we should be able to make breaking changes without impacting the general MS compatibility. And when doing that, there must be a sequence of Golang repository changes/updates that will allow us to upgrade each module version one by one by following the **clean release** way (i.e. compiling, testing, reviewing, releasing and tagging).  

**Action**:  
* Carefully consider where to put the definition/implementation of Golang modules.   
* DO NOT MAKE common, kc_kscache, thirdparty and other shared repository depends on one another and on other MS.  
* If a mutual cycle in two MS is found, then the only way to break the cycle is to move things around and eventually create a new repository to isolate a part of the code.  
  
