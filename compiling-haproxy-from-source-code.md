
# 1. Install dependencies ....
```
wget https://centos7.iuscommunity.org/ius-release.rpm

rpm -Uvh ius-release.rpm

yum install lua53u lua53u-devel

yum install pcre.x86_64 pcre2.x86_64
```


# 2. Download the source code of HAProxy and compile

NOTE: We use PREFIX to specify the path where the tool is going to be finally installed.  

```
wget http://www.haproxy.org/download/1.7/src/haproxy-1.7.9.tar.gz

tar -zxf haproxy-1.7.9.tar.gz

cd haproxy-1.7.9/

make PREFIX=/data/tools/repository/haproxy-1.7.9  CFLAGS="-O2 -g -fno-strict-aliasing -Wdeclaration-after-statement -fwrapv" USE_LINUX_SPLICE=1 USE_LIBCRYPT=1 USE_LINUX_TPROXY=1 USE_CPU_AFFINITY=1 USE_ZLIB=1 USE_OPENSSL=1 USE_LUA=1 USE_PCRE=1 USE_PCRE_JIT=1 USE_TFO=1  CPU=generic TARGET=custom LUA_INC=/usr/include/lua-5.3 LUA_LIB_NAME=lua-5.3 USE_EPOLL=1 USE_POLL=1 USE_VSYSCALL=1 

make PREFIX=/data/tools/repository/haproxy-1.7.9  CFLAGS="-O2 -g -fno-strict-aliasing -Wdeclaration-after-statement -fwrapv" USE_LINUX_SPLICE=1 USE_LIBCRYPT=1 USE_LINUX_TPROXY=1 USE_CPU_AFFINITY=1 USE_ZLIB=1 USE_OPENSSL=1 USE_LUA=1 USE_PCRE=1 USE_PCRE_JIT=1 USE_TFO=1  CPU=generic TARGET=custom LUA_INC=/usr/include/lua-5.3 LUA_LIB_NAME=lua-5.3 USE_EPOLL=1 USE_POLL=1 USE_VSYSCALL=1  install

```
