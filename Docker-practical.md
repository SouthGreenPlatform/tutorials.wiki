
<a name="practical"></a>
##  Practical

ubuntu 16.03

###  Checking Client and Daemon version

Run

```ruby
root@ird-6-0:~# docker version
Client:
 Version:      17.04.0-ce
 API version:  1.28
 Go version:   go1.7.5
 Git commit:   4845c56
 Built:        Mon Apr  3 18:07:42 2017
 OS/Arch:      linux/amd64

Server:
 Version:      17.04.0-ce
 API version:  1.28 (minimum version 1.12)
 Go version:   go1.7.5
 Git commit:   4845c56
 Built:        Mon Apr  3 18:07:42 2017
 OS/Arch:      linux/amd64
 Experimental: false
```

###  Searching for images

docker search

```ruby
root@ird-6-0:~# docker search java
NAME                   DESCRIPTION                                     STARS     OFFICIAL   AUTOMATED
java                   Java is a concurrent, class-based, and obj...   1351      [OK]       
anapsix/alpine-java    Oracle Java 8 (and 7) with GLIBC 2.23 over...   203                  [OK]
isuper/java-oracle     This repository contains all java releases...   53                   [OK]
lwieske/java-8         Oracle Java 8 Container - Full + Slim - Ba...   33                   [OK]
nimmis/java-centos     This is docker images of CentOS 7 with dif...   25                   [OK]
ibmjava                Official IBM® SDK, Java™ Technology Editio...   24        [OK]       
nimmis/alpine-java     This is docker images of Alpine 3.5 with d...   10                   [OK]
nimmis/java            This is docker images of Ubuntu 14.04 LTS ...   10                   [OK]
1science/java          Java Docker images based on Alpine Linux        6                    [OK]
cardcorp/r-java        Minimal R environment with Java for hadoop...   6                    [OK]
andreluiznsilva/java   Docker images for java applications             4                    [OK]
blacklabelops/java     Oracle Java Base Images. Alpine and CentOS...   4                    [OK]
frekele/java           docker run --rm --name java frekele/java        4                    [OK]
tsuru/java             Image for the Java (OpenJDK) platform in t...   1                    [OK]
dwolla/java            Dwolla’s custom Java image                      1                    [OK]
beevelop/java          Personal Java image based on Ubuntu 15.10 ...   1                    [OK]
infotechsoft/java      Java on CentOS                                  0                    [OK]
konstruktoid/java      Java base image                                 0                    [OK]
instructure/java       A java base image based on instructure/core     0                    [OK]
synopsis/java          Docker image with Java                          0                    [OK]
anduin/java            Anduin Java base image                          0                    [OK]
vicamo/java                                                            0                    [OK]
bigtruedata/java       Base image for java applications                0                    [OK]
esycat/java            Oracle Java 8 on Ubuntu LTS                     0                    [OK]
axeclbr/java           Java on Alpinelinux in Docker.                  0                    [OK]
```

### Displays images installed locally

```ruby
root@ird-6-0:~# docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
```


### Pulling images

```ruby
root@ird-6-0:~# docker pull ubuntu / ubuntu:12.04
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
```

```ruby
root@ird-6-0:~# docker pull busybox
Using default tag: latest
latest: Pulling from library/busybox
7520415ce762: Pull complete 
Digest: sha256:32f093055929dbc23dec4d03e09dfe971f5973a9ca5cf059cbfb644c206aa83f
Status: Downloaded newer image for busybox:latest
root@ird-6-0:~# docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
busybox             latest              00f017a8c2a6        6 weeks ago         1.11MB
```

### Running and Managing containers

docker run [options] [image] [command] [args]

```ruby
#pull image si on l a pas (cli)
root@ird-6-0:~# docker run ubuntu:14.04 echo "Hello world"
Unable to find image 'ubuntu:14.04' locally
14.04: Pulling from library/ubuntu
8f229c550c2e: Pull complete 
8e1fb71e8df6: Pull complete 
f75a34586856: Pull complete 
8744e322b832: Pull complete 
d5165bfce78f: Pull complete 
Digest: sha256:edf05697d8ea17028a69726b4b450ad48da8b29884cd640fec950c904bfb50ce
Status: Downloaded newer image for ubuntu:14.04
Hello world
root@ird-6-0:~# 
```

```ruby
root@ird-6-0:~# docker run ubuntu:14.04 ps -ef
UID        PID  PPID  C STIME TTY          TIME CMD
root         1     0  0 10:44 ?        00:00:00 ps -ef
```

## Find your containes

* to list running containers
```ruby
root@ird-6-0:~# docker ps
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
````

* to list all containers 
```ruby
root@ird-6-0:~# docker ps -a
CONTAINER ID        IMAGE               COMMAND                CREATED              STATUS                          PORTS               NAMES
c7f596997107        ubuntu:14.04        "echo 'Hello world'"   About a minute ago   Exited (0) About a minute ago                       gracious_wozniak
8500fd529452        ubuntu:14.04        "ps -ef"               About a minute ago   Exited (0) About a minute ago                       wonderful_archimedes
2285688a10fd        ubuntu:14.04        "echo 'Hello world'"   2 minutes ago        Exited (0) 2 minutes ago                            unruffled_bose
root@ird-6-0:~# 
```

## Containers with input 

* to create a container with terminal
```ruby
root@ird-6-0:~# docker run -i -t ubuntu:latest bash
Unable to find image 'ubuntu:latest' locally
latest: Pulling from library/ubuntu
aafe6b5e13de: Pull complete 
0a2b43a72660: Pull complete 
18bdd1e546d2: Pull complete 
8198342c3e05: Pull complete 
f56970a44fd4: Pull complete 
Digest: sha256:f3a61450ae43896c4332bda5e78b453f4a93179045f20c8181043b26b5e79028
Status: Downloaded newer image for ubuntu:latest
root@b60639a139f1:/# touch test
root@b60639a139f1:/# ls
bin  boot  dev  etc  home  lib  lib64  media  mnt  opt  proc  root  run  sbin  srv  sys  test  tmp  usr  var
root@b60639a139f1:/# exit
exit
root@ird-6-0:~# docker run -i -t ubuntu:latest bash
root@46341dc98559:/# ls
bin  boot  dev  etc  home  lib  lib64  media  mnt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var
root@46341dc98559:/# exit
````

* to exit the terminal without 
> to quit the terminal and return to your host terminal : `exit`
> To exit the terminal without a shutdown, hit CTRL + P + Q together

### docker ps command
```ruby
root@ird-6-0:~# docker ps -a
CONTAINER ID        IMAGE               COMMAND                CREATED             STATUS                         PORTS               NAMES
d9fb65e39bbd        ubuntu:14.04        "echo 'Hello world'"   3 minutes ago       Exited (0) 3 minutes ago                           tender_shaw
3ab87f074a5e        ubuntu:latest       "bash"                 About an hour ago   Up About an hour                                   relaxed_banach
46341dc98559        ubuntu:latest       "bash"                 About an hour ago   Exited (0) About an hour ago                       amazing_franklin
b60639a139f1        ubuntu:latest       "bash"                 About an hour ago   Exited (0) About an hour ago                       frosty_darwin
c7f596997107        ubuntu:14.04        "echo 'Hello world'"   About an hour ago   Exited (0) About an hour ago                       gracious_wozniak
8500fd529452        ubuntu:14.04        "ps -ef"               About an hour ago   Exited (0) About an hour ago                       wonderful_archimedes
2285688a10fd        ubuntu:14.04        "echo 'Hello world'"   About an hour ago   Exited (0) About an hour ago                       unruffled_bose
```
```ruby
root@ird-6-0:~# docker ps -a --no-trunc
CONTAINER ID                                                       IMAGE               COMMAND                CREATED             STATUS                         PORTS               NAMES
d9fb65e39bbd6c26292cb282ca2f4366aba66d5f48b44e730bc31226553ece11   ubuntu:14.04        "echo 'Hello world'"   4 minutes ago       Exited (0) 4 minutes ago                           tender_shaw
3ab87f074a5e997a7ae521238c66cd377787f5e145a3e35aa9d5caa40fd3e45b   ubuntu:latest       "bash"                 About an hour ago   Up About an hour                                   relaxed_banach
46341dc98559b55dc7fe6d2ce1801e6ab9ddb9a9367a6834e36361fee3ad753a   ubuntu:latest       "bash"                 About an hour ago   Exited (0) About an hour ago                       amazing_franklin
b60639a139f1141b3dbe5945c0987e17049156f04413d8127abbc39a28b37c11   ubuntu:latest       "bash"                 About an hour ago   Exited (0) About an hour ago                       frosty_darwin
c7f5969971073330a2fa4bbe53a44162ba0e53dbc264a359ac26188df7a2351a   ubuntu:14.04        "echo 'Hello world'"   About an hour ago   Exited (0) About an hour ago                       gracious_wozniak
8500fd52945293643ee51074a782557abcdaaeeaca776c4258d203e8203e3963   ubuntu:14.04        "ps -ef"               About an hour ago   Exited (0) About an hour ago                       wonderful_archimedes
2285688a10fdf629ca42d55a68c589421cd81955b4ab9e3d29da1e42be470a18   ubuntu:14.04        "echo 'Hello world'"   About an hour ago   Exited (0) About an hour ago                       unruffled_bose
root@ird-6-0:~# 
```

```ruby
root@ird-6-0:~# docker ps -a
CONTAINER ID        IMAGE               COMMAND                CREATED             STATUS                         PORTS               NAMES
d9fb65e39bbd        ubuntu:14.04        "echo 'Hello world'"   3 minutes ago       Exited (0) 3 minutes ago                           tender_shaw
3ab87f074a5e        ubuntu:latest       "bash"                 About an hour ago   Up About an hour                                   relaxed_banach
46341dc98559        ubuntu:latest       "bash"                 About an hour ago   Exited (0) About an hour ago                       amazing_franklin
b60639a139f1        ubuntu:latest       "bash"                 About an hour ago   Exited (0) About an hour ago                       frosty_darwin
c7f596997107        ubuntu:14.04        "echo 'Hello world'"   About an hour ago   Exited (0) About an hour ago                       gracious_wozniak
8500fd529452        ubuntu:14.04        "ps -ef"               About an hour ago   Exited (0) About an hour ago                       wonderful_archimedes
2285688a10fd        ubuntu:14.04        "echo 'Hello world'"   About an hour ago   Exited (0) About an hour ago                       unruffled_bose

root@ird-6-0:~# docker ps -a --no-trunc
CONTAINER ID                                                       IMAGE               COMMAND                CREATED             STATUS                         PORTS               NAMES
d9fb65e39bbd6c26292cb282ca2f4366aba66d5f48b44e730bc31226553ece11   ubuntu:14.04        "echo 'Hello world'"   4 minutes ago       Exited (0) 4 minutes ago                           tender_shaw
3ab87f074a5e997a7ae521238c66cd377787f5e145a3e35aa9d5caa40fd3e45b   ubuntu:latest       "bash"                 About an hour ago   Up About an hour                                   relaxed_banach
46341dc98559b55dc7fe6d2ce1801e6ab9ddb9a9367a6834e36361fee3ad753a   ubuntu:latest       "bash"                 About an hour ago   Exited (0) About an hour ago                       amazing_franklin
b60639a139f1141b3dbe5945c0987e17049156f04413d8127abbc39a28b37c11   ubuntu:latest       "bash"                 About an hour ago   Exited (0) About an hour ago                       frosty_darwin
c7f5969971073330a2fa4bbe53a44162ba0e53dbc264a359ac26188df7a2351a   ubuntu:14.04        "echo 'Hello world'"   About an hour ago   Exited (0) About an hour ago                       gracious_wozniak
8500fd52945293643ee51074a782557abcdaaeeaca776c4258d203e8203e3963   ubuntu:14.04        "ps -ef"               About an hour ago   Exited (0) About an hour ago                       wonderful_archimedes
2285688a10fdf629ca42d55a68c589421cd81955b4ab9e3d29da1e42be470a18   ubuntu:14.04        "echo 'Hello world'"   About an hour ago   Exited (0) About an hour ago                       unruffled_bose
root@ird-6-0:~# docker ps -q
3ab87f074a5e
root@ird-6-0:~# docker ps -qa
d9fb65e39bbd
3ab87f074a5e
46341dc98559
b60639a139f1
c7f596997107
8500fd529452
2285688a10fd
root@ird-6-0:~# docker ps -ql
d9fb65e39bbd


root@ird-6-0:~# docker ps -a
CONTAINER ID        IMAGE               COMMAND                CREATED             STATUS                         PORTS               NAMES
d9fb65e39bbd        ubuntu:14.04        "echo 'Hello world'"   6 minutes ago       Exited (0) 6 minutes ago                           tender_shaw
3ab87f074a5e        ubuntu:latest       "bash"                 About an hour ago   Up About an hour                                   relaxed_banach
46341dc98559        ubuntu:latest       "bash"                 About an hour ago   Exited (0) About an hour ago                       amazing_franklin
b60639a139f1        ubuntu:latest       "bash"                 About an hour ago   Exited (0) About an hour ago                       frosty_darwin
c7f596997107        ubuntu:14.04        "echo 'Hello world'"   2 hours ago         Exited (0) 2 hours ago                             gracious_wozniak
8500fd529452        ubuntu:14.04        "ps -ef"               2 hours ago         Exited (0) 2 hours ago                             wonderful_archimedes
2285688a10fd        ubuntu:14.04        "echo 'Hello world'"   2 hours ago         Exited (0) 2 hours ago                             unruffled_bose
root@ird-6-0:~# docker ps -a --filter "exited=1"
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
root@ird-6-0:~# docker ps -a --filter "exited-1"
invalid argument "exited-1" for --filter: bad format of filter (expected name=value)
See 'docker ps --help'.
root@ird-6-0:~# docker ps -a --filter "exited=1"
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
root@ird-6-0:~# docker ps -a --filter "exited=0"
CONTAINER ID        IMAGE               COMMAND                CREATED             STATUS                         PORTS               NAMES
d9fb65e39bbd        ubuntu:14.04        "echo 'Hello world'"   7 minutes ago       Exited (0) 7 minutes ago                           tender_shaw
46341dc98559        ubuntu:latest       "bash"                 About an hour ago   Exited (0) About an hour ago                       amazing_franklin
b60639a139f1        ubuntu:latest       "bash"                 About an hour ago   Exited (0) About an hour ago                       frosty_darwin
c7f596997107        ubuntu:14.04        "echo 'Hello world'"   2 hours ago         Exited (0) 2 hours ago                             gracious_wozniak
8500fd529452        ubuntu:14.04        "ps -ef"               2 hours ago         Exited (0) 2 hours ago                             wonderful_archimedes
2285688a10fd        ubuntu:14.04        "echo 'Hello world'"   2 hours ago         Exited (0) 2 hours ago                             unruffled_bose
root@ird-6-0:~# docker logs 3ab87f074a5e
root@3ab87f074a5e:/# ls 
bin  boot  dev  etc  home  lib  lib64  media  mnt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var
root@3ab87f074a5e:/# touch test
root@3ab87f074a5e:/# 
root@3ab87f074a5e:/# ls
bin  boot  dev  etc  home  lib  lib64  media  mnt  opt  proc  root  run  sbin  srv  sys  test  tmp  usr  var
root@ird-6-0:~# docker run -d centos:7 ping 127.0.0.1 -c 50
Unable to find image 'centos:7' locally
7: Pulling from library/centos
93857f76ae30: Pull complete 
Digest: sha256:4eda692c08e0a065ae91d74e82fff4af3da307b4341ad61fa61771cc4659af60
Status: Downloaded newer image for centos:7
73e9f15a3481800a1457d43189b94c6ad546f802c37ac57ece5e17e0578a1721
root@ird-6-0:~# docker run -d centos:7 ping 127.0.0.1 -c 50
6d17a98cace19d01c9721f3d2ea45d09038c81d6c79aab3f99c0466cd092323c
root@ird-6-0:~# docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS               NAMES
6d17a98cace1        centos:7            "ping 127.0.0.1 -c 50"   17 seconds ago      Up 17 seconds                           wizardly_noether
73e9f15a3481        centos:7            "ping 127.0.0.1 -c 50"   37 seconds ago      Up 37 seconds                           vibrant_lichterman
3ab87f074a5e        ubuntu:latest       "bash"                   About an hour ago   Up About an hour                        relaxed_banach
root@ird-6-0:~# docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS               NAMES
6d17a98cace1        centos:7            "ping 127.0.0.1 -c 50"   21 seconds ago      Up 20 seconds                           wizardly_noether
73e9f15a3481        centos:7            "ping 127.0.0.1 -c 50"   41 seconds ago      Up 40 seconds                           vibrant_lichterman
3ab87f074a5e        ubuntu:latest       "bash"                   About an hour ago   Up About an hour                        relaxed_banach
root@ird-6-0:~# docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS               NAMES
6d17a98cace1        centos:7            "ping 127.0.0.1 -c 50"   23 seconds ago      Up 22 seconds                           wizardly_noether
73e9f15a3481        centos:7            "ping 127.0.0.1 -c 50"   43 seconds ago      Up 42 seconds                           vibrant_lichterman
3ab87f074a5e        ubuntu:latest       "bash"                   About an hour ago   Up About an hour                        relaxed_banach
root@ird-6-0:~# docker ps
````
### A more pratical cobntainer

Run a web application 
```ruby
root@ird-6-0:~# docker run -d -P nginx
Unable to find image 'nginx:latest' locally
latest: Pulling from library/nginx
6d827a3ef358: Pull complete 
f8f2e0556751: Pull complete 
5c9972dca3fd: Pull complete 
451b9524cb06: Pull complete 
Digest: sha256:e6693c20186f837fc393390135d8a598a96a833917917789d63766cab6c59582
Status: Downloaded newer image for nginx:latest
bb5e2700e883ea1ad9ebc5d4f1cf6503e5170dd2e3b0b70ae0c8a2d68834ed3b
root@ird-6-0:~# dockerps
dockerps: command not found
root@ird-6-0:~# docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                                           NAMES
bb5e2700e883        nginx               "nginx -g 'daemon ..."   14 seconds ago      Up 13 seconds       0.0.0.0:32769->80/tcp, 0.0.0.0:32768->443/tcp   cranky_fermat
3ab87f074a5e        ubuntu:latest       "bash"                   About an hour ago   Up About an hour                                                    relaxed_banach
root@ird-6-0:~# docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED              STATUS              PORTS                                           NAMES
bb5e2700e883        nginx               "nginx -g 'daemon ..."   About a minute ago   Up About a minute   0.0.0.0:32769->80/tcp, 0.0.0.0:32768->443/tcp   cranky_fermat
3ab87f074a5e        ubuntu:latest       "bash"                   About an hour ago    Up About an hour                                                    relaxed_banach
root@ird-6-0:~# 


root@ird-6-0:~# docker run -i -t ubuntu:latest bash
root@cfde79d01b56:/# ps    
  PID TTY          TIME CMD
    1 ?        00:00:00 bash
   10 ?        00:00:00 ps
root@cfde79d01b56:/# ps -ef
UID        PID  PPID  C STIME TTY          TIME CMD
root         1     0  0 12:26 ?        00:00:00 bash
root        11     1  0 12:27 ?        00:00:00 ps -ef
root@cfde79d01b56:/# root@ird-6-0:~#

root@ird-6-0:~# ps -ef | grep bash
root      1172  1107  0 10:20 pts/0    00:00:00 -bash
root      1384  1346  0 10:36 pts/1    00:00:00 -bash
root      2448  2428  0 10:54 pts/2    00:00:00 bash
root      2873  2815  0 12:06 pts/3    00:00:00 -bash
root      3786  3756  0 12:26 pts/4    00:00:00 bash
root      3841  2873  0 12:35 pts/3    00:00:00 grep --color=auto bash
root@ird-6-0:~# ps -ef | grep docker-containerd
root      2428 30605  0 10:54 ?        00:00:00 docker-containerd-shim 3ab87f074a5e997a7ae521238c66cd377787f5e145a3e35aa9d5caa40fd3e45b /var/run/docker/libcontainerd/3ab87f074a5e997a7ae521238c66cd377787f5e145a3e35aa9d5caa40fd3e45b docker-runc
root      3641 30605  0 12:20 ?        00:00:00 docker-containerd-shim bb5e2700e883ea1ad9ebc5d4f1cf6503e5170dd2e3b0b70ae0c8a2d68834ed3b /var/run/docker/libcontainerd/bb5e2700e883ea1ad9ebc5d4f1cf6503e5170dd2e3b0b70ae0c8a2d68834ed3b docker-runc
root      3756 30605  0 12:26 ?        00:00:00 docker-containerd-shim cfde79d01b565015565d25738f8ee655f050aefa89ec367bf35adff7c6859e2a /var/run/docker/libcontainerd/cfde79d01b565015565d25738f8ee655f050aefa89ec367bf35adff7c6859e2a docker-runc
root      3843  2873  0 12:35 pts/3    00:00:00 grep --color=auto docker-containerd
root     30605 30598  0 08:43 ?        00:00:25 docker-containerd -l unix:///var/run/docker/libcontainerd/docker-containerd.sock --metrics-interval=0 --start-timeout 2m --state-dir /var/run/docker/libcontainerd/containerd --shim docker-containerd-shim --runtime docker-runc
root@ird-6-0:~# 

root@ird-6-0:~# pstree -p
systemd(1)─┬─accounts-daemon(1263)─┬─{gdbus}(1293)
           │                       └─{gmain}(1285)
           ├─acpid(1303)
           ├─agetty(1430)
           ├─agetty(1437)
           ├─atd(1322)
           ├─cron(1272)
           ├─dbus-daemon(1274)
           ├─dockerd(30598)─┬─docker-containe(30605)─┬─docker-containe(2428)─┬─bash(2448)
           │                │                        │                       ├─{docker-containe}(2429)
           │                │                        │                       ├─{docker-containe}(2430)
           │                │                        │                       ├─{docker-containe}(2431)
           │                │                        │                       ├─{docker-containe}(2432)
           │                │                        │                       ├─{docker-containe}(2433)
           │                │                        │                       ├─{docker-containe}(2435)
           │                │                        │                       ├─{docker-containe}(2442)
           │                │                        │                       └─{docker-containe}(2443)
           │                │                        ├─docker-containe(3641)─┬─nginx(3659)───nginx(3684)
           │                │                        │                       ├─{docker-containe}(3642)
           │                │                        │                       ├─{docker-containe}(3643)
           │                │                        │                       ├─{docker-containe}(3644)
           │                │                        │                       ├─{docker-containe}(3645)
           │                │                        │                       ├─{docker-containe}(3646)
           │                │                        │                       ├─{docker-containe}(3647)
           │                │                        │                       ├─{docker-containe}(3649)
           │                │                        │                       └─{docker-containe}(3650)
           │                │                        ├─docker-containe(3756)─┬─bash(3786)
           │                │                        │                       ├─{docker-containe}(3758)
           │                │                        │                       ├─{docker-containe}(3759)
           │                │                        │                       ├─{docker-containe}(3760)
           │                │                        │                       ├─{docker-containe}(3764)
           │                │                        │                       ├─{docker-containe}(3767)
           │                │                        │                       ├─{docker-containe}(3780)
           │                │                        │                       ├─{docker-containe}(3782)
           │                │                        │                       └─{docker-containe}(3783)
           │                │                        ├─{docker-containe}(30606)
           │                │                        ├─{docker-containe}(30607)
           │                │                        ├─{docker-containe}(30608)
           │                │                        ├─{docker-containe}(30610)
           │                │                        ├─{docker-containe}(30611)
           │                │                        ├─{docker-containe}(30643)
           │                │                        ├─{docker-containe}(30885)
           │                │                        ├─{docker-containe}(30887)
           │                │                        ├─{docker-containe}(1596)
           │                │                        ├─{docker-containe}(2987)
           │                │                        └─{docker-containe}(3406)
```

http:/ip:32769
## Url

https://hub.docker.com/
