## 1. Pre-requisites   

### 1.1 Modify Git Global config to use SSH instead of HTTPS access   

In order for the Go Module to work with our own private Gitlab system,   
we have to force Git to use SSH to access gitlab repositories.   

This is achieved either by:   

```bash
git config --global url."git@git.kaiostech.com:".insteadOf "https://git.kaiostech.com/"
```

or manually adding following block into your ~/.gitconfig:  

```
[url "git@git.kaiostech.com:"]
	insteadOf = https://git.kaiostech.com/
```  

## 2. Splitting empowerthings to cumulis, common and thirdparty repositories   

### 2.1 What do we want to achieve?   

This section describes the target to achieve and provides some rationales on why we made some decisions.  

This target to achieve is to split the empowerthings repository into 3 following repositories:  

* thirdparty: contains all the thirdparty Golang dependencies (basically the former thirdparty top folder)  
* common: contains all the common Golang code written by ourselves (basically the former common top folder)  
* cumulis: contains all the artifacts to compile and obtain minus the thirdparty and common which will now be referenced via the Go Module mechanism.   


The layout of cumulis should be changed in order to not depend on the GOPATH mechanism to build all the artifacts.  

From now on, the Go Module mechanism should be used instead.  

As a consequence, the src/{domain name} directory layout will disappear as all the artificial symbolic links that allowed to map some dependencies to the right place.  


With the Go Module mechanism, the dependencies will be downloaded into a cache. If GOPATH environment variable is **NOT** defined, then the cache is going to be $HOME/go. If the GOPATH environment variable is defined, then the cache is going to be $GOPATH/pkg. However in the latter case, no go.mod can be found in the same place as pkg. So basically the latter solution cannot be used in our case. We have to use the solution without GOPATH being defined.   

The original attempt lead to the creation of the pkg folder in cumulis_fe, cumulis_fe3, cumulis_ll3, cumulis_cp3 and utils folders which means the dependencies were downloaded 5 times which dramatically increased the compilation time. The reason for such behavior was the usage of several Makefiles each defining a different GOPATH locations.   

To overcome the above undesired behavior, we have to change the top Makefile in order to build everything from the top folder which in turn will involve caching all the dependency into a single cache folder in $HOME/go.   

Since the cache is going to be stored outside of the repository, the 'make clean' command will never delete such cache. However, in case of dependency conflict we might need to delete the entire cache. Hence a new target 'clear_cache' has been added to force cleaning our $HOME/go folder.  


### 2.2 Fetch a fresh version  

BASE_DIR is a working directory on your local machine where you are going to store
the repositories.   

```bash
cd ${BASE_DIR}
git clone git@git.kaiostech.com:cloud/empowerthings.git empowerthings.tosplit
```

### 2.3 Separate Thirdparty

```bash
cd ${BASE_DIR}
mkdir thirdparty

mv empowerthings.tosplit/thirdparty/go/src/code.google.com thirdparty/
mv empowerthings.tosplit/thirdparty/go/src/github.com thirdparty/
mv empowerthings.tosplit/thirdparty/go/src/golang.org thirdparty/
mv empowerthings.tosplit/thirdparty/go/src/gopkg.in/ thirdparty/

cd thirdparty

# Deleting eventual go.mod files found into the thirparties and that will 
# interfere with the expected behavior of the thirdparty repository. 
find . -name go.mod -exec rm -Rf {} \;

# Add go-ini/ini for aws SDK dependency
git clone https://github.com/go-ini/ini
mkdir github.com/go-ini
# Deleting the *_test.go files due to other dependencies requirement.
rm -Rf ini/.git ini/.github ini/*_test.go
mv ini github.com/go-ini

#  Adding github.com/jmespath/go-jmespath dependency for AWS SDK
git clone https://github.com/jmespath/go-jmespath
cd go-jmespath
git checkout 0.2.2
cd ..
mkdir github.com/jmespath
# Deleting the *_test.go files due to other dependencies requirement.
rm -Rf go-jmespath/.git go-jmespath/.github go-jmespath/*_test.go
mv go-jmespath github.com/jmespath


# Remapping the import of the thirdparty to the new thirdparty repository.
# (thirdparty modules may depend on other modules themselve found into that 
# same thirdparty repository so that we don't have any external dependency).
find . -type f -name \*.go  -exec sed -i 's/"code.google.com/"git.kaiostech.com\/cloud\/thirdparty\/code.google.com/g' {} \;
find . -type f -name \*.go  -exec sed -i 's/"golang.org/"git.kaiostech.com\/cloud\/thirdparty\/golang.org/g' {} \;
find . -type f -name \*.go  -exec sed -i 's/"github.com/"git.kaiostech.com\/cloud\/thirdparty\/github.com/g' {} \;
find . -type f -name \*.go  -exec sed -i 's/"gopkg.in/"git.kaiostech.com\/cloud\/thirdparty\/gopkg.in/g' {} \;

go mod init git.kaiostech.com/cloud/thirdparty

git init 

git add code.google.com github.com go.mod golang.org gopkg.in

git commit -m 'thirdparty: initial commit of v1.0.0' 

git tag v1.0.0

git remote add origin git@git.kaiostech.com:cloud/thirdparty.git

git push --tags origin master
```

### 2.4 Separate common  

```bash
cd ${BASE_DIR}
mkdir common

mv empowerthings.tosplit/common/go/src/empowerthings.com/cumulis/cerrors common/
mv empowerthings.tosplit/common/go/src/empowerthings.com/cumulis/config common/
mv empowerthings.tosplit/common/go/src/empowerthings.com/cumulis/db common/
mv empowerthings.tosplit/common/go/src/empowerthings.com/cumulis/fs common/
mv empowerthings.tosplit/common/go/src/empowerthings.com/cumulis/limits common/
mv empowerthings.tosplit/common/go/src/empowerthings.com/cumulis/model common/
mv empowerthings.tosplit/common/go/src/empowerthings.com/cumulis/mq common/
mv empowerthings.tosplit/common/go/src/empowerthings.com/cumulis/perms common/
mv empowerthings.tosplit/common/go/src/empowerthings.com/cumulis/security common/
mv empowerthings.tosplit/common/go/src/empowerthings.com/cumulis/test common/
mv empowerthings.tosplit/common/go/src/empowerthings.com/cumulis/utils common/

cd common

# Modifying all import path
find . -name \*.go  -exec sed -i 's/"empowerthings.com\/cumulis/"git.kaiostech.com\/cloud\/cumulis/g' {} \;

# Remapping common modules
find . -type f -name \*.go  -exec sed -i 's/"git.kaiostech.com\/cloud\/cumulis\/cerrors/"git.kaiostech.com\/cloud\/common\/cerrors/g' {} \;
find . -type f -name \*.go  -exec sed -i 's/"git.kaiostech.com\/cloud\/cumulis\/config/"git.kaiostech.com\/cloud\/common\/config/g' {} \;
find . -type f -name \*.go  -exec sed -i 's/"git.kaiostech.com\/cloud\/cumulis\/db/"git.kaiostech.com\/cloud\/common\/db/g' {} \;
find . -type f -name \*.go  -exec sed -i 's/"git.kaiostech.com\/cloud\/cumulis\/fs/"git.kaiostech.com\/cloud\/common\/fs/g' {} \;
find . -type f -name \*.go  -exec sed -i 's/"git.kaiostech.com\/cloud\/cumulis\/limits/"git.kaiostech.com\/cloud\/common\/limits/g' {} \;
find . -type f -name \*.go  -exec sed -i 's/"git.kaiostech.com\/cloud\/cumulis\/model/"git.kaiostech.com\/cloud\/common\/model/g' {} \;
find . -type f -name \*.go  -exec sed -i 's/"git.kaiostech.com\/cloud\/cumulis\/mq/"git.kaiostech.com\/cloud\/common\/mq/g' {} \;
find . -type f -name \*.go  -exec sed -i 's/"git.kaiostech.com\/cloud\/cumulis\/perms/"git.kaiostech.com\/cloud\/common\/perms/g' {} \;
find . -type f -name \*.go  -exec sed -i 's/"git.kaiostech.com\/cloud\/cumulis\/security/"git.kaiostech.com\/cloud\/common\/security/g' {} \;
find . -type f -name \*.go  -exec sed -i 's/"git.kaiostech.com\/cloud\/cumulis\/test/"git.kaiostech.com\/cloud\/common\/test/g' {} \;
find . -type f -name \*.go  -exec sed -i 's/"git.kaiostech.com\/cloud\/cumulis\/utils/"git.kaiostech.com\/cloud\/common\/utils/g' {} \;

# Remapping thirdparty libraries to their new repository.
find . -type f -name \*.go  -exec sed -i 's/"code.google.com/"git.kaiostech.com\/cloud\/thirdparty\/code.google.com/g' {} \;
find . -type f -name \*.go  -exec sed -i 's/"golang.org/"git.kaiostech.com\/cloud\/thirdparty\/golang.org/g' {} \;
find . -type f -name \*.go  -exec sed -i 's/"github.com/"git.kaiostech.com\/cloud\/thirdparty\/github.com/g' {} \;
find . -type f -name \*.go  -exec sed -i 's/"gopkg.in/"git.kaiostech.com\/cloud\/thirdparty\/gopkg.in/g' {} \;


# Manually fix some files: 
CHANGE:@utils/aat/aat_header.go:42
	"git.kaiostech.com/cloud/cumulis/utils/version"

DELETE: @utils/health_check/health_check.go:19
    "empowerthings.com/version"

CHANGE: @utils/health_check/health_check.go:41
func Init(service string, port int, newrate rate.Limit, newburst int, version, build_id, build_date, builder, go_version string) bool {

CHANGE: @utils/health_check/health_check.go:53-57
	response.Service["Version"] = version
	response.Service["BuildID"] = build_id
	response.Service["BuildDate"] = build_date
	response.Service["Builder"] = builder
	response.Service["GoVersion"] = go_version

go mod init git.kaiostech.com/cloud/common

git init 

git add cerrors config db fs go.mod limits model mq perms security test utils

git commit -m 'common: initial commit of v1.0.0' 

git tag v1.0.0

git remote add origin git@git.kaiostech.com:cloud/common.git

git push --tags origin master
```

### 2.5 Adjust and remap empowerthings repo  

```bash
cd ${BASE_DIR}
cd empowerthings.tosplit

rm -Rf .git
rm -Rf thirdparty
rm -Rf common

rm -Rf bin/{deploy.sh,release.sh,test_service.sh,start_cloud.sh,stop_cloud.sh,start_push.sh,stop_push.sh}

go mod init git.kaiostech.com/cloud/cumulis

# Modifying import path
find . -name \*.go  -exec sed -i 's/"empowerthings.com\/cumulis/"git.kaiostech.com\/cloud\/cumulis/g' {} \;

# Remapping common modules
find . -type f -name \*.go  -exec sed -i 's/"git.kaiostech.com\/cloud\/cumulis\/cerrors/"git.kaiostech.com\/cloud\/common\/cerrors/g' {} \;
find . -type f -name \*.go  -exec sed -i 's/"git.kaiostech.com\/cloud\/cumulis\/config/"git.kaiostech.com\/cloud\/common\/config/g' {} \;
find . -type f -name \*.go  -exec sed -i 's/"git.kaiostech.com\/cloud\/cumulis\/db/"git.kaiostech.com\/cloud\/common\/db/g' {} \;
find . -type f -name \*.go  -exec sed -i 's/"git.kaiostech.com\/cloud\/cumulis\/fs/"git.kaiostech.com\/cloud\/common\/fs/g' {} \;
find . -type f -name \*.go  -exec sed -i 's/"git.kaiostech.com\/cloud\/cumulis\/limits/"git.kaiostech.com\/cloud\/common\/limits/g' {} \;
find . -type f -name \*.go  -exec sed -i 's/"git.kaiostech.com\/cloud\/cumulis\/model/"git.kaiostech.com\/cloud\/common\/model/g' {} \;
find . -type f -name \*.go  -exec sed -i 's/"git.kaiostech.com\/cloud\/cumulis\/mq/"git.kaiostech.com\/cloud\/common\/mq/g' {} \;
find . -type f -name \*.go  -exec sed -i 's/"git.kaiostech.com\/cloud\/cumulis\/perms/"git.kaiostech.com\/cloud\/common\/perms/g' {} \;
find . -type f -name \*.go  -exec sed -i 's/"git.kaiostech.com\/cloud\/cumulis\/security/"git.kaiostech.com\/cloud\/common\/security/g' {} \;
find . -type f -name \*.go  -exec sed -i 's/"git.kaiostech.com\/cloud\/cumulis\/test/"git.kaiostech.com\/cloud\/common\/test/g' {} \;
find . -type f -name \*.go  -exec sed -i 's/"git.kaiostech.com\/cloud\/cumulis\/utils/"git.kaiostech.com\/cloud\/common\/utils/g' {} \;

# Remapping thirdparty libraries
find . -type f -name \*.go  -exec sed -i 's/"code.google.com/"git.kaiostech.com\/cloud\/thirdparty\/code.google.com/g' {} \;
find . -type f -name \*.go  -exec sed -i 's/"golang.org/"git.kaiostech.com\/cloud\/thirdparty\/golang.org/g' {} \;
find . -type f -name \*.go  -exec sed -i 's/"github.com/"git.kaiostech.com\/cloud\/thirdparty\/github.com/g' {} \;
find . -type f -name \*.go  -exec sed -i 's/"gopkg.in/"git.kaiostech.com\/cloud\/thirdparty\/gopkg.in/g' {} \;
```

### 2.6 Adjust and remap cumulis_ll3  

```bash
cd ${BASE_DIR}

cd cumulis_ll3
rm -Rf clean.bat make.bat .settings/ .project

mv src/empowerthings.com/cumulis/cumulis_ll3/* .

# Removing all Symbolic links
find . -type l -exec rm {} \;

# Altering import for common_actions 
find . -type f -name \*.go -exec sed -i 's/"git.kaiostech.com\/cloud\/cumulis\/cumulis_ll3\/actions\/common"/common "git.kaiostech.com\/cloud\/common\/utils\/actions_common"/g' {} \;


# Undo some undesired changes from previous command
CHANGE cumulis_ll3/actions/core_v1_0/contactcheck/contactcheck_actions.go:7 
	common "git.kaiostech.com/cloud/common/utils/actions_common"

CHANGE cumulis_ll3/actions/core_v1_0/contactcheck/contactcheck_utils.go:7 
	common "git.kaiostech.com/cloud/common/utils/actions_common"

# Delete makefile! 
rm Makefile

rm -Rf src
```

* Modify cumulis_ll.go:  

```
CHANGE cumulis_ll3/cumulis_ll.go:64
       "git.kaiostech.com/cloud/cumulis/cumulis_ll3/version"

CHANGE cumulis_ll3/cumulis_ll.go:118
		health_check.Init("fe3", _conf.FrontLayer.HealthCheck.HealthCheckPort, rate.Limit(_conf.FrontLayer.HealthCheck.HealthCheckRate), _conf.FrontLayer.HealthCheck.HealthCheckBurst,version.Get_Version(), version.Get_BuildID(), version.Get_Build_Date(), version.Get_Builder(), version.Get_GoVersion())
```

### 2.7 Adjust and remap cumulis_fe3  

```bash
cd ${BASE_DIR}
cd cumulis_fe3
rm -Rf clean.bat make.bat .settings/ .project

mv src/empowerthings.com/cumulis/cumulis_fe3/* .

# Delete Makefile
rm Makefile

rm -Rf src
```

* Modify cumulis_fe.go:  

```
CHANGE cumulis_fe3/cumulis_fe.go:49
       "git.kaiostech.com/cloud/cumulis/cumulis_fe3/version"

CHANGE cumulis_fe3/cumulis_fe.go:99
		health_check.Init("fe3", _conf.FrontLayer.HealthCheck.HealthCheckPort, rate.Limit(_conf.FrontLayer.HealthCheck.HealthCheckRate), _conf.FrontLayer.HealthCheck.HealthCheckBurst,version.Get_Version(), version.Get_BuildID(), version.Get_Build_Date(), version.Get_Builder(), version.Get_GoVersion())
```

### 2.8 Adjust and remap cumulis_fe  

```bash
cd ${BASE_DIR}
cd cumulis_fe
rm -Rf clean.bat make.bat .settings/ .project

mv src/empowerthings.com/cumulis/cumulis_fe/* .
rm -Rf src

# Delete makefile
rm Makefile
```

* Modify cumulis_fe.go:   

```
CHANGE cumulis_fe/cumulis_fe.go:43
	"git.kaiostech.com/cloud/cumulis/cumulis_fe/version"

```

### 2.9 Adjust and remap cumulis_cp3  

```bash
cd ${BASE_DIR}
cd cumulis_cp3
rm -Rf .project

mv src/empowerthings.com/cumulis/cumulis_cp3/* .
rm -Rf src

# Delete Makefile:  
rm Makefile
```

* Modify cumulis_cp.go:  

```
CHANGE cumulis_fe/cumulis_cp3.go:6
	common "git.kaiostech.com/cloud/common/utils/actions_common"

ADD cumulis_fe/cumulis_cp3.go:7
	"git.kaiostech.com/cloud/cumulis/cumulis_cp3/actions"

CHANGE cumulis_fe/cumulis_cp3.go:31
	"git.kaiostech.com/cloud/cumulis/cumulis_cp3/version"

CHANGE cumulis_fe/cumulis_cp3.go:77
		health_check.Init("cp3", _conf.CampaignProcessor.HealthCheck.HealthCheckPort, rate.Limit(_conf.CampaignProcessor.HealthCheck.HealthCheckRate), _conf.CampaignProcessor.HealthCheck.HealthCheckBurst,version.Get_Version(), version.Get_BuildID(), version.Get_Build_Date(), version.Get_Builder(),version.Get_GoVersion())
```


* Altering import for common_actions:  

```bash
find . -type f -name \*.go -exec sed -i 's/"git.kaiostech.com\/cloud\/cumulis\/cumulis_cp3\/actions\/common"/common "git.kaiostech.com\/cloud\/common\/utils\/actions_common"/g' {} \;
```

### 2.10 Adjust and remap utils   

```bash
cd ${BASE_DIR}
cd utils
rm -Rf clean.bat make.bat .settings/ .project

mv src/empowerthings.com/utils/* .
rm -Rf src

# Delete Makefile:  
rm Makefile
```

* Delete fxpush_client_w3c:  

```
rm -Rf fxpush_client_w3c
```

* Fix import path:  

```bash
find . -name \*.go  -exec sed -i 's/"empowerthings.com\/utils/"git.kaiostech.com\/cloud\/cumulis\/utils/g' {} \;
```

* Modify gen_doc.go:  

```
CHANGE gen_doc/gen_doc.go:12
	"git.kaiostech.com/cloud/cumulis/utils/version"
```

* Modify gen_aat.go:  

```
CHANGE gen_aat/gen_aat.go:12
	"git.kaiostech.com/cloud/cumulis/utils/version"
```
### 2.11 Create main Makefile  

Create the main Makefile with below content:  

```makefile
GOPATH:=$(shell pwd)
GO:=go
GOFLAGS:=-v -p 1

TEST_TARGETS:=bin/test_key_holder bin/test_flate_compress bin/test_uuid bin/test_abase64 bin/test_onepw bin/test_mail bin/test_sms bin/test_s3 bin/test_xoroshiro128p bin/test_splitmix64 bin/test_redis bin/test_empowerthings_func bin/test_fcm_message bin/test_fcm_notification bin/test_fcm_both bin/test_aps_message bin/test_aps_notification bin/test_aps_both bin/test_daemonize bin/test_mqcliman bin/test_mqclient bin/test_mqclient2 bin/test_mqclient3 bin/test_mqserver bin/test_mqserver2 bin/test_fs bin/test_hasher bin/test_smpp bin/test_permtree bin/test_gcache bin/test_httpstats bin/test_dn

TOOL_TARGETS:=bin/test_hawk bin/gen_rsa_keys bin/gen_token bin/check_token bin/analyze_token bin/gen_onepw bin/from_seed bin/hashint bin/redis_cli bin/fxpush_client bin/kai_monitor bin/s3_client bin/gen_doc bin/gen_aat bin/gen_perms bin/payment_options bin/fix_appversion_package_location bin/import_price_profiles bin/fix_products_icons

CLOUD_TARGETS:=bin/cumulis_ll3 bin/cumulis_cp3 bin/cumulis_fe bin/cumulis_fe3

VERSION_DOCKER:=$(shell echo -e "{\n\"empowerthings\" : {\n \"version\" : \"$$(cat .version)\",\n  \"tag\":\""$$(cat .version)"\"\n}\n}" > bom.json)
GITREF:=$(shell if [ -d .git ]; then git describe --tags --abbrev=9; else echo "none"; fi)

default: cumulis_dl3 ${CLOUD_TARGETS} tools test

.PHONY: cumulis_dl3 cumulis_ll3 cumulis_cp3 cumulis_fe cumulis_fe3 tools

tools: ${TOOL_TARGETS}

all: clean default tools test

test: ${TEST_TARGETS}

utils: 

cumulis_dl3:
	sh -c 'cd cumulis_dl3; make'

cumulis_ll3/version/version.go: .version
	sh -c 'mkdir cumulis_ll3/version && ./bin/gen_version_go.sh .version >$@'

cumulis_fe3/version/version.go: .version
	sh -c 'mkdir cumulis_fe3/version && ./bin/gen_version_go.sh .version >$@'

cumulis_fe/version/version.go: .version
	sh -c 'mkdir cumulis_fe/version && ./bin/gen_version_go.sh .version >$@'

cumulis_cp3/version/version.go: .version
	sh -c 'mkdir cumulis_cp3/version && ./bin/gen_version_go.sh .version >$@'

utils/version/version.go: .version
	sh -c 'mkdir utils/version && ./bin/gen_version_go.sh .version >$@'

bin/cumulis_ll3: cumulis_ll3/version/version.go
	@echo "========== Compiling $@ =========="
	sh -c '$(GO) build $(GOFLAGS) -o $@ git.kaiostech.com/cloud/cumulis/cumulis_ll3'

bin/cumulis_cp3: cumulis_cp3/version/version.go
	@echo "========== Compiling $@ =========="
	sh -c '$(GO) build $(GOFLAGS) -o $@ git.kaiostech.com/cloud/cumulis/cumulis_cp3'

bin/cumulis_fe: cumulis_fe/version/version.go
	@echo "========== Compiling $@ =========="
	sh -c '$(GO) build $(GOFLAGS) -o $@ git.kaiostech.com/cloud/cumulis/cumulis_fe'

bin/cumulis_fe3: cumulis_fe3/version/version.go
	@echo "========== Compiling $@ =========="
	sh -c '$(GO) build $(GOFLAGS) -o $@ git.kaiostech.com/cloud/cumulis/cumulis_fe3'

aat: bin/kaicloud_aat

# Automatic rule to match almost everything! This is why we have a 'if' check below to generate only if matching a valid path
# %:
#     @sh -c 'binary_name=`basename $@`; if [ -d utils/$${binary_name} ]; then echo "========== Compiling $@ ==========" && echo $(GO) build $(GOFLAGS) -o $@ git.kaiostech.com/cloud/cumulis/utils/$${binary_name} && $(GO) build $(GOFLAGS) -o $@ git.kaiostech.com/cloud/cumulis/utils/$${binary_name}; fi'
#
#     # For all tools depending on the version, we have to create the explicit rule as it cannot be match with implicit rule.
bin/gen_doc: utils/version/version.go
	@echo "========== Compiling $@ =========="
	@sh -c 'binary_name=`basename $@`;  echo $(GO) build $(GOFLAGS) -o $@ git.kaiostech.com/cloud/cumulis/utils/$${binary_name} && $(GO) build $(GOFLAGS) -o $@ git.kaiostech.com/cloud/cumulis/utils/$${binary_name}'

bin/gen_aat: utils/version/version.go
	@echo "========== Compiling $@ =========="
	@sh -c 'binary_name=`basename $@`; echo $(GO) build $(GOFLAGS) -o $@ git.kaiostech.com/cloud/cumulis/utils/$${binary_name} && $(GO) build $(GOFLAGS) -o $@ git.kaiostech.com/cloud/cumulis/utils/$${binary_name}'

bin/kaicloud_aat: utils/kaicloud_aat/kaicloud_aat.go utils/version/version.go
	@sh -c 'binary_name=`basename $@`; echo $(GO) build $(GOFLAGS) -o $@ git.kaiostech.com/cloud/cumulis/utils/$${binary_name} && $(GO) build $(GOFLAGS) -o $@ git.kaiostech.com/cloud/cumulis/utils/$${binary_name}'

utils/kaicloud_aat/kaicloud_aat.go: bin/gen_aat
	sh -c 'mkdir -p utils/kaicloud_aat && ./bin/gen_aat -out $@'

deploy: clean cumulis_dl3 ${CLOUD_TARGETS} tools
	version=`cat .version`; output_folder=empowerthings-$${version}; mkdir -p /tmp/$${output_folder}/bin && cp -a bin/{cumulis_fe,cumulis_fe3,cumulis_ll3,cumulis_cp3,run_cumulisdl3.sh,run3.sh,start_cloud.sh,stop_cloud.sh,service_functions.sh,start_service.sh,stop_service.sh,cumulis_dl3-$${version}.jar,functions.sh,jars,conf} /tmp/$${output_folder}/bin/ && mkdir -p /tmp/$${output_folder}/conf/ && cp -a RELEASE.txt /tmp/$${output_folder} && cp -a conf/{cumulis3.conf.dev,cumulis.conf.dev,cumulis.conf.test,cumulis.conf.stage,cumulis.conf.prod,cumulis.conf.local,jwt_key.priv,jwt_key.pub,log4go.xml,cumulis_fe_log.xml,cumulis_fe3_log.xml,cumulis_ll3_log.xml,cumulis_cp3_log.xml,root_ca,certificates} /tmp/$${output_folder}/conf/ && tar -jcvf /tmp/empowerthings-$${version}.tar.bz2 -C /tmp empowerthings-$${version} && mv /tmp/empowerthings-$${version}.tar.bz2 . && rm -Rf /tmp/empowerthings-$${version}

docker: ${VERSION_DOCKER}
	@sh -c 'tiller_json=`cat bom.json` tiller -b . –n'
	docker build . -t empowerthings:${GITREF}

ci-container: ${VERSION_DOCKER}
	@sh -c 'tiller_json=`cat bom.json` tiller -b . –n'

doc: bin/gen_doc
	sh -c './bin/gen_doc'
	sh -c 'raml2html kaicloud.raml > kaicloud.html'


clean:
	cd cumulis_dl3 && make clean
	@echo "Deleting generated binary files ..."; for binary in ${CLOUD_TARGETS} ${TEST_TARGETS} ${TOOL_TARGETS} utils/kaicloud_aat.go; do if [ -f "$${binary}" ]; then rm -f $${binary} && echo $${binary}; fi; done
	@echo "Deleting generated version files ..."; for version_dir in cumulis_ll3/version cumulis_fe3/version cumulis_fe/version cumulis_cp3/version utils/version; do if [ -d "$${version_dir}" ]; then rm -Rf $${version_dir} && echo $${version_dir}; fi; done
	@echo "Deleting generated bom.json file ..." && rm -f bom.json
	@echo "Deleting emacs backup files ..."; find . -type f -name \*~ -exec rm {} \; -print
	@if [ -d utils/kaicloud_aat ]; then echo "Deleting utils/kaicloud_aat ..." && rm -Rf utils/kaicloud_aat; fi
	@if [ -f bin/kaicloud_aat ]; then echo "Deleting bin/kaicloud_aat ..." && rm -f bin/kaicloud_aat; fi
	@echo "Deleting log files ..."; find . -maxdepth 1 -type f \( -name \*.log.\* -o -name \*.log \) -exec rm {} \; -print
	@echo "Deleting Version information ..."; if [ -d version ]; then rm -Rf version && echo version; fi


clear_cache:
	@echo "Deleting local caches ..."; for cache in ~/go/pkg/mod/cache/download/git.kaiostech.com/cloud/common ~/go/pkg/mod/cache/download/git.kaiostech.com/cloud/thirdparty ~/go/pkg/mod/git.kaiostech.com/cloud ; do if [ -d "$${cache}" ]; then find $${cache} -type f -exec chmod 644 {} \; -print ; find $${cache} -type d -exec chmod 755 {} \; -print ; rm -Rf $${cache} && echo $${cache}; fi; done


```


### 2.12 Complete cumulis repo creation  

```
cd ${BASE_DIR}
cd empowerthings.tosplit 

# Since we want to add bin into git, we have to remove the .gitignore 
# file which actually exclude bin folder. 
rm -f .gitignore

# Should have been already done in previous step but just to make sure! 
rm -Rf .git

git init 

go mod init git.kaiostech.com/cloud/cumulis

# Generate go.sum file

make 

# The compilation should succeed and a go.sum file should have been created.  

git add .gitattributes  .version .gitlab-ci.yml  Makefile README.md RELEASE.txt  bin common.yaml conf cumulis_cp3 cumulis_dl3 cumulis_fe cumulis_fe3 cumulis_ll3 data docs go.mod go.sum set_env.sh templates testing utils

```

* Re-create .gitignore with the new below content:  

```
/bin/
/out/
*.log
*.log.[0-9]*
\#*
token.txt
utils/bin
fxpush/bin
fxpush/pkg
bom.json
Dockerfile
cumulis_cp3/bin
cumulis_cp3/version/
cumulis_fe/bin
cumulis_fe/version/
cumulis_ll/bin
cumulis_ll/version/
cumulis_dl/target
cumulis_fe.out
cumulis_ll.out
run_cumulisdl.out
conf/cumulis.conf
cumulis_fe3/bin
cumulis_fe3/version/
cumulis_ll3/bin
cumulis_ll3/version/
cumulis_dl3/target
cumulis_fe3.out
cumulis_ll3.out
utils/version/
conf/cumulis3.conf
pkg/
.vscode
.idea
*.iml
*.raml
*.html
*.out
*~
start*.pid
empowerthings-*.tar.bz2
push-*tar.bz2
lastIp.txt
utils/src/empowerthings.com/utils/fxpush_client_w3c/bin/
utils/src/empowerthings.com/utils/fxpush_client_w3c/fxpush_client_w3c/bin/
utils/src/empowerthings.com/utils/fxpush_client_w3c/fxpush_client_w3c/pkg/
utils/src/empowerthings.com/utils/fxpush_client_w3c/fxpush_server_w3c/bin/
utils/src/empowerthings.com/utils/fxpush_client_w3c/fxpush_server_w3c/pkg/
*.DS_Store
cumulis_dl/pom.xml
cumulis_dl/src/main/java/com/empowerthings/version/
cumulis_dl3/pom.xml
cumulis_dl3/src/main/java/com/empowerthings/version/
bom.json
node_modules
package-lock.json
utils/kaicloud_aat/
```

* Add .gitignore into the commit   

```bash 
git add .gitignore 
```

* Complete  

```bash
git commit -m 'cloud:cumulis: initial commit of v1.0.0' 

git tag v1.0.0

git remote add origin git@git.kaiostech.com:cloud/cumulis.git

git push --tags origin master
```

You should now be able to clone cumulis repository and build it. The dependencies should be downloaded automatically.   

```bash
git clone git@git.kaiostech.com:cloud/cumulis.git 
make 
make aat
make doc
```   

## 3. Splitting cumulis to its own micro-service  

### 3.1 Overview  

This section describes what each owner of a service will need to do in order to further split the 'cumulis' repository obtained in the previous section into its own independent micro service repository.   

Each micro-service will be composed of FE,FE3/LL3/DL3 or FE,FE3/LL3+ (where LL3+ is the merge of former LL3 and DL3).  

Each micro-service will be located in its own independent repository.  

Look at [API-identification-0.126.22.xlsx](https://kaios-my.sharepoint.com/:x:/g/personal/raffi_semerciyan_kaiostech_com/EVkfF3tNAHhBhWqRsmiSq0cBpgopEC-2gRBH8KIFXpyjAA?e=YbIQci) for details about how the API is going to be split. The micro service name appears in column D and the proposed repository name is found into column H. The proposed owner of the split is found in column E.   

Each micro-service is going to have its own /debug and /healthcheck API embedded in order to allow profiling and monitoring each single binary.  

Each micro-service will generate its own API documentation.  

Also to avoid clash for TCP port usage and make life easier for deployment, each micro-service will need to define its default configuration so that if no any configuration is provided, all the services may be started on the same machine without clashing (in particular: the TCP port to use to listen for FE and the NATS subject to use) and be functionally working. This may also help in the dockerization that should also logically follow.  


As example, this document will describe how to split the /car and /pets samples into their own micro-services.  

### 3.2 Car Sample  

#### 3.2.1 Preparation    

```bash
cd ${BASE_DIR}

# Cloning the base 'cumulis' repository.
git clone git@git.kaiostech.com:cloud/cumulis.git cumulis.tosplit 

mkdir kc_sample_car 

# For the kc_common dependency to be found locally, follow these steps:
git clone: git@git.kaiostech.com:cloud/kc_common_java.git
cd kc_common_java
make
cd ..
cp kc_common_java/bin/kc_common-1.0.0.jar cumulis.tosplit/cumulis_dl3/src/main/resources/jars/

```

#### 3.2.2 Core Move

```bash
cd ${BASE_DIR}

mv cumulis.tosplit/README.md cumulis.tosplit/bin cumulis.tosplit/conf kc_sample_car

mv cumulis.tosplit/cumulis_fe3 kc_sample_car/kc_sample_car_fe3
mv cumulis.tosplit/cumulis_ll3 kc_sample_car/kc_sample_car_ll3
mv cumulis.tosplit/cumulis_dl3 kc_sample_car/kc_sample_car_dl3
rm -rf kc_sample_car/kc_sample_car_dl3/src/main/java/com/empowerthings/cerrors
rm -rf kc_sample_car/kc_sample_car_dl3/src/main/java/com/empowerthings/config
rm -rf kc_sample_car/kc_sample_car_dl3/src/main/java/com/empowerthings/db/codec
rm -rf kc_sample_car/kc_sample_car_dl3/src/main/java/com/empowerthings/db/keysplitter
rm -rf kc_sample_car/kc_sample_car_dl3/src/main/java/com/empowerthings/db/nosql
rm -rf kc_sample_car/kc_sample_car_dl3/src/main/java/com/empowerthings/fs
rm -rf kc_sample_car/kc_sample_car_dl3/src/main/java/com/empowerthings/model
rm -rf kc_sample_car/kc_sample_car_dl3/src/main/java/com/empowerthings/mq
rm -rf kc_sample_car/kc_sample_car_dl3/src/main/java/com/empowerthings/security
rm -rf kc_sample_car/kc_sample_car_dl3/src/main/java/com/empowerthings/test
rm -rf kc_sample_car/kc_sample_car_dl3/src/main/java/com/empowerthings/utils

# Some people may also need to copy cumulis_fe if their API also contain the old v2.0 API
# mv cumulis.tosplit/cumulis_fe kc_sample_car/kc_sample_car_fe

mkdir kc_sample_car/utils
mv cumulis.tosplit/utils/gen_doc kc_sample_car/utils
 
cd kc_sample_car

find . -type f -name \*.go  -exec sed -i 's/"git.kaiostech.com\/cloud\/cumulis\/cumulis/"git.kaiostech.com\/cloud\/kc_sample_car\/kc_sample_car/g' {} \;

find . -type f -name \*.go  -exec sed -i 's/cumulis\/cumulis_fe3\/router/kc_sample_car\/kc_sample_car_fe3\/router/g' {} \;


# Modify the gen_doc version import path
sed -i 's/cumulis/kc_sample_car/g' utils/gen_doc/gen_doc.go

echo 1.0.0 >.version

go mod init git.kaiostech.com/cloud/kc_sample_car


cd kc_sample_car_dl3

rm -Rf .project .classpath .settings conf data

sed -i 's/com.empowerthings/com.kaiostech.git/g' pom.xml
sed -i 's/http:\/\/www.empowerthings.com/https:\/\/git.kaiostech.com/g' pom.xml
sed -i 's/cumulis_dl3/kc_sample_car_dl3/g' pom.xml

# Modify pom.xml: 
vi pom.xml

  1. update the version to v1.0.0 
  2. add new dependency:

        <!-- kaicloud commons objects with models and other dependencies -->
        <dependency>
            <groupId>com.kaiostech</groupId>
            <artifactId>kc_common</artifactId>
            <version>1.0.0</version>
        </dependency>

# For the kc_common dependency to be found locally, follow these steps:
#  1. git clone or fork then clone: git@git.kaiostech.com:cloud/kc_common_java.git
#  2. make the project with: make

mv src/main/java/com/empowerthings src/main/java/com/kaiostech

# Correcting all the import path
find . -type f -name \*.java -exec sed -i 's/com.empowerthings/com.kaiostech/g' {} \;
find . -type f -name \*.java -exec sed -i 's/cumulis_dl3/kc_sample_car_dl3/g' {} \;

# Correcting comments refering to empowerthings
find . -type f -name \*.java -exec sed -i 's/empowerthings.com/kaiostech.com/g' {} \;

# Modifying the gen_version_java.sh
cd .. 
sed -i 's/com.empowerthings/com.kaiostech/g' bin/gen_version_java.sh
sed -i 's/empowerthings/kaiostech/g' bin/gen_version_java.sh
sed -i 's/empowerthings/kaiostech/g' kc_sample_car_dl3/Makefile
sed -i 's/cumulis_dl3/kc_sample_car_dl3/g' kc_sample_car_dl3/Makefile

# Modify the directory structure accordingly to the new domain name
mv kc_sample_car_dl3/src/test/java/com/empowerthings kc_sample_car_dl3/src/test/java/com/kaiostech

mv kc_sample_car_dl3/src/main/java/com/kaiostech/cumulis_dl3 kc_sample_car_dl3/src/main/java/com/kaiostech/kc_sample_car_dl3

mv kc_sample_car_dl3/src/test/java/com/kaiostech/cumulis_dl3 kc_sample_car_dl3/src/test/java/com/kaiostech/kc_sample_car_dl3


# Update the starter script for DL3
mv kc_sample_car_dl3/src/main/resources/scripts/run_cumulisdl3.sh kc_sample_car_dl3/src/main/resources/scripts/run_kc_sample_car_dl3.sh
sed -i 's/cumulis_dl3/kc_sample_car_dl3/g' kc_sample_car_dl3/src/main/resources/scripts/run_kc_sample_car_dl3.sh
sed -i 's/cumulis_dl3/kc_sample_car_dl3/g' kc_sample_car_dl3/src/main/resources/scripts/run3.sh
sed -i 's/empowerthings/kaiostech/g' kc_sample_car_dl3/src/main/resources/scripts/run_kc_sample_car_dl3.sh


# Update the top start/stop scripts
sed -i 's/cumulisdl3/kc_sample_car_dl3/g' bin/start_service.sh
sed -i 's/cumulis_/kc_sample_car_/g' bin/start_service.sh
sed -i 's/cumulis_/kc_sample_car_/g' bin/stop_service.sh
sed -i 's/cumulis_/kc_sample_car_/g' bin/service_functions.sh


# NOTE: Below is NOT a typo, we really need to replace 'cumulis3' 
sed -i 's/cumulis3/kc_sample_car_dl3/g' bin/stop_service.sh

sed -i 's/cumulis3.conf/kc_sample_car.conf/g' bin/start_service.sh

# Clean configuration directory  
# (This is a good opportunity to clean all the stuff we created and don't use for the past years ...)
rm -Rf conf/push_config.toml.* conf/kai* conf/test conf/server.* conf/project*  conf/autopush_* conf/certificates/ conf/claims_example.json conf/cumulis_cp3_log.xml conf/cumulis_ll_log.xml conf/cumulis_fe_log.xml conf/cumulis_test_log.xml conf/fxpush_log.xml conf/log4go.xml conf/l10n/ conf/otp_message/ conf/root_ca* conf/cumulis.*


# Rename the configuration file accordingly to your microservice name
mv conf/cumulis_fe3_log.xml conf/kc_sample_car_fe3_log.xml
sed -i 's/cumulis_fe3/kc_sample_car_fe3/g' conf/kc_sample_car_fe3_log.xml

mv conf/cumulis_ll3_log.xml conf/kc_sample_car_ll3_log.xml
sed -i 's/cumulis_ll3/kc_sample_car_ll3/g' conf/kc_sample_car_ll3_log.xml

# Keeping some configuration files for reference
mv conf/cumulis3.conf.local conf/kc_sample_car.conf.local
mv conf/cumulis3.conf.k5-na2 conf/kc_sample_car.conf.k5
mv conf/cumulis3.conf.dev conf/kc_sample_car.conf.dev

# and removing the rest ... 
rm -f conf/cumulis3.*
rm -f conf/url_escape_seq.sed 

# Updating the Java configuration file for DL: 
sed -i 's/cumulis_dl3/kc_sample_car_dl3/g' kc_sample_car_dl3/src/main/resources/conf/log4j2.xml

# Updating some key file names
mv kc_sample_car_fe3/cumulis_fe.go kc_sample_car_fe3/kc_sample_car_fe3.go
sed -i 's/cumulis_fe3/kc_sample_car_fe3/g' kc_sample_car_fe3/kc_sample_car_fe3.go
sed -i 's/cumulis/kc_sample_car/g' kc_sample_car_fe3/kc_sample_car_fe3.go

mv kc_sample_car_ll3/cumulis_ll.go kc_sample_car_ll3/kc_sample_car_ll3.go
sed -i 's/cumulis_ll3/kc_sample_car_ll3/g' kc_sample_car_ll3/kc_sample_car_ll3.go
sed -i 's/cumulis/kc_sample_car/g' kc_sample_car_ll3/kc_sample_car_ll3.go

# Creating RELEASE.txt. Adjust to your own need. 
echo "2020/02/05 15:00 Raffi v1.0.0" >RELEASE.txt
echo "  * Bug 64844 - Implement Micro Services for kc_sample_car. r=Raffi'" >>RELEASE.txt
echo  >>RELEASE.txt
```


#### 3.2.3 Makefile  

Create the top makefile with the following content:  

```
GOPATH:=$(shell pwd)
MICROSERVICE:=kc_sample_car
GO:=go
GOFLAGS:=-v -p 1

CLOUD_TARGETS:=bin/${MICROSERVICE}_ll3 bin/${MICROSERVICE}_fe3

VERSION_DOCKER:=$(shell echo -e "{\n\"${MICROSERVICE}\" : {\n \"version\" : \"$$(cat .version)\",\n  \"tag\":\""$$(cat .version)"\"\n}\n}" > bom.json)
GITREF:=$(shell if [ -d .git ]; then git describe --tags --abbrev=9; else echo "none"; fi)

default: ${MICROSERVICE}_dl3 ${CLOUD_TARGETS} 

.PHONY: ${MICROSERVICE}_dl3 ${MICROSERVICE}_ll3 ${MICROSERVICE}_fe3 utils

all: clean default

${MICROSERVICE}_fe3: bin/${MICROSERVICE}_fe3

${MICROSERVICE}_ll3: bin/${MICROSERVICE}_ll3

${MICROSERVICE}_dl3:
	sh -c 'cd ${MICROSERVICE}_dl3; make'

${MICROSERVICE}_ll3/version/version.go: .version
	sh -c 'mkdir ${MICROSERVICE}_ll3/version && ./bin/gen_version_go.sh .version >$@'

${MICROSERVICE}_fe3/version/version.go: .version
	sh -c 'mkdir ${MICROSERVICE}_fe3/version && ./bin/gen_version_go.sh .version >$@'

bin/${MICROSERVICE}_ll3: ${MICROSERVICE}_ll3/version/version.go
	@echo "========== Compiling $@ =========="
	sh -c '$(GO) build $(GOFLAGS) -o $@ git.kaiostech.com/cloud/${MICROSERVICE}/${MICROSERVICE}_ll3'

bin/${MICROSERVICE}_fe3: ${MICROSERVICE}_fe3/version/version.go
	@echo "========== Compiling $@ =========="
	sh -c '$(GO) build $(GOFLAGS) -o $@ git.kaiostech.com/cloud/${MICROSERVICE}/${MICROSERVICE}_fe3'

utils/version/version.go:
	sh -c 'mkdir utils/version && ./bin/gen_version_go.sh .version >$@'

bin/gen_doc: utils/version/version.go
	@echo "========== Compiling $@ =========="
	@sh -c 'binary_name=`basename $@`;	echo $(GO) build $(GOFLAGS) -o $@ git.kaiostech.com/cloud/${MICROSERVICE}/utils/$${binary_name} && $(GO) build $(GOFLAGS) -o $@ git.kaiostech.com/cloud/${MICROSERVICE}/utils/$${binary_name}'


deploy: clean ${MICROSERVICE}_dl3 ${CLOUD_TARGETS} 
	version=`cat .version`; output_folder=${MICROSERVICE}-$${version}; mkdir -p /tmp/$${output_folder}/bin && cp -a bin/{${MICROSERVICE}_fe3,${MICROSERVICE}_ll3,run_${MICROSERVICE}_dl3.sh,run3.sh,service_functions.sh,start_service.sh,stop_service.sh,${MICROSERVICE}_dl3-$${version}.jar,functions.sh,jars,conf} /tmp/$${output_folder}/bin/ && mkdir -p /tmp/$${output_folder}/conf/ && cp -a RELEASE.txt /tmp/$${output_folder} && cp -a conf/{${MICROSERVICE}.conf.dev,${MICROSERVICE}.conf.local,${MICROSERVICE}.conf.k5,jwt_key.priv,jwt_key.pub,${MICROSERVICE}_fe3_log.xml,${MICROSERVICE}_ll3_log.xml} /tmp/$${output_folder}/conf/ && tar -jcvf /tmp/${MICROSERVICE}-$${version}.tar.bz2 -C /tmp ${MICROSERVICE}-$${version} && mv /tmp/${MICROSERVICE}-$${version}.tar.bz2 . && rm -Rf /tmp/${MICROSERVICE}-$${version}

docker: ${VERSION_DOCKER}
	@sh -c 'tiller_json=`cat bom.json` tiller -b . –n'
	docker build . -t ${MICROSERVICE}:${GITREF}

ci-container: ${VERSION_DOCKER}
	@sh -c 'tiller_json=`cat bom.json` tiller -b . –n'

doc: bin/gen_doc
	sh -c './bin/gen_doc'
	sh -c 'raml2html kaicloud.raml > ${MICROSERVICE}.html'

test:
	@echo "Testing ${MICROSERVICE}_fe3 ..." && find ${MICROSERVICE}_fe3 -type d -exec go test git.kaiostech.com/cloud/${MICROSERVICE}/{} \;
	@echo "Testing ${MICROSERVICE}_ll3 ..." && find ${MICROSERVICE}_ll3 -type d -exec go test git.kaiostech.com/cloud/${MICROSERVICE}/{} \;
	@echo "Testing ${MICROSERVICE}_dl3 ..." && cd ${MICROSERVICE}_dl3 && make test


clean:
	cd ${MICROSERVICE}_dl3 && make clean
	@echo "Deleting generated binary files ..."; for binary in ${CLOUD_TARGETS} ${TOOL_TARGETS} ; do if [ -f "$${binary}" ]; then rm -f $${binary} && echo $${binary}; fi; done
	@echo "Deleting generated version files ..."; for version_dir in ${MICROSERVICE}_ll3/version ${MICROSERVICE}_fe3/version utils/version; do if [ -d "$${version_dir}" ]; then rm -Rf $${version_dir} && echo $${version_dir}; fi; done
	@echo "Deleting generated bom.json file ..." && rm -f bom.json
	@echo "Deleting emacs backup files ..."; find . -type f -name \*~ -exec rm {} \; -print
	@echo "Deleting log files ..."; find . -maxdepth 1 -type f \( -name \*.log.\* -o -name \*.log \) -exec rm {} \; -print
	@echo "Deleting Version information ..."; if [ -d version ]; then rm -Rf version && echo version; fi


clear_cache:
	@echo "Deleting local caches ..."; for cache in ~/go/pkg/mod/cache/download/git.kaiostech.com/cloud/common ~/go/pkg/mod/cache/download/git.kaiostech.com/cloud/thirdparty ~/go/pkg/mod/git.kaiostech.com/cloud ; do if [ -d "$${cache}" ]; then find $${cache} -type f -exec chmod 644 {} \; -print ; find $${cache} -type d -exec chmod 755 {} \; -print ; rm -Rf $${cache} && echo $${cache}; fi; done
```

At this point, you should be able to compile and obtain executables.  

```bash
make
```

should generate: 

```
bin/kc_sample_car_dl3-1.0.0.jar
bin/kc_sample_car_fe3
bin/kc_sample_car_ll3
bin/run_kc_sample_car_dl3.sh
bin/jars
bin/conf
```

and they should work:  

*NOTE*: Ignore the weird Build ID value because git repository is not setup yet.   
 
```bash
raffi@k-sd-raffi-001 ~/work/dev/micro-services/kc_sample_car > ./bin/kc_sample_car_fe3 --version
        Version: 1.0.0
       Build ID: -20200205094916
     Build Date: Wed Feb  5 09:49:16 PST 2020
        Builder: raffi
     Build Host: k-sd-raffi-001
 Kernel Version: Linux k-sd-raffi-001 3.10.0-1062.9.1.el7.x86_64 #1 SMP Fri Dec 6 15:49:49 UTC 2019 x86_64 x86_64 x86_64 GNU/Linux
 Kernel Release: CentOS Linux release 7.7.1908 (Core)
     Go Version: 1.12.2

raffi@k-sd-raffi-001 ~/work/dev/micro-services/kc_sample_car > 
raffi@k-sd-raffi-001 ~/work/dev/micro-services/kc_sample_car > ./bin/kc_sample_car_ll3 --version
        Version: 1.0.0
       Build ID: -20200205094914
     Build Date: Wed Feb  5 09:49:14 PST 2020
        Builder: raffi
     Build Host: k-sd-raffi-001
 Kernel Version: Linux k-sd-raffi-001 3.10.0-1062.9.1.el7.x86_64 #1 SMP Fri Dec 6 15:49:49 UTC 2019 x86_64 x86_64 x86_64 GNU/Linux
 Kernel Release: CentOS Linux release 7.7.1908 (Core)
     Go Version: 1.12.2

raffi@k-sd-raffi-001 ~/work/dev/micro-services/kc_sample_car > 
raffi@k-sd-raffi-001 ~/work/dev/micro-services/kc_sample_car > ./bin/run3.sh com.kaiostech.kc_sample_car_dl3.CumulisDL --version
[WARNING] JAVA_HOME environment variable not defined.
ERROR StatusLogger No Log4j 2 configuration file found. Using default configuration (logging only errors to the console), or user programmatically provided configurations. Set system property 'log4j2.debug' to show Log4j 2 internal initialization logging. See https://logging.apache.org/log4j/2.x/manual/configuration.html for instructions on how to configure Log4j 2
        Version: 1.0.0
       Build ID: -20200205095316
     Build Date: Wed Feb  5 09:53:16 PST 2020
        Builder: raffi
     Build Host: k-sd-raffi-001
 Kernel Version: Linux k-sd-raffi-001 3.10.0-1062.9.1.el7.x86_64 #1 SMP Fri Dec 6 15:49:49 UTC 2019 x86_64 x86_64 x86_64 GNU/Linux
 Kernel Release: CentOS Linux release 7.7.1908 (Core)

raffi@k-sd-raffi-001 ~/work/dev/micro-services/kc_sample_car > 

```

when executing  

```bash
make test
```

all the unitary tests are going to be generated on all layers. 

When executing   

```bash
make deploy
```

an archive containing the micro-service binaries is created and used for deployment.  

and finally when executing  

```bash
make clean
```

these binaries/generated files should disappear except the archive that needs to be deleted manually.   


#### 3.2.3 Clean FE3 Layer   

This section will describe how to clean the FE3 layer to only keep the micro-services API. It mainly consist at deleting things.  

Refer to the API excel file and what API should be found into the micro services.  

In this case, I need to keep the /cars API found into reg_samples.go.   
I will have to manually delete the /pets API that are found in the same reg_samples.go file.  

* **Clean the router directory**  
 
Go into the 'router' folder of the micro-service and delete all the registered API that are not required.   

*NOTE*: Do keep the healthcheck and debug API for profiling.   

```bash
cd kc_sample_car_fe3/router

# Keep common as it contains the T_Route definition 
# Keep init.go as it contains the initialization code.  
# Keep router.go as it contains some useful functions to manage the routes.  
# Keep reg_centreon.go as it contains the monitoring API 

# Saving reg_samples.go and the init.go files into /tmp
mkdir .save
mv init.go router.go reg_centreon.go reg_profiling.go reg_samples.go .save

# Deleting all the *.go files and unnecessary folders.
# BEWARE: You might need to adapt to your own situation depending on the micro-services you are working on.   
rm -Rf *.go core_v1_0 oauth2_v1_0 
# Recovering the saved file
mv .save/* .
rm -Rf .save

# Manually editing the reg_samples.go file in order to remove the API about /pets 
# Of course, you have to adjust to your own case.
vi reg_samples.go

# Manually editing the init.go to remove any initialization of non target micro-service.
# Just keep the Centreon, and API related to your own micro-service.
# You may also need to keep the CORS API
# You may need to remove l4g if it is not used at all 
vi init.go 

```

Here is an example of what init.go looks like for kc_sample_car micro-service:  
```go
package router

import (
	"git.kaiostech.com/cloud/common/config"
	"git.kaiostech.com/cloud/kc_sample_car/kc_sample_car_fe3/router/common"

        // You may need the below import in some of the cases. 
	// l4g "git.kaiostech.com/cloud/thirdparty/code.google.com/p/log4go"
	// "git.kaiostech.com/cloud/common/utils/handlers_common"
)

var routes common.T_Routes

var (
	DEFAULT_EP []string
	LBS_EP	   []string
	FXPUSH_EP  []string
	STORAGE_EP []string
)

func Init() {

	DEFAULT_EP = config.GetFEConfig().FrontLayer.DefaultEP
	LBS_EP = config.GetFEConfig().FrontLayer.LBSEP
	FXPUSH_EP = config.GetFEConfig().FrontLayer.PushEP
	STORAGE_EP = config.GetFEConfig().FrontLayer.StorageEP


	// CAR SAMPLE
	// Do not forget to call your route initialization function in order to
	// register your own routes.
	init_samples()

        // This is required for your micro-service monitoring.
	init_centreon()

        // This is required for your micro-service profiling. 
	init_profiling()
}

```

* **Clean the handlers directory**  

Once the routes have been cleaned, you have to do the same with the handlers. Just get ride of all the handlers that are not related to the current micro-services. 

```bash
# Assuming you are at the top folder of your micro-service. Adapt to your own case. 
cd kc_sample_car_fe3/handlers

rm -Rf # whatever is not needed and just keep what you need
# Be aware that Healthcheck, Centreon and Profiling handlers are NOT found here. 

```

* **Clean kc_sample_car_fe3.go from any reference to other API initialization**  

Edit kc_sample_car_fe3.go and remove any imports that are no more required.   

This step might be complex so below are some guidelines.   

In the Init function, keep:  
- health_check.Init
- the everything about configuration file reading  
- the mq.Init  
- handlers_common.Init  
- redisdb.Init  
- session.Init  
- credkey.Init  
- nonce.Init  
- ratelimit.Init  
- jwttoken.Init  
- token_blacklist.Init  
- redislock.Init   
- router.Init (of course!)   
- hawk.Init  

Then consider keeping all the Init functions required for your micro service only. Some micro-services don't have Init function and some others have. It is not mandatory and depends on the way the micro-service is initialized and how it accesses/uses the configuration object.    

Finally remove any other Init calls not related to your micro service.   

Then try to compile and see what are the non-required import and remove them until FE3 is compiling successfully.  


#### 3.2.4 Clean LL3 Layer   

This is the continuation of the previous section but in the LL3 layer.

* Delete all non micro-service related actions.   

```bash
cd kc_sample_car_ll3/actions

# Delete what is not required and keep what is required. 
rm -Rf ... 

``` 

Follow below guideline:  
- keep automata.go  
- keep the files and directories related to your micro-service. 


* Update automata.go 

```bash
# Remove any reference to non micro-service related actions
vi automata.go 
```

* delete 'data' if you are using DL3   

Since we are in a micro-service using FE3/LL3/DL3 architecture, there is no Cassandra database required in this layer. We can safely remove.   

```bash
cd kc_sample_car_ll3
rm -Rf data
```

* Update kc_sample_car_ll3/kc_sample_car_ll3.go   

Edit kc_sample_car_ll3.go and remove any reference to a non micro-service related action.   

This step might be complex so below are some guidelines.   

In the Init function, keep:  
- health_check.Init
- the everything about configuration file reading  
- common.Init  
- automata
- the mq.Init  
- redisdb.Init  
- session.Init  
- credkey.Init  
- nonce.Init  
- ratelimit.Init  
- jwttoken.Init  
- token_blacklist.Init  
- hawk.Init  

There is a service_action that is referenced by health_check in this file, it can be deleted. Also the health_check_callback function can be set to empty body as it doesn't collect much at current time.   

Then consider keeping all the Init functions required for your micro service only. Some micro-services don't have Init function and some others have. It is not mandatory and depends on the way the micro-service is initialized and how it accesses/uses the configuration object.    

Finally remove any other Init calls not related to your micro service.   

Then try to compile and see what are the non-required import and remove them until LL3 is compiling successfully.  


#### 3.2.5 Clearn DL3 Layer   

This is the continuation of the previous section but in the DL3 layer.

* Delete all non micro-service related actions.   

```bash
cd kc_sample_car_dl3/src/main/java/com/kaiostech/kc_sample_car_dl3/actions

# Delete what is not required and keep what is required. 
# Keep:
#    IAction.java
#    IAutomataLine.java
rm -Rf ... 
```

* Delete any reference to non micro-service related initialization and import in Automata.java  

```bash
# Remove any reference to non micro-service related intialization and import
vi kc_sample_car_dl3/src/main/java/com/kaiostech/kc_sample_car_dl3/Automata.java
```

* Delete any reference to non micro-service related Database class  

```bash
cd kc_sample_car_dl3/src/main/java/com/kaiostech/db

# Delete what is not required and keep what is required.
# Do keep:  codec, nosql and keysplitter 
rm -Rf ... 
```

* Delete any reference to non micro-service related model definition  


```bash
cd kc_sample_car_dl3/src/main/java/com/kaiostech/model

# Delete what is not required and keep what is required.
# Keep core/DataPermission.java core/DataPermissionType.java core/JWT.go core/PermissionType.java
rm -Rf ... 
```

* Delete any reference to non micro-service related JSON adaptors  

```bash
cd kc_sample_car_dl3/src/main/java/com/kaiostech/mq/codec/adapter/json

# Delete what is not required. 
# Do keep:  
#     ByteArrayToBase64TypeAdapter.java, 
#     ByteBufferAdapter.java,
#     ByteBufferInstanceCreator.java,
#     InstantTypeAdapter.java,
#     MQContentAdapter.java,
#     MQMsgEncodingAdapter.java,
#     MQMsgTypeAdapter.java,
#     MQRequestScopeAdapter.java,
#     MQRequestTypeAdapter.java
#     PermissionTypeAdapter.java

rm -Rf ... 
```

* Correct CassandraDB.java 

```bash
cd kc_sample_car_dl3/src/main/java/com/kaiostech/db/nosql/cassandra

vi CassandraDB.java

# In the connect method, delete any registration of types not related to micro-service
```


* Correct JsonMQCodec.java

```bash
vi kc_sample_car_dl3/src/main/java/com/kaiostech/mq/codec/JsonMQCodec.java

# delete import of non required types 
# delete registration of adapters of non required types
# Do Keep a minimum of (+ other related to your own micro-service): 
#        _gson_builder.registerTypeAdapter(MQRequestType.class, new MQRequestTypeAdapter());
#        _gson_builder.registerTypeAdapter(MQRequestScope.class, new MQRequestScopeAdapter());
#        _gson_builder.registerTypeAdapter(MQMsgType.class, new MQMsgTypeAdapter());
#        _gson_builder.registerTypeAdapter(MQContent.class, new MQContentAdapter());
#        _gson_builder.registerTypeAdapter(MQMsgEncoding.class, new MQMsgEncodingAdapter());
#        _gson_builder.registerTypeAdapter(PermissionType.class, new PermissionTypeAdapter());
#        _gson_builder.registerTypeHierarchyAdapter(byte[].class, new ByteArrayToBase64TypeAdapter());
#        _gson_builder.registerTypeAdapter(ByteBuffer.class, new ByteBufferAdapter());
#        _gson_builder.registerTypeAdapter(Instant.class, new InstantTypeAdapter());
# 
```

* Delete all the test samples (to avoid compilation errors)  

```bash
cd kc_sample_car_dl3/src/main/java/com/kaiostech/
rm -Rf test

```

* Delete all the unitary test files   

```bash
# Print all the unitary test files. 
find kc_sample_car_dl3/src/test/java/com/kaiostech/ -name \*Test.java

# Identify those which are not part of your micro-service and delete them
rm -f ... 
```

#### 3.2.6 Verify   
  
Here you just need to verify that everything can be compiled and can be generated.   

```bash
make clean
make
ll bin
make test
make deploy
ll 
make clean
rm *.tar.bz2
```

#### 3.2.6 Create the Git repository    

* Reinitialize the go.mod and go.sum files   

```bash
rm go.* 

go mod init git.kaiostech.com/cloud/kc_sample_car

make

make clean
```

* The file go.mod should have the following content:   

```
module git.kaiostech.com/cloud/kc_sample_car

go 1.12

require (
	git.kaiostech.com/cloud/common v1.0.0
	git.kaiostech.com/cloud/thirdparty v1.0.0
)
```

If other dependencies are found, then you may want to double check and correct to prevent this from happening.   


* Initialize the git repository   

```bash
# Make sure any temporary or generated files are deleted.
make clean

git init 

git add .version Makefile README.md RELEASE.txt bin/ conf/ go.mod go.sum kc_sample_car_dl3/ kc_sample_car_fe3/ kc_sample_car_ll3/ utils/
```

* Create a .gitignore file   

with the below content: 

```
kc_sample_car_fe3/version/
kc_sample_car_ll3/version/
kc_sample_car_dl3/target
kc_sample_car_dl3/pom.xml
kc_sample_car_dl3/src/main/java/com/kaiostech/version/
kc_sample_car-*.tar.bz2
conf/kc_sample_car.conf
utils/version/
/bin/
/out/
*.log
*.log.[0-9]*
\#*
token.txt
bom.json
Dockerfile
*.out
.vscode
.idea
*.iml
*.raml
*.html
*.out
*~
start*.pid
lastIp.txt
*.DS_Store
bom.json
node_modules
package-lock.json
```

* Commit and publish   

```bash
git add .gitignore

git commit -m 'Bug 64844 - Implement Micro Services for kc_sample_car. Initial commit for v1.0.0. r=Raffi'

git tag v1.0.0

git remote add origin git@git.kaiostech.com:cloud/kc_sample_car.git

git push --tags origin master  
```

* This new micro-service can be viewed at:  

 https://git.kaiostech.com/cloud/kc_sample_car  

#### 3.2.7 Start working on this new Git repository   

Follow our official development process:   
- Fork the newly created repository into your own private Git sandbox. 
- Check or create bug in Bugzilla.  
- Develop on a development branch.  
- Commit with well formatted commit comment.  
- Push to your private Git Sandbox and create Merge Request  
- Let a reviewer approve your changes.   
- Merge and Tag.   
- Rebase and Repeat! 


### 3.3 Pet Sample  



