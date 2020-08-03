This page is documenting the AAT (API Automatic Test) feature.

# 1. Generating bin/kaicloud_aat  

The kaicloud_aat tool can be generated with the currently existing test cases as follow:  

```bash
raffi@iot-micro-raffi ~/work/dev/empowerthings > make aat
sh -c 'cd utils; make aat'
make[1]: Entering directory `/home/raffi/work/dev/empowerthings/utils'
sh -c 'mkdir -p src/empowerthings.com/version; ../bin/gen_version_go.sh ../.version >src/empowerthings.com/version/version.go'
========== Compiling bin/gen_aat ==========
sh -c 'export GOPATH=/home/raffi/work/dev/empowerthings/utils; go install -v -p 1 empowerthings.com/utils/gen_aat && cp bin/gen_aat ../bin'
empowerthings.com/version
empowerthings.com/utils/gen_aat
./bin/gen_aat -out kaicloud_aat.go
AAT file 'kaicloud_aat.go' Generated 102 API Automated Tests for API version 0.110.0 in 277.533759ms.
sh -c 'export GOPATH=/home/raffi/work/dev/empowerthings/utils; go build kaicloud_aat.go  && cp kaicloud_aat bin && mv kaicloud_aat ../bin'
make[1]: Leaving directory `/home/raffi/work/dev/empowerthings/utils'
raffi@iot-micro-raffi ~/work/dev/empowerthings > 
```

This will generate the bin/kaicloud_aat executable.   

You can see that 102 test cases have been generated and no errors are reported.  
Errors may be reported if you have test case syntax, design or dependencies issues.  
They will be available in utils/gen-aat.log log file (search for EROR keyword).  

If some errors during binary generation happened then bin/kaicloud_aat may still have been generated but some of the test cases won't run as they haven't been fully generated.  Such test cases are going to appear as [NOT GENERATED] when executing the tool.  

**NOTE**: The generated source code that lead to the generation of the binary can be found in utils/kaicloud_aat.go.    


# 2. Executing bin/kaicloud_aat

By default, the tool is going to connect to *.dev.kaiostech.com on port 80 by using HTTP scheme. It doesn't use any configuration file and takes all its parameters from arguments.    

The tool is supposed to be run against **a cloud that has been set in test mode**, i.e. Common.Test=true in conf/cumulis_fe3.conf. This is required to expose some test API for some specific post processing functions like activating an account, receiving an email, fetching metrics, forcing the app list to refresh, etc ... . Failing to fulfill this pre-requisite will lead to some test case execution failures if not all.   

Below is an example of an execution output with default values:  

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

The output will provide:
* The test case index  
* The Test Case ID (actually a human readable name)  
* The returned HTTP Code of the cloud response  
* The result of the test case execution  
* The request ID of this request (so that it is easy to fetch the corresponding traces from the log files)  
* The execution time  

At the end, a summary is also printed.  

The status code is returning the number of errors. So if status code returns 0 then all test cases have successfully been executed with success.  

The accepted arguments are shown below:  

```bash
raffi@iot-micro-raffi ~/work/dev/empowerthings > ./bin/kaicloud_aat --help
Usage of ./bin/kaicloud_aat:
  -cycle int
    	Number of test cycle to execute. (default 1)
  -dn string
    	Base Server Domain Name to use for test (default "api.dev.kaiostech.com")
  -port int
    	Service port to use for test (default 80)
  -scheme string
    	HTTP Scheme to use for test (default "http")
  -version
    	Display current tool version and exit.
raffi@iot-micro-raffi ~/work/dev/empowerthings >
```

# 3. Basic introduction of writing Test Cases  

## 3.1. Test Cases Location  

All test cases are grouped into one single folder:   
```
common/go/src/empowerthings.com/cumulis/utils/aat/scenarios
```

So you are likely going to either create a new file or enrich an existing file. Usually the test cases of a specific API is written inside the corresponding domain file.   

For example, if I want to write test cases for the Account API, then I will edit account_aat.go.   


There you will find functions returning an array of T_TC structure ([]tc.T_TC).  

Writing test cases is all about creating T_TC structures in the right place.  


See for example the function Account_Post_TC(). Both the name of the function and the name of the file where it is found should help understand where it will be used:  POST /v3.0/accounts.   


## 3.2. Test Case injections

In order for the test cases to be executed, they need to be injected into their corresponding routes. Everything about AAT injection is happening in:  

```
cumulis_fe3/src/empowerthings.com/cumulis/cumulis_fe3/router
```

where all the routes are registered. Look at 
```
cumulis_fe3/src/empowerthings.com/cumulis/cumulis_fe3/router/reg_account.go
```

You will find the following: 
```go
       routes = append(routes, Route{
                "Account Creation",
                "POST",
                "/v3.0/accounts",
                DEFAULT_EP,
                handlers_common.NoCredCheck,
                nil,
                account.Create_Account,
                "", // We should not need permission to create account!
                core.T_Account{}.Post_Request(),
                core.T_Account{}.Post_Response(),
                scenarios.Account_Post_TC(),
        })

```

The AAT are actually injected as the last field of the route (just after the In/Out for documentation).  


If you want to add test cases for already injected test cases, then all you have to do is to add new test cases into the Account_Post_TC functions.  

If you want to create test cases for a non yet injected test cases, then you will have to do so at the right route.  


**NOTE**: you should now understand that test cases are not linearly written unlike other test tools. Meaning if you want to write one test case for 10 different APIs, then you will have to add one test case in 10 different functions and register these functions in the 10 API routes. You will also need to understand how to order them the way you want it.  


## 3.3. Test Case structure   

```go
tc.T_TC {
    Id: "fake_user_account_creation",   // Human readable ID. Used for ID but also
                                        // for dependencies management. 
    Method: "POST",                     // Optional. Usually taken from route.
    Cred: nil,                          // an AccessToken object
    InHeader: map[string]string {       // Header specification for the request
        "Content-Type": "application/json",
    },
    In: core.T_Account{                  // Body content for the request
        FirstName: "fake",
        LastName: "user",
        Login: "fake.user",
        LoginType: 1,
        Password: fake_user_password_byte,
        Email: "fake.user@tcl.com",
        Country: "fr",
        Language: "fr",
    },
    Code: 201,                        // Expected Status code. Anything else will
                                      // lead to test case execution failure. 
    Out: core.T_Account{              // Body content of the response. Each 
                                      // mentioned field is going to be checked
                                      // If different, then error will be reported.
        Id: "&{fake_user_account_id}",
        FirstName: "fake",
        LastName: "user",
        Login: "fake.user",
        LoginType: 1,
        Email: "fake.user@tcl.com",
        Country: "fr",
        Language: "fr",
    },
    ExecuteAfter: []string{ "root_account_creation" },  // Specify after which TC to 
                                                        // run if order is important
    PostProcessing: tc.Activate_Account,            // Specify some special post 
                                                    // processing functions.
    PostProcessingArgs: []interface{}{"fake.user@tcl.com"}, // Arguments to post 
                                                            // processing function above.
},
```


# 4. Writing first test case   

In this example, we suppose we are testing the following imaginary RESTFUL API:  

```
/v3.0/cars
```


then a possible Test Case would be:


```go
tc.T_TC {
    Id: "car_bmw_i528_creation",
    Method: "POST",
    Cred: nil,
    InHeader: map[string]string {
        "Content-Type": "application/json",
    },
    In: core.T_Car{
        Brand: "BMW",
        Model: "i528",
        Transmission: "auto",
        Year: 2016,
    },
    Code: 201,
    Out: core.T_Car{
        Brand: "BMW",
        Model: "i528",
        Transmission: "auto",
        Year: 2016,
    },
},
```

The **Id** field of the test case uniquely identify a given test case. It is important to give each test case a meaningful name to easily find the location of its definition. Indeed, it will come handy when managing dependencies ... .   

To make a good name, an **Id** should contain the following info:  
* The set name (or domain name) where it applies (to find the file where it is defined). Example: **car**.  
* a specific information for that particular record so that we can eventually make the differences between records on a similar set.  For example: **bmw_i528**.   
* finally, what type of operation we are making. For example: **creation**.   


The **Method** can be omitted but I like to put it explicitly so that I know what we are talking about. Normally we shouldn't specify such info as all the TC of a same function is supposed to have the same **Method** which should be the one of the route which it is injected in.   

The **Cred** field is now empty for sake of simplicity and will be introduced later. This means we suppose no credential is required to access this API.  

The **InHeader** field specifies the different headers that should be set when executing this particular test case. It is pretty straight forward.  

The **In** field specifies the data to put into the body. It can be of any type. But ultimately, it will be transformed to JSON by the AAT tool. Here we define a T_Car object with specific values for different fields ... . If no body is required then this field can be omitted.    

The **Code** contains the HTTP status supposed to be returned by the cloud. Any different value returned by the Cloud will lead to a TC execution failure.  

The **Out** field allows the tester to specify what are the expected results that need to be checked. If nothing is specified (the Out object is omitted or set to nil) then the tool won't verify any returned value. However if something non nil/non empty is specified  here, then it will be checked against the returned value as well. Any difference in value between the actual and the expected will lead to a TC execution failure.  

As we are creating a Car object, we expect its representation to be returned back. Hence we specify in **Out** whatever has been set in **In**.  


# 5. Capturing returned values - Using captured values   

## 5.1 Capturing returned values  

The testing tool provides the possibility to save returned values/object into variables.  

Of course, it also allows to use any captured value into a field or object.  

Note the new field **Id** in the **Out** field and the '&{' and '}' notation to specify a **write variable** in the previously altered example below.   

```go
tc.T_TC {
    Id: "car_bmw_i528_creation",
    Method: "POST",
    Cred: nil,
    InHeader: map[string]string {
        "Content-Type": "application/json",
    },
    In: core.T_Car{
        Brand: "BMW",
        Model: "i528",
        Transmission: "auto",
        Year: 2016,
    },
    Code: 201,
    Out: core.T_Car{
        Id: "&{car_bmw_i528_id}",
        Brand: "BMW",
        Model: "i528",
        Transmission: "auto",
        Year: 2016,
    },
},
```   

Indeed, when an object is created in a RESTFUL API, its full representation with its assigned ID is supposed to be returned. This is why we can specify the **Id** field with a **write variable**.   

After execution, the (global) variable 'car_bmw_i528_id' will hold the Car ID of that newly created object.   


## 5.2 Using captured values  

If we suppose the RESTFUL API proposes GET /v3.0/car/{id} route, then we can write the below TC for it as follow:  

```go
tc.T_TC {
    Id: "car_bmw_i528_get_one",
    Method: "GET",
    Cred: nil,
    UriParam: []string{"${car_bmw_i528_id}"},
    Code: 200,
    Out: core.T_Car{
        Id: "${car_bmw_i528_id}",
        Brand: "BMW",
        Model: "i528",
        Transmission: "auto",
        Year: 2016,
    },
},
```

Note the **UriParam** field of the TC where we specify the values to use for the parameterized URI and the **Id** field in the TC **Out** field.  

Here we expected the ID value of the returned object to match the value stored into 'car_bmw_i528_id' global variable.  


## 5.3 Saving the full representation of an object   

### 5.3.1 Structureless

You can also save the full representation of the object if you wanted to as shown below:  

```go
tc.T_TC {
    Id: "car_bmw_i528_get_one",
    Method: "GET",
    Cred: nil,
    UriParam: []string{"${car_bmw_i528_id}"},
    Code: 200,
    Out: "&{car_bmw_i528_object}",
},
```

Here, with such a syntax, the full response of the body returned by the server will be saved/stored into the "car_bmw_i528_object" global variable. However such operation is not always desired as it involves loosing the structure of the object which is saved as a interface{} object. Indeed, the testing tool doesn't yet support the possibility to make use of sub-fields of a structured object later on ... . So such move might not be the best things to do ... .     

### 5.3.2 Structureful for special cases

Some objects might be saved with their right type. For the time being, only the following types are supported:  

* T_AccessToken  
* CError   

To save such object, the Out field should contain the T_TC_Store_Rsp object which has two fields:  
* Type: contain the expected type of the response body  
* Variable: contains the name of the variable to write to (with &{ and } notation).  

See the example below:  


```go
        tc.T_TC {
            Id: "root_login",
            Method: "POST",
            InHeader: map[string]string {
                "Content-Type": "application/json",
            },
            In: root_login,
            Code: 201,
            Out: tc.T_TC_Store_Rsp{ Type:T_AccessToken{}, Variable: "&{root_access_token}" },
            Dependencies: []string{ "root_account_creation" },
        },
```

The previous example will save the returned object as an AccessToken type into the given variable so that it can later be referenced.  

This is particularly handy for the Cred directive that is taking a T_AccessToken object. This is actually the way credential data are captured upon login and then reused in Cred directives. With the previous TC being executed, it is then possible to use the saved AccessToken into a Cred field as shown in the example below:  

```go
       tc.T_TC {
            Id: "root_foo_game_app_summary_get_one",
            Method: "GET",
            Cred: "${root_access_token}",
            UriParam: []string{"${fake_dev_foo_game_app_id}"},
            Code: 200,
            Out: sc.T_AppSummary{ 
                Id: "${fake_dev_foo_game_app_id}",
                Name: "fakedevfoogame",
                DisplayName: "Fake Dev Foo Game",
                Type: "privileged",
                Category: 10,
            },
            ExecuteAfter: []string{ "fake_user_foo_game_app_summary_failed_get_one" },
        },
```


## 5.4 More advanced Usage or UriParam field   


If the URI is of the form
```
  /blah/blah/{x}/blah/{y}/blah/{z} 
```

then UriParam should holds the corresponding value to replace them in that same order:   

```go
    UriParam: []string{"value for x", "value for y", "value for z"},
```

In the above syntax, 'value for x' will be used verbatim for the {x} URI parameter. Hence the result of replacement will lead to:   

```
  /blah/blah/value for x/blah/value for y/blah/value for z 
```


The **UriParam** may also contain references to global variable or a mix of plain characters with global variables, like: 


```go
    UriParam: []string{"${x_value}", "${y_value}", "${z_value}-zzzzz"},
```

If x_value=ABC,   y_value=123 and z_value=LMN123, then the replaced URI will look like:  
```
  /blah/blah/ABC/blah/123/blah/LMN123-zzzzz 
```

**NOTE**: An error is reported at test binary generation if it is found that the number of URI parameters don't match the given URI arguments.   

# 6. Test Case Ordering (for execution)

## 6.1. Implicit Dependency  

Using a variable with ${ } notation in one TC implicitly involves a dependency relationship creation between the TC making use of the variable for read and the TC creating the variable with &{ } notation.   

Hence, given the two previous examples with cars above, the "car_bmw_i528_get_one" TC **implicitly depends** on the successful execution of "car_bmw_i528_creation" TC:   

```
 car_bmw_i528_get_one    Depends on    car_bmw_i528_creation
  ${car_bmw_i528_id}        ===>         &{car_bmw_i528_id}
 
```

If for some reason the execution of "car_bmw_i528_creation" TC fails, then the execution of "car_bmw_i528_get_one" will be skipped (as the **depending** value hasn't been created/written).  


**NOTE: Such behavior of implicit dependency relationship is automatic by just declaring the creation or usage of variables and doesn't require any additional steps from the test writer.**   


The test tool is going to order the test cases and execute them in an order that will observe dependency links.   

Suppose the following dependencies:  

```
      A  +------>   B  ------>  D
         |                      ^
         |                      |
         +------>   C  -------> E
                    |
                    | 
                    +-------> F
```

Then there will be several possible valid execution orders:  

```
* F D E B C A 
* F D E C B A 
* D F E B C A 
* D F E C B A 
...
...
```

All orders are valid. But only one among them will be used by the test tool.  

## 6.2. Explicit Dependency with Dependencies directive

It is possible to specify explicitly a dependency between 2 TC.  

Just use the Dependencies field of the TC as the example below shows: 

```go
tc.T_TC {
    Id: "A",
    Method: "GET",
    Cred: nil,
    UriParam: []string{"${xxx}"},
    Code: 200,
    Dependencies: []string { "B", "C" },
},
```

The previous example just explicitly specifies that TC A depends on TC "B" and "C".  


Explicit dependency is required when dependency relationship is depending on side effects made in cloud and that is not seen via variables usage. For example, the Fetch_App_List TC should depends on the publication of an app. Such use cases don't share variables preventing automatic relationship. Hence explicit dependency directive is required here.   

## 6.3. Impact of dependency on execution  

As a consequence, in case a TC fails to execute then all its depending TC are going to be skipped. This is normal since the pre-requisites of all depending TCs are not available.   

So if a TC is marked as SKIPPED during execution, it only means that some previous TC that this TC is depending on has failed to execute (or even hasn't been generated properly).   


## 6.4. Ordering with ExecuteAfter directive 

Sometimes, we just want to execute a TC after another one without however creating a dependency relationship where if one fails then the other is skipped.   

You can use ExecuteAfter directive exactly the same way as 'Dependencies' but minus the creation of a dependency relationship. It will just impact the execution order.  

For example:  

```go
tc.T_TC {
    Id: "D",
    Cred: nil,
    UriParam: []string{"${xxx}"},
    Code: 200,
    ExecuteAfter: []string { "F" },
},
```

will make sure that 'D' will be executed after 'F'.

**NOTE**: The ExecuteAfter directive won't execute current TC **just after** the listed TCs. It will just insure that the ordering will fulfill this constraint.  


# 7. PostProcessing & PostProcessingArgs directives and functions  

## 7.1. Overview 

There are cases when some shortcuts should be made and taken in order to reach a state of the system allowing for some TC to be executed.  

The TC framework provides some post processing functions described below for such purpose.   

## 7.2. Activate_Account 

* Parameters:  
1. Email Address of the account to activate

* Side Effect:  
This post processing function will activate the account directly via database (there is a new API made available only when FE3 is put in TEST mode).  

* Usage Example:  

```go
        tc.T_TC {
            Id: "fake_user_account_creation",
            Method: "POST",
            Cred: nil,
            InHeader: map[string]string {
                "Content-Type": "application/json",
            },
            In: core.T_Account{ 
                FirstName: "fake",
                LastName: "user",
                Login: "fake.user",
                LoginType: 1,
                Password: fake_user_password_byte,
                Email: "fake.user@tcl.com",
                Country: "fr",
                Language: "fr",
            },
            Code: 201,
            Out: core.T_Account{ 
                Id: "&{fake_user_account_id}",
                FirstName: "fake",
                LastName: "user",
                Login: "fake.user",
                LoginType: 1,
                Email: "fake.user@tcl.com",
                Country: "fr",
                Language: "fr",
            },
            ExecuteAfter: []string{ "root_account_creation" },
            PostProcessing: tc.Activate_Account,
            PostProcessingArgs: []interface{}{"fake.user@tcl.com"},
        },
```

## 7.3. Fetch_And_Store_Account_Activation_Link

* Parameters:  
1. Email Address of the account
2. Variable name with &{ } notation that will hold the value of the activation link 


* Side Effect:  
Get the activation link that would have been sent by email to this account if not in test mode and save it into the global variable specified as second parameter.  

* Usage Example:  


```go
        tc.T_TC {
            Id: "fake_dev_developer_creation",
            Method: "POST",
            Cred: nil,
            InHeader: map[string]string {
                "Content-Type": "application/json",
            },
            In: core.T_Developer{ 
                FirstName: "fake",
                LastName: "dev",
                Login: "fake.dev",
                IsDeveloper: true,
                Password: fake_dev_password_byte,
                Email: "fake.dev@tcl.com",
                Country: "fr",
                Language: "fr",
            },
            Code: 201,
            Out: core.T_Developer{ 
                Id: "&{fake_dev_developer_id}",
                FirstName: "fake",
                LastName: "dev",
                Login: "fake.dev",
                IsDeveloper: true,
                Email: "fake.dev@tcl.com",
                Country: "fr",
                Language: "fr",
            },
            PostProcessing: tc.Fetch_And_Store_Account_Activation_Link,
            PostProcessingArgs: ([]interface{}{"fake.dev@tcl.com", "&{fake_dev_developer_activation_link}"}),
        },

```


Then to activate that account via activation link, the following TC can be created for the email check route:  


```go
       tc.T_TC {
            Id: "fake_dev_developer_activation",
            Method: "GET",
            Cred: nil,
            Uri: "${fake_dev_developer_activation_link}",
            Code: 302,
        },
```

**NOTE**: We are overloading the URI field of the Test Case with the value saved in previous test case.   



## 7.4. Activate_And_Assign_Role 

* Parameters:  
1. Email Address of the account to activate
2. Account ID of the account to activate 
3. Role ID to assign to the account 


* Side Effect:  
This post processing function will activate the account directly via database (there is a new API made available only when FE3 is put in TEST mode) and then assign the given role to the user via a call to PUT /v3.0/accountroles/{account_id} API (it will create a short lived JWT token that just give him the authorization to call that API).  

* Usage Example:  

```go
        tc.T_TC {
            Id: "root_account_creation",
            Method: "POST",
            Cred: nil,
            InHeader: map[string]string {
                "Content-Type": "application/json",
            },
            In: core.T_Account{ 
                FirstName: "root",
                LastName: "admin",
                Login: "root",
                LoginType: 1,
                Password: root_password_byte,
                Email: "root.admin@tcl.com",
                Country: "US",
                Language: "en",
            },
            Code: 201,
            Out: core.T_Account{ 
                Id: "&{root_account_id}",
                FirstName: "root",
                LastName: "admin",
                Login: "root",
                LoginType: 1,
                Email: "root.admin@tcl.com",
                Country: "US",
                Language: "en",
            },
            PostProcessing: tc.Activate_And_Assign_Role,
            PostProcessingArgs: []interface{}{ "root.admin@tcl.com", "${root_account_id}", "7MzBdARj5JGLWl5Lgate" },
        },
```


## 7.5 Force_Refresh_Cache

* Parameters:  
None.

* Side Effect:  
Force a refresh of the App List cache in FE so that a call to the App Fetch List API will return the latest known version of the list.   

* Usage Example:  

```go
       tc.T_TC {
            Id: "fake_dev_foo_game_app_summary_deletion",
            Method: "DELETE",
            Cred: "${fake_dev_access_token}",
            UriParam: []string{"${fake_dev_foo_game_app_id}"},
            Code: 204,
            ExecuteAfter: []string{ "root_foo_news_app_summary_get_one","fake_dev_foo_game_app_version_get_one_with_artifact", "fake_dev_foo_game_app_version_sign", "fake_dev_foo_game_app_version_test", "fake_dev_foo_game_app_version_approve", "fake_dev_foo_game_app_version_publish"  },
            PostProcessingArgs: []interface{}{ },
            PostProcessing: tc.Force_Refresh_Cache,
        },

```

In the TC above, we delete an App Summary. In order for the FE to reflect the change right away, we make use of the Force_Refresh_Cache post processing function.  

