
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

retourne dans ton container pas fermé
root@ird-6-0:~# docker exec -i -t 3ab87f074a5e bash
root@3ab87f074a5e:/# ls
bin  boot  dev  etc  home  lib  lib64  media  mnt  opt  proc  root  run  sbin  srv  sys  test  tmp  usr  var
```

### Stopping a container

* docker stop
* docker kill

```ruby

root@ird-6-0:~# docker ps -a
CONTAINER ID        IMAGE               COMMAND                  CREATED              STATUS                          PORTS                                           NAMES
6eab29ee4ca0        ubuntu:14.04        "ping 127.0.0.1 -c 50"   About a minute ago   Exited (0) 45 seconds ago                                                       quizzical_northcutt
f52b385dc1b5        ubuntu:14.04        "ping 127.0.0.1 -c 50"   About a minute ago   Exited (0) 51 seconds ago                                                       adoring_dubinsky
5f3934ef5c97        ubuntu:latest       "ping 127.0.0.1 -c 50"   About a minute ago   Created                                                                         youthful_carson
4fab6f1e4d59        ubuntu:14.04        "ping 127.0.0.1 -c 50"   2 minutes ago        Exited (0) About a minute ago                                                   compassionate_sammet
385307d90b44        ubuntu:14.04        "ping 127.0.0.1 -c 50"   4 minutes ago        Exited (0) 3 minutes ago                                                        pedantic_hermann
4b8f17028ed9        ubuntu:latest       "ping 127.0.0.1 -c 50"   4 minutes ago        Created                                                                         angry_mclean
cfde79d01b56        ubuntu:latest       "bash"                   17 minutes ago       Up 17 minutes                                                                   flamboyant_agnesi
bb5e2700e883        nginx               "nginx -g 'daemon ..."   23 minutes ago       Up 23 minutes                   0.0.0.0:32769->80/tcp, 0.0.0.0:32768->443/tcp   cranky_fermat
6d17a98cace1        centos:7            "ping 127.0.0.1 -c 50"   26 minutes ago       Exited (0) 25 minutes ago                                                       wizardly_noether
73e9f15a3481        centos:7            "ping 127.0.0.1 -c 50"   27 minutes ago       Exited (0) 26 minutes ago                                                       vibrant_lichterman
d9fb65e39bbd        ubuntu:14.04        "echo 'Hello world'"     36 minutes ago       Exited (0) 36 minutes ago                                                       tender_shaw
3ab87f074a5e        ubuntu:latest       "bash"                   2 hours ago          Up 2 hours                                                                      relaxed_banach
46341dc98559        ubuntu:latest       "bash"                   2 hours ago          Exited (0) 2 hours ago                                                          amazing_franklin
b60639a139f1        ubuntu:latest       "bash"                   2 hours ago          Exited (0) 2 hours ago                                                          frosty_darwin
c7f596997107        ubuntu:14.04        "echo 'Hello world'"     2 hours ago          Exited (0) 2 hours ago                                                          gracious_wozniak
8500fd529452        ubuntu:14.04        "ps -ef"                 2 hours ago          Exited (0) 2 hours ago                                                          wonderful_archimedes
2285688a10fd        ubuntu:14.04        "echo 'Hello world'"     2 hours ago          Exited (0) 2 hours ago                                                          unruffled_bose

root@ird-6-0:~# docker exec -i -t 3ab87f074a5e bash
root@3ab87f074a5e:/# ls
bin  boot  dev  etc  home  lib  lib64  media  mnt  opt  proc  root  run  sbin  srv  sys  test  tmp  usr  var
root@3ab87f074a5e:/# exit
exit

root@ird-6-0:~# docker stop bb5e2700e883
bb5e2700e883
root@ird-6-0:~# docker ps -a
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS                      PORTS               NAMES
6eab29ee4ca0        ubuntu:14.04        "ping 127.0.0.1 -c 50"   6 minutes ago       Exited (0) 5 minutes ago                        quizzical_northcutt
f52b385dc1b5        ubuntu:14.04        "ping 127.0.0.1 -c 50"   6 minutes ago       Exited (0) 5 minutes ago                        adoring_dubinsky
5f3934ef5c97        ubuntu:latest       "ping 127.0.0.1 -c 50"   6 minutes ago       Created                                         youthful_carson
4fab6f1e4d59        ubuntu:14.04        "ping 127.0.0.1 -c 50"   7 minutes ago       Exited (0) 6 minutes ago                        compassionate_sammet
385307d90b44        ubuntu:14.04        "ping 127.0.0.1 -c 50"   8 minutes ago       Exited (0) 8 minutes ago                        pedantic_hermann
4b8f17028ed9        ubuntu:latest       "ping 127.0.0.1 -c 50"   9 minutes ago       Created                                         angry_mclean
cfde79d01b56        ubuntu:latest       "bash"                   22 minutes ago      Up 22 minutes                                   flamboyant_agnesi
bb5e2700e883        nginx               "nginx -g 'daemon ..."   28 minutes ago      Exited (0) 5 seconds ago                        cranky_fermat
6d17a98cace1        centos:7            "ping 127.0.0.1 -c 50"   31 minutes ago      Exited (0) 30 minutes ago                       wizardly_noether
73e9f15a3481        centos:7            "ping 127.0.0.1 -c 50"   31 minutes ago      Exited (0) 30 minutes ago                       vibrant_lichterman
d9fb65e39bbd        ubuntu:14.04        "echo 'Hello world'"     40 minutes ago      Exited (0) 40 minutes ago                       tender_shaw
3ab87f074a5e        ubuntu:latest       "bash"                   2 hours ago         Up 2 hours                                      relaxed_banach
46341dc98559        ubuntu:latest       "bash"                   2 hours ago         Exited (0) 2 hours ago                          amazing_franklin
b60639a139f1        ubuntu:latest       "bash"                   2 hours ago         Exited (0) 2 hours ago                          frosty_darwin
c7f596997107        ubuntu:14.04        "echo 'Hello world'"     2 hours ago         Exited (0) 2 hours ago                          gracious_wozniak
8500fd529452        ubuntu:14.04        "ps -ef"                 2 hours ago         Exited (0) 2 hours ago                          wonderful_archimedes
2285688a10fd        ubuntu:14.04        "echo 'Hello world'"     2 hours ago         Exited (0) 2 hours ago                          unruffled_bose
root@ird-6-0:~# 

```
#Inspecting container logs

```ruby
root@ird-6-0:~# docker run -d ubuntu:14.04 ping 127.0.0.1 -c 100
7c3ff65d2d4549038c0f4ef8fa691478d7ca41af26d38274262ee814b345c85b
root@ird-6-0:~# docker logs 7c3ff65d2d4549038c0f4ef8fa691478d7ca41af26d38274262ee814b345c85b
PING 127.0.0.1 (127.0.0.1) 56(84) bytes of data.
64 bytes from 127.0.0.1: icmp_seq=1 ttl=64 time=0.081 ms
64 bytes from 127.0.0.1: icmp_seq=2 ttl=64 time=0.114 ms
64 bytes from 127.0.0.1: icmp_seq=3 ttl=64 time=0.070 ms
64 bytes from 127.0.0.1: icmp_seq=4 ttl=64 time=0.055 ms
64 bytes from 127.0.0.1: icmp_seq=5 ttl=64 time=0.075 ms
64 bytes from 127.0.0.1: icmp_seq=6 ttl=64 time=0.295 ms
64 bytes from 127.0.0.1: icmp_seq=7 ttl=64 time=0.064 ms
64 bytes from 127.0.0.1: icmp_seq=8 ttl=64 time=0.054 ms
64 bytes from 127.0.0.1: icmp_seq=9 ttl=64 time=0.076 ms
64 bytes from 127.0.0.1: icmp_seq=10 ttl=64 time=0.060 ms
64 bytes from 127.0.0.1: icmp_seq=11 ttl=64 time=0.079 ms
64 bytes from 127.0.0.1: icmp_seq=12 ttl=64 time=0.079 ms
64 bytes from 127.0.0.1: icmp_seq=13 ttl=64 time=0.084 ms
64 bytes from 127.0.0.1: icmp_seq=14 ttl=64 time=0.138 ms
64 bytes from 127.0.0.1: icmp_seq=15 ttl=64 time=0.085 ms
root@ird-6-0:~# docker logs -f 7c3ff65d2d4549038c0f4ef8fa691478d7ca41af26d38274262ee814b345c85b
PING 127.0.0.1 (127.0.0.1) 56(84) bytes of data.
64 bytes from 127.0.0.1: icmp_seq=1 ttl=64 time=0.081 ms
64 bytes from 127.0.0.1: icmp_seq=2 ttl=64 time=0.114 ms
64 bytes from 127.0.0.1: icmp_seq=3 ttl=64 time=0.070 ms
64 bytes from 127.0.0.1: icmp_seq=4 ttl=64 time=0.055 ms
64 bytes from 127.0.0.1: icmp_seq=5 ttl=64 time=0.075 ms
64 bytes from 127.0.0.1: icmp_seq=6 ttl=64 time=0.295 ms
64 bytes from 127.0.0.1: icmp_seq=7 ttl=64 time=0.064 ms
64 bytes from 127.0.0.1: icmp_seq=8 ttl=64 time=0.054 ms
64 bytes from 127.0.0.1: icmp_seq=9 ttl=64 time=0.076 ms
64 bytes from 127.0.0.1: icmp_seq=10 ttl=64 time=0.060 ms
64 bytes from 127.0.0.1: icmp_seq=11 ttl=64 time=0.079 ms
64 bytes from 127.0.0.1: icmp_seq=12 ttl=64 time=0.079 ms
64 bytes from 127.0.0.1: icmp_seq=13 ttl=64 time=0.084 ms
64 bytes from 127.0.0.1: icmp_seq=14 ttl=64 time=0.138 ms
64 bytes from 127.0.0.1: icmp_seq=15 ttl=64 time=0.085 ms
64 bytes from 127.0.0.1: icmp_seq=16 ttl=64 time=0.086 ms
64 bytes from 127.0.0.1: icmp_seq=17 ttl=64 time=0.078 ms
64 bytes from 127.0.0.1: icmp_seq=18 ttl=64 time=0.086 ms
64 bytes from 127.0.0.1: icmp_seq=19 ttl=64 time=0.066 ms
64 bytes from 127.0.0.1: icmp_seq=20 ttl=64 time=0.060 ms
64 bytes from 127.0.0.1: icmp_seq=21 ttl=64 time=0.079 ms
64 bytes from 127.0.0.1: icmp_seq=22 ttl=64 time=0.068 ms
64 bytes from 127.0.0.1: icmp_seq=23 ttl=64 time=0.063 ms
64 bytes from 127.0.0.1: icmp_seq=24 ttl=64 time=0.078 ms
64 bytes from 127.0.0.1: icmp_seq=25 ttl=64 time=0.049 ms
64 bytes from 127.0.0.1: icmp_seq=26 ttl=64 time=0.069 ms
64 bytes from 127.0.0.1: icmp_seq=27 ttl=64 time=0.067 ms
64 bytes from 127.0.0.1: icmp_seq=28 ttl=64 time=0.049 ms
64 bytes from 127.0.0.1: icmp_seq=29 ttl=64 time=0.058 ms
64 bytes from 127.0.0.1: icmp_seq=30 ttl=64 time=0.082 ms
64 bytes from 127.0.0.1: icmp_seq=31 ttl=64 time=0.079 ms
64 bytes from 127.0.0.1: icmp_seq=32 ttl=64 time=0.079 ms
64 bytes from 127.0.0.1: icmp_seq=33 ttl=64 time=0.056 ms
64 bytes from 127.0.0.1: icmp_seq=34 ttl=64 time=0.082 ms
^C
root@ird-6-0:~# docker logs --tail 10 -f 7c3ff65d2d4549038c0f4ef8fa691478d7ca41af26d38274262ee814b345c85b
64 bytes from 127.0.0.1: icmp_seq=36 ttl=64 time=0.086 ms
64 bytes from 127.0.0.1: icmp_seq=37 ttl=64 time=0.077 ms
64 bytes from 127.0.0.1: icmp_seq=38 ttl=64 time=0.053 ms
64 bytes from 127.0.0.1: icmp_seq=39 ttl=64 time=0.067 ms
64 bytes from 127.0.0.1: icmp_seq=40 ttl=64 time=0.056 ms
64 bytes from 127.0.0.1: icmp_seq=41 ttl=64 time=0.066 ms
64 bytes from 127.0.0.1: icmp_seq=42 ttl=64 time=0.069 ms
64 bytes from 127.0.0.1: icmp_seq=43 ttl=64 time=0.067 ms
64 bytes from 127.0.0.1: icmp_seq=44 ttl=64 time=0.100 ms
64 bytes from 127.0.0.1: icmp_seq=45 ttl=64 time=0.084 ms
64 bytes from 127.0.0.1: icmp_seq=46 ttl=64 time=0.067 ms
64 bytes from 127.0.0.1: icmp_seq=47 ttl=64 time=0.095 ms
64 bytes from 127.0.0.1: icmp_seq=48 ttl=64 time=0.545 ms
64 bytes from 127.0.0.1: icmp_seq=49 ttl=64 time=0.075 ms
64 bytes from 127.0.0.1: icmp_seq=50 ttl=64 time=0.055 ms
^A64 bytes from 127.0.0.1: icmp_seq=51 ttl=64 time=0.064 ms
^A64 bytes from 127.0.0.1: icmp_seq=52 ttl=64 time=0.073 ms
64 bytes from 127.0.0.1: icmp_seq=53 ttl=64 time=0.068 ms
64 bytes from 127.0.0.1: icmp_seq=54 ttl=64 time=0.087 ms
64 bytes from 127.0.0.1: icmp_seq=55 ttl=64 time=0.072 ms
^C
root@ird-6-0:~#

root@ird-6-0:~# docker ps -a
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS                         PORTS               NAMES
7c3ff65d2d45        ubuntu:14.04        "ping 127.0.0.1 -c..."   6 minutes ago       Exited (0) 4 minutes ago                           wonderful_cray
6eab29ee4ca0        ubuntu:14.04        "ping 127.0.0.1 -c 50"   14 minutes ago      Exited (0) 14 minutes ago                          quizzical_northcutt
f52b385dc1b5        ubuntu:14.04        "ping 127.0.0.1 -c 50"   15 minutes ago      Exited (0) 14 minutes ago                          adoring_dubinsky
5f3934ef5c97        ubuntu:latest       "ping 127.0.0.1 -c 50"   15 minutes ago      Created                                            youthful_carson
4fab6f1e4d59        ubuntu:14.04        "ping 127.0.0.1 -c 50"   16 minutes ago      Exited (0) 15 minutes ago                          compassionate_sammet
385307d90b44        ubuntu:14.04        "ping 127.0.0.1 -c 50"   17 minutes ago      Exited (0) 16 minutes ago                          pedantic_hermann
4b8f17028ed9        ubuntu:latest       "ping 127.0.0.1 -c 50"   18 minutes ago      Created                                            angry_mclean
cfde79d01b56        ubuntu:latest       "bash"                   31 minutes ago      Up 31 minutes                                      flamboyant_agnesi
bb5e2700e883        nginx               "nginx -g 'daemon ..."   36 minutes ago      Exited (0) 8 minutes ago                           cranky_fermat
6d17a98cace1        centos:7            "ping 127.0.0.1 -c 50"   40 minutes ago      Exited (0) 39 minutes ago                          wizardly_noether
73e9f15a3481        centos:7            "ping 127.0.0.1 -c 50"   40 minutes ago      Exited (0) 39 minutes ago                          vibrant_lichterman
d9fb65e39bbd        ubuntu:14.04        "echo 'Hello world'"     About an hour ago   Exited (0) About an hour ago                       tender_shaw
3ab87f074a5e        ubuntu:latest       "bash"                   2 hours ago         Up 2 hours                                         relaxed_banach
46341dc98559        ubuntu:latest       "bash"                   2 hours ago         Exited (0) 2 hours ago                             amazing_franklin
b60639a139f1        ubuntu:latest       "bash"                   2 hours ago         Exited (0) 2 hours ago                             frosty_darwin
c7f596997107        ubuntu:14.04        "echo 'Hello world'"     2 hours ago         Exited (0) 2 hours ago                             gracious_wozniak
8500fd529452        ubuntu:14.04        "ps -ef"                 2 hours ago         Exited (0) 2 hours ago                             wonderful_archimedes
2285688a10fd        ubuntu:14.04        "echo 'Hello world'"     2 hours ago         Exited (0) 2 hours ago                             unruffled_bose
root@ird-6-0:~# docker start -a bb5e2700e883
^Z
^Z
^Croot@ird-6-0:~# docker run -d tomcat
Unable to find image 'tomcat:latest' locally
latest: Pulling from library/tomcat
cd0a524342ef: Pull complete 
e39c3ffe4133: Pull complete 
aac3320edf40: Pull complete 
4d9e109682f7: Pull complete 
0a59efcf9553: Pull complete 
919cc99a7dac: Pull complete 
586ffe6f1b41: Pull complete 
ad26c45ead5e: Pull complete 
43fcb799397a: Pull complete 
3cf960dd1d64: Pull complete 
4dbf02149572: Pull complete 
6777d7fe003b: Pull complete 
2ae9b3d7f905: Pull complete 
Digest: sha256:c62b7a6e8da2c07b60d96a0d606369634e901d54f4e9289cba9326f8e3609c8a
Status: Downloaded newer image for tomcat:latest
4aba76e87bce9029dbd65f297cc1eb3f89886492e98b14134d04f7822a439a16
root@ird-6-0:~# docker logs -f 4aba76e87bce9029dbd65f297cc1eb3f89886492e98b14134d04f7822a439a16
25-Apr-2017 12:59:07.490 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server version:        Apache Tomcat/8.5.14
25-Apr-2017 12:59:07.494 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server built:          Apr 13 2017 12:55:45 UTC
25-Apr-2017 12:59:07.494 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server number:         8.5.14.0
25-Apr-2017 12:59:07.495 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log OS Name:               Linux
25-Apr-2017 12:59:07.496 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log OS Version:            4.4.0-72-generic
25-Apr-2017 12:59:07.496 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Architecture:          amd64
25-Apr-2017 12:59:07.496 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Java Home:             /usr/lib/jvm/java-8-openjdk-amd64/jre
25-Apr-2017 12:59:07.497 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log JVM Version:           1.8.0_121-8u121-b13-1~bpo8+1-b13
25-Apr-2017 12:59:07.497 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log JVM Vendor:            Oracle Corporation
25-Apr-2017 12:59:07.498 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log CATALINA_BASE:         /usr/local/tomcat
25-Apr-2017 12:59:07.498 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log CATALINA_HOME:         /usr/local/tomcat
25-Apr-2017 12:59:07.501 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.util.logging.config.file=/usr/local/tomcat/conf/logging.properties
25-Apr-2017 12:59:07.501 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.util.logging.manager=org.apache.juli.ClassLoaderLogManager
25-Apr-2017 12:59:07.503 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djdk.tls.ephemeralDHKeySize=2048
25-Apr-2017 12:59:07.504 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.protocol.handler.pkgs=org.apache.catalina.webresources
25-Apr-2017 12:59:07.504 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Dcatalina.base=/usr/local/tomcat
25-Apr-2017 12:59:07.504 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Dcatalina.home=/usr/local/tomcat
25-Apr-2017 12:59:07.504 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.io.tmpdir=/usr/local/tomcat/temp
25-Apr-2017 12:59:07.505 INFO [main] org.apache.catalina.core.AprLifecycleListener.lifecycleEvent Loaded APR based Apache Tomcat Native library 1.2.12 using APR version 1.5.1.
25-Apr-2017 12:59:07.506 INFO [main] org.apache.catalina.core.AprLifecycleListener.lifecycleEvent APR capabilities: IPv6 [true], sendfile [true], accept filters [false], random [true].
25-Apr-2017 12:59:07.506 INFO [main] org.apache.catalina.core.AprLifecycleListener.lifecycleEvent APR/OpenSSL configuration: useAprConnector [false], useOpenSSL [true]
25-Apr-2017 12:59:07.518 INFO [main] org.apache.catalina.core.AprLifecycleListener.initializeSSL OpenSSL successfully initialized (OpenSSL 1.1.0e  16 Feb 2017)
25-Apr-2017 12:59:07.801 INFO [main] org.apache.coyote.AbstractProtocol.init Initializing ProtocolHandler ["http-nio-8080"]
25-Apr-2017 12:59:07.848 INFO [main] org.apache.tomcat.util.net.NioSelectorPool.getSharedSelector Using a shared selector for servlet write/read
25-Apr-2017 12:59:07.852 INFO [main] org.apache.coyote.AbstractProtocol.init Initializing ProtocolHandler ["ajp-nio-8009"]
25-Apr-2017 12:59:07.863 INFO [main] org.apache.tomcat.util.net.NioSelectorPool.getSharedSelector Using a shared selector for servlet write/read
25-Apr-2017 12:59:07.867 INFO [main] org.apache.catalina.startup.Catalina.load Initialization processed in 1305 ms
25-Apr-2017 12:59:07.908 INFO [main] org.apache.catalina.core.StandardService.startInternal Starting service Catalina
25-Apr-2017 12:59:07.909 INFO [main] org.apache.catalina.core.StandardEngine.startInternal Starting Servlet Engine: Apache Tomcat/8.5.14
25-Apr-2017 12:59:07.942 INFO [localhost-startStop-1] org.apache.catalina.startup.HostConfig.deployDirectory Deploying web application directory /usr/local/tomcat/webapps/docs
^Z
[1]+  Stopped                 docker logs -f 4aba76e87bce9029dbd65f297cc1eb3f89886492e98b14134d04f7822a439a16
root@ird-6-0:~# docker ps -a
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS                          PORTS               NAMES
4aba76e87bce        tomcat              "catalina.sh run"        29 seconds ago      Up 28 seconds                   8080/tcp            determined_kilby
7c3ff65d2d45        ubuntu:14.04        "ping 127.0.0.1 -c..."   7 minutes ago       Exited (0) 6 minutes ago                            wonderful_cray
6eab29ee4ca0        ubuntu:14.04        "ping 127.0.0.1 -c 50"   16 minutes ago      Exited (0) 15 minutes ago                           quizzical_northcutt
f52b385dc1b5        ubuntu:14.04        "ping 127.0.0.1 -c 50"   16 minutes ago      Exited (0) 15 minutes ago                           adoring_dubinsky
5f3934ef5c97        ubuntu:latest       "ping 127.0.0.1 -c 50"   16 minutes ago      Created                                             youthful_carson
4fab6f1e4d59        ubuntu:14.04        "ping 127.0.0.1 -c 50"   17 minutes ago      Exited (0) 17 minutes ago                           compassionate_sammet
385307d90b44        ubuntu:14.04        "ping 127.0.0.1 -c 50"   19 minutes ago      Exited (0) 18 minutes ago                           pedantic_hermann
4b8f17028ed9        ubuntu:latest       "ping 127.0.0.1 -c 50"   19 minutes ago      Created                                             angry_mclean
cfde79d01b56        ubuntu:latest       "bash"                   32 minutes ago      Up 32 minutes                                       flamboyant_agnesi
bb5e2700e883        nginx               "nginx -g 'daemon ..."   38 minutes ago      Exited (0) About a minute ago                       cranky_fermat
6d17a98cace1        centos:7            "ping 127.0.0.1 -c 50"   41 minutes ago      Exited (0) 41 minutes ago                           wizardly_noether
73e9f15a3481        centos:7            "ping 127.0.0.1 -c 50"   42 minutes ago      Exited (0) 41 minutes ago                           vibrant_lichterman
d9fb65e39bbd        ubuntu:14.04        "echo 'Hello world'"     About an hour ago   Exited (0) About an hour ago                        tender_shaw
3ab87f074a5e        ubuntu:latest       "bash"                   2 hours ago         Up 2 hours                                          relaxed_banach
46341dc98559        ubuntu:latest       "bash"                   2 hours ago         Exited (0) 2 hours ago                              amazing_franklin
b60639a139f1        ubuntu:latest       "bash"                   2 hours ago         Exited (0) 2 hours ago                              frosty_darwin
c7f596997107        ubuntu:14.04        "echo 'Hello world'"     2 hours ago         Exited (0) 2 hours ago                              gracious_wozniak
8500fd529452        ubuntu:14.04        "ps -ef"                 2 hours ago         Exited (0) 2 hours ago                              wonderful_archimedes
2285688a10fd        ubuntu:14.04        "echo 'Hello world'"     2 hours ago         Exited (0) 2 hours ago                              unruffled_bose
root@ird-6-0:~# docker stop 4aba76e87bce9029dbd65f297cc1eb3f89886492e98b14134d04f7822a439a16
4aba76e87bce9029dbd65f297cc1eb3f89886492e98b14134d04f7822a439a16
root@ird-6-0:~# docker ps -a
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS                          PORTS               NAMES
4aba76e87bce        tomcat              "catalina.sh run"        58 seconds ago      Exited (143) 2 seconds ago                          determined_kilby
7c3ff65d2d45        ubuntu:14.04        "ping 127.0.0.1 -c..."   8 minutes ago       Exited (0) 6 minutes ago                            wonderful_cray
6eab29ee4ca0        ubuntu:14.04        "ping 127.0.0.1 -c 50"   17 minutes ago      Exited (0) 16 minutes ago                           quizzical_northcutt
f52b385dc1b5        ubuntu:14.04        "ping 127.0.0.1 -c 50"   17 minutes ago      Exited (0) 16 minutes ago                           adoring_dubinsky
5f3934ef5c97        ubuntu:latest       "ping 127.0.0.1 -c 50"   17 minutes ago      Created                                             youthful_carson
4fab6f1e4d59        ubuntu:14.04        "ping 127.0.0.1 -c 50"   18 minutes ago      Exited (0) 17 minutes ago                           compassionate_sammet
385307d90b44        ubuntu:14.04        "ping 127.0.0.1 -c 50"   19 minutes ago      Exited (0) 19 minutes ago                           pedantic_hermann
4b8f17028ed9        ubuntu:latest       "ping 127.0.0.1 -c 50"   20 minutes ago      Created                                             angry_mclean
cfde79d01b56        ubuntu:latest       "bash"                   33 minutes ago      Up 33 minutes                                       flamboyant_agnesi
bb5e2700e883        nginx               "nginx -g 'daemon ..."   39 minutes ago      Exited (0) About a minute ago                       cranky_fermat
6d17a98cace1        centos:7            "ping 127.0.0.1 -c 50"   42 minutes ago      Exited (0) 41 minutes ago                           wizardly_noether
73e9f15a3481        centos:7            "ping 127.0.0.1 -c 50"   42 minutes ago      Exited (0) 41 minutes ago                           vibrant_lichterman
d9fb65e39bbd        ubuntu:14.04        "echo 'Hello world'"     About an hour ago   Exited (0) About an hour ago                        tender_shaw
3ab87f074a5e        ubuntu:latest       "bash"                   2 hours ago         Up 2 hours                                          relaxed_banach
46341dc98559        ubuntu:latest       "bash"                   2 hours ago         Exited (0) 2 hours ago                              amazing_franklin
b60639a139f1        ubuntu:latest       "bash"                   2 hours ago         Exited (0) 2 hours ago                              frosty_darwin
c7f596997107        ubuntu:14.04        "echo 'Hello world'"     2 hours ago         Exited (0) 2 hours ago                              gracious_wozniak
8500fd529452        ubuntu:14.04        "ps -ef"                 2 hours ago         Exited (0) 2 hours ago                              wonderful_archimedes
2285688a10fd        ubuntu:14.04        "echo 'Hello world'"     2 hours ago         Exited (0) 2 hours ago                              unruffled_bose
root@ird-6-0:~# docker start -a 4aba76e87bce9029dbd65f297cc1eb3f89886492e98b14134d04f7822a439a16
25-Apr-2017 13:00:21.193 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server version:        Apache Tomcat/8.5.14
25-Apr-2017 13:00:21.198 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server built:          Apr 13 2017 12:55:45 UTC
25-Apr-2017 13:00:21.200 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server number:         8.5.14.0
25-Apr-2017 13:00:21.200 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log OS Name:               Linux
25-Apr-2017 13:00:21.201 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log OS Version:            4.4.0-72-generic
25-Apr-2017 13:00:21.202 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Architecture:          amd64
25-Apr-2017 13:00:21.202 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Java Home:             /usr/lib/jvm/java-8-openjdk-amd64/jre
25-Apr-2017 13:00:21.205 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log JVM Version:           1.8.0_121-8u121-b13-1~bpo8+1-b13
25-Apr-2017 13:00:21.205 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log JVM Vendor:            Oracle Corporation
25-Apr-2017 13:00:21.206 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log CATALINA_BASE:         /usr/local/tomcat
25-Apr-2017 13:00:21.206 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log CATALINA_HOME:         /usr/local/tomcat
25-Apr-2017 13:00:21.208 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.util.logging.config.file=/usr/local/tomcat/conf/logging.properties
25-Apr-2017 13:00:21.209 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.util.logging.manager=org.apache.juli.ClassLoaderLogManager
25-Apr-2017 13:00:21.209 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djdk.tls.ephemeralDHKeySize=2048
25-Apr-2017 13:00:21.210 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.protocol.handler.pkgs=org.apache.catalina.webresources
25-Apr-2017 13:00:21.211 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Dcatalina.base=/usr/local/tomcat
25-Apr-2017 13:00:21.211 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Dcatalina.home=/usr/local/tomcat
25-Apr-2017 13:00:21.212 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.io.tmpdir=/usr/local/tomcat/temp
25-Apr-2017 13:00:21.213 INFO [main] org.apache.catalina.core.AprLifecycleListener.lifecycleEvent Loaded APR based Apache Tomcat Native library 1.2.12 using APR version 1.5.1.
25-Apr-2017 13:00:21.213 INFO [main] org.apache.catalina.core.AprLifecycleListener.lifecycleEvent APR capabilities: IPv6 [true], sendfile [true], accept filters [false], random [true].
25-Apr-2017 13:00:21.214 INFO [main] org.apache.catalina.core.AprLifecycleListener.lifecycleEvent APR/OpenSSL configuration: useAprConnector [false], useOpenSSL [true]
25-Apr-2017 13:00:21.225 INFO [main] org.apache.catalina.core.AprLifecycleListener.initializeSSL OpenSSL successfully initialized (OpenSSL 1.1.0e  16 Feb 2017)
25-Apr-2017 13:00:21.442 INFO [main] org.apache.coyote.AbstractProtocol.init Initializing ProtocolHandler ["http-nio-8080"]
25-Apr-2017 13:00:21.489 INFO [main] org.apache.tomcat.util.net.NioSelectorPool.getSharedSelector Using a shared selector for servlet write/read
25-Apr-2017 13:00:21.496 INFO [main] org.apache.coyote.AbstractProtocol.init Initializing ProtocolHandler ["ajp-nio-8009"]
25-Apr-2017 13:00:21.498 INFO [main] org.apache.tomcat.util.net.NioSelectorPool.getSharedSelector Using a shared selector for servlet write/read
25-Apr-2017 13:00:21.500 INFO [main] org.apache.catalina.startup.Catalina.load Initialization processed in 1286 ms
25-Apr-2017 13:00:21.576 INFO [main] org.apache.catalina.core.StandardService.startInternal Starting service Catalina
25-Apr-2017 13:00:21.577 INFO [main] org.apache.catalina.core.StandardEngine.startInternal Starting Servlet Engine: Apache Tomcat/8.5.14
25-Apr-2017 13:00:21.628 INFO [localhost-startStop-1] org.apache.catalina.startup.HostConfig.deployDirectory Deploying web application directory /usr/local/tomcat/webapps/docs

^Croot@ird-6-0:~# docker start 4aba76e87bce9029dbd65f297cc1eb3f89886492e98b14134d04f7822a439a16
4aba76e87bce9029dbd65f297cc1eb3f89886492e98b14134d04f7822a439a16
root@ird-6-0:~# docker logs -f 4aba76e87bce9029dbd65f297cc1eb3f89886492e98b14134d04f7822a439a16
25-Apr-2017 12:59:07.490 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server version:        Apache Tomcat/8.5.14
25-Apr-2017 12:59:07.494 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server built:          Apr 13 2017 12:55:45 UTC
25-Apr-2017 12:59:07.494 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server number:         8.5.14.0
25-Apr-2017 12:59:07.495 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log OS Name:               Linux
25-Apr-2017 12:59:07.496 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log OS Version:            4.4.0-72-generic
25-Apr-2017 12:59:07.496 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Architecture:          amd64
25-Apr-2017 12:59:07.496 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Java Home:             /usr/lib/jvm/java-8-openjdk-amd64/jre
25-Apr-2017 12:59:07.497 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log JVM Version:           1.8.0_121-8u121-b13-1~bpo8+1-b13
25-Apr-2017 12:59:07.497 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log JVM Vendor:            Oracle Corporation
25-Apr-2017 12:59:07.498 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log CATALINA_BASE:         /usr/local/tomcat
25-Apr-2017 12:59:07.498 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log CATALINA_HOME:         /usr/local/tomcat
25-Apr-2017 12:59:07.501 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.util.logging.config.file=/usr/local/tomcat/conf/logging.properties
25-Apr-2017 12:59:07.501 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.util.logging.manager=org.apache.juli.ClassLoaderLogManager
25-Apr-2017 12:59:07.503 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djdk.tls.ephemeralDHKeySize=2048
25-Apr-2017 12:59:07.504 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.protocol.handler.pkgs=org.apache.catalina.webresources
25-Apr-2017 12:59:07.504 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Dcatalina.base=/usr/local/tomcat
25-Apr-2017 12:59:07.504 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Dcatalina.home=/usr/local/tomcat
25-Apr-2017 12:59:07.504 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.io.tmpdir=/usr/local/tomcat/temp
25-Apr-2017 12:59:07.505 INFO [main] org.apache.catalina.core.AprLifecycleListener.lifecycleEvent Loaded APR based Apache Tomcat Native library 1.2.12 using APR version 1.5.1.
25-Apr-2017 12:59:07.506 INFO [main] org.apache.catalina.core.AprLifecycleListener.lifecycleEvent APR capabilities: IPv6 [true], sendfile [true], accept filters [false], random [true].
25-Apr-2017 12:59:07.506 INFO [main] org.apache.catalina.core.AprLifecycleListener.lifecycleEvent APR/OpenSSL configuration: useAprConnector [false], useOpenSSL [true]
25-Apr-2017 12:59:07.518 INFO [main] org.apache.catalina.core.AprLifecycleListener.initializeSSL OpenSSL successfully initialized (OpenSSL 1.1.0e  16 Feb 2017)
25-Apr-2017 12:59:07.801 INFO [main] org.apache.coyote.AbstractProtocol.init Initializing ProtocolHandler ["http-nio-8080"]
25-Apr-2017 12:59:07.848 INFO [main] org.apache.tomcat.util.net.NioSelectorPool.getSharedSelector Using a shared selector for servlet write/read
25-Apr-2017 12:59:07.852 INFO [main] org.apache.coyote.AbstractProtocol.init Initializing ProtocolHandler ["ajp-nio-8009"]
25-Apr-2017 12:59:07.863 INFO [main] org.apache.tomcat.util.net.NioSelectorPool.getSharedSelector Using a shared selector for servlet write/read
25-Apr-2017 12:59:07.867 INFO [main] org.apache.catalina.startup.Catalina.load Initialization processed in 1305 ms
25-Apr-2017 12:59:07.908 INFO [main] org.apache.catalina.core.StandardService.startInternal Starting service Catalina
25-Apr-2017 12:59:07.909 INFO [main] org.apache.catalina.core.StandardEngine.startInternal Starting Servlet Engine: Apache Tomcat/8.5.14
25-Apr-2017 12:59:07.942 INFO [localhost-startStop-1] org.apache.catalina.startup.HostConfig.deployDirectory Deploying web application directory /usr/local/tomcat/webapps/docs
25-Apr-2017 13:00:21.193 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server version:        Apache Tomcat/8.5.14
25-Apr-2017 13:00:21.198 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server built:          Apr 13 2017 12:55:45 UTC
25-Apr-2017 13:00:21.200 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server number:         8.5.14.0
25-Apr-2017 13:00:21.200 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log OS Name:               Linux
25-Apr-2017 13:00:21.201 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log OS Version:            4.4.0-72-generic
25-Apr-2017 13:00:21.202 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Architecture:          amd64
25-Apr-2017 13:00:21.202 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Java Home:             /usr/lib/jvm/java-8-openjdk-amd64/jre
25-Apr-2017 13:00:21.205 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log JVM Version:           1.8.0_121-8u121-b13-1~bpo8+1-b13
25-Apr-2017 13:00:21.205 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log JVM Vendor:            Oracle Corporation
25-Apr-2017 13:00:21.206 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log CATALINA_BASE:         /usr/local/tomcat
25-Apr-2017 13:00:21.206 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log CATALINA_HOME:         /usr/local/tomcat
25-Apr-2017 13:00:21.208 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.util.logging.config.file=/usr/local/tomcat/conf/logging.properties
25-Apr-2017 13:00:21.209 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.util.logging.manager=org.apache.juli.ClassLoaderLogManager
25-Apr-2017 13:00:21.209 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djdk.tls.ephemeralDHKeySize=2048
25-Apr-2017 13:00:21.210 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.protocol.handler.pkgs=org.apache.catalina.webresources
25-Apr-2017 13:00:21.211 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Dcatalina.base=/usr/local/tomcat
25-Apr-2017 13:00:21.211 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Dcatalina.home=/usr/local/tomcat
25-Apr-2017 13:00:21.212 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.io.tmpdir=/usr/local/tomcat/temp
25-Apr-2017 13:00:21.213 INFO [main] org.apache.catalina.core.AprLifecycleListener.lifecycleEvent Loaded APR based Apache Tomcat Native library 1.2.12 using APR version 1.5.1.
25-Apr-2017 13:00:21.213 INFO [main] org.apache.catalina.core.AprLifecycleListener.lifecycleEvent APR capabilities: IPv6 [true], sendfile [true], accept filters [false], random [true].
25-Apr-2017 13:00:21.214 INFO [main] org.apache.catalina.core.AprLifecycleListener.lifecycleEvent APR/OpenSSL configuration: useAprConnector [false], useOpenSSL [true]
25-Apr-2017 13:00:21.225 INFO [main] org.apache.catalina.core.AprLifecycleListener.initializeSSL OpenSSL successfully initialized (OpenSSL 1.1.0e  16 Feb 2017)
25-Apr-2017 13:00:21.442 INFO [main] org.apache.coyote.AbstractProtocol.init Initializing ProtocolHandler ["http-nio-8080"]
25-Apr-2017 13:00:21.489 INFO [main] org.apache.tomcat.util.net.NioSelectorPool.getSharedSelector Using a shared selector for servlet write/read
25-Apr-2017 13:00:21.496 INFO [main] org.apache.coyote.AbstractProtocol.init Initializing ProtocolHandler ["ajp-nio-8009"]
25-Apr-2017 13:00:21.498 INFO [main] org.apache.tomcat.util.net.NioSelectorPool.getSharedSelector Using a shared selector for servlet write/read
25-Apr-2017 13:00:21.500 INFO [main] org.apache.catalina.startup.Catalina.load Initialization processed in 1286 ms
25-Apr-2017 13:00:21.576 INFO [main] org.apache.catalina.core.StandardService.startInternal Starting service Catalina
25-Apr-2017 13:00:21.577 INFO [main] org.apache.catalina.core.StandardEngine.startInternal Starting Servlet Engine: Apache Tomcat/8.5.14
25-Apr-2017 13:00:21.628 INFO [localhost-startStop-1] org.apache.catalina.startup.HostConfig.deployDirectory Deploying web application directory /usr/local/tomcat/webapps/docs
25-Apr-2017 13:02:54.363 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server version:        Apache Tomcat/8.5.14
25-Apr-2017 13:02:54.368 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server built:          Apr 13 2017 12:55:45 UTC
25-Apr-2017 13:02:54.369 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server number:         8.5.14.0
25-Apr-2017 13:02:54.369 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log OS Name:               Linux
25-Apr-2017 13:02:54.369 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log OS Version:            4.4.0-72-generic
25-Apr-2017 13:02:54.369 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Architecture:          amd64
25-Apr-2017 13:02:54.370 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Java Home:             /usr/lib/jvm/java-8-openjdk-amd64/jre
25-Apr-2017 13:02:54.370 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log JVM Version:           1.8.0_121-8u121-b13-1~bpo8+1-b13
25-Apr-2017 13:02:54.370 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log JVM Vendor:            Oracle Corporation
25-Apr-2017 13:02:54.370 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log CATALINA_BASE:         /usr/local/tomcat
25-Apr-2017 13:02:54.371 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log CATALINA_HOME:         /usr/local/tomcat
25-Apr-2017 13:02:54.373 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.util.logging.config.file=/usr/local/tomcat/conf/logging.properties
25-Apr-2017 13:02:54.374 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.util.logging.manager=org.apache.juli.ClassLoaderLogManager
25-Apr-2017 13:02:54.374 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djdk.tls.ephemeralDHKeySize=2048
25-Apr-2017 13:02:54.376 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.protocol.handler.pkgs=org.apache.catalina.webresources
25-Apr-2017 13:02:54.376 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Dcatalina.base=/usr/local/tomcat
25-Apr-2017 13:02:54.376 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Dcatalina.home=/usr/local/tomcat
25-Apr-2017 13:02:54.377 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.io.tmpdir=/usr/local/tomcat/temp
25-Apr-2017 13:02:54.377 INFO [main] org.apache.catalina.core.AprLifecycleListener.lifecycleEvent Loaded APR based Apache Tomcat Native library 1.2.12 using APR version 1.5.1.
25-Apr-2017 13:02:54.377 INFO [main] org.apache.catalina.core.AprLifecycleListener.lifecycleEvent APR capabilities: IPv6 [true], sendfile [true], accept filters [false], random [true].
25-Apr-2017 13:02:54.378 INFO [main] org.apache.catalina.core.AprLifecycleListener.lifecycleEvent APR/OpenSSL configuration: useAprConnector [false], useOpenSSL [true]
25-Apr-2017 13:02:54.386 INFO [main] org.apache.catalina.core.AprLifecycleListener.initializeSSL OpenSSL successfully initialized (OpenSSL 1.1.0e  16 Feb 2017)
25-Apr-2017 13:02:54.598 INFO [main] org.apache.coyote.AbstractProtocol.init Initializing ProtocolHandler ["http-nio-8080"]
25-Apr-2017 13:02:54.629 INFO [main] org.apache.tomcat.util.net.NioSelectorPool.getSharedSelector Using a shared selector for servlet write/read
25-Apr-2017 13:02:54.637 INFO [main] org.apache.coyote.AbstractProtocol.init Initializing ProtocolHandler ["ajp-nio-8009"]
25-Apr-2017 13:02:54.641 INFO [main] org.apache.tomcat.util.net.NioSelectorPool.getSharedSelector Using a shared selector for servlet write/read
25-Apr-2017 13:02:54.642 INFO [main] org.apache.catalina.startup.Catalina.load Initialization processed in 1280 ms
25-Apr-2017 13:02:54.681 INFO [main] org.apache.catalina.core.StandardService.startInternal Starting service Catalina
25-Apr-2017 13:02:54.681 INFO [main] org.apache.catalina.core.StandardEngine.startInternal Starting Servlet Engine: Apache Tomcat/8.5.14
25-Apr-2017 13:02:54.712 INFO [localhost-startStop-1] org.apache.catalina.startup.HostConfig.deployDirectory Deploying web application directory /usr/local/tomcat/webapps/docs
^C
root@ird-6-0:~# docker logs -f 4aba76e87bce9029dbd65f297cc1eb3f89886492e98b14134d04f7822a439a16
25-Apr-2017 12:59:07.490 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server version:        Apache Tomcat/8.5.14
25-Apr-2017 12:59:07.494 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server built:          Apr 13 2017 12:55:45 UTC
25-Apr-2017 12:59:07.494 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server number:         8.5.14.0
25-Apr-2017 12:59:07.495 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log OS Name:               Linux
25-Apr-2017 12:59:07.496 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log OS Version:            4.4.0-72-generic
25-Apr-2017 12:59:07.496 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Architecture:          amd64
25-Apr-2017 12:59:07.496 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Java Home:             /usr/lib/jvm/java-8-openjdk-amd64/jre
25-Apr-2017 12:59:07.497 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log JVM Version:           1.8.0_121-8u121-b13-1~bpo8+1-b13
25-Apr-2017 12:59:07.497 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log JVM Vendor:            Oracle Corporation
25-Apr-2017 12:59:07.498 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log CATALINA_BASE:         /usr/local/tomcat
25-Apr-2017 12:59:07.498 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log CATALINA_HOME:         /usr/local/tomcat
25-Apr-2017 12:59:07.501 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.util.logging.config.file=/usr/local/tomcat/conf/logging.properties
25-Apr-2017 12:59:07.501 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.util.logging.manager=org.apache.juli.ClassLoaderLogManager
25-Apr-2017 12:59:07.503 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djdk.tls.ephemeralDHKeySize=2048
25-Apr-2017 12:59:07.504 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.protocol.handler.pkgs=org.apache.catalina.webresources
25-Apr-2017 12:59:07.504 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Dcatalina.base=/usr/local/tomcat
25-Apr-2017 12:59:07.504 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Dcatalina.home=/usr/local/tomcat
25-Apr-2017 12:59:07.504 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.io.tmpdir=/usr/local/tomcat/temp
25-Apr-2017 12:59:07.505 INFO [main] org.apache.catalina.core.AprLifecycleListener.lifecycleEvent Loaded APR based Apache Tomcat Native library 1.2.12 using APR version 1.5.1.
25-Apr-2017 12:59:07.506 INFO [main] org.apache.catalina.core.AprLifecycleListener.lifecycleEvent APR capabilities: IPv6 [true], sendfile [true], accept filters [false], random [true].
25-Apr-2017 12:59:07.506 INFO [main] org.apache.catalina.core.AprLifecycleListener.lifecycleEvent APR/OpenSSL configuration: useAprConnector [false], useOpenSSL [true]
25-Apr-2017 12:59:07.518 INFO [main] org.apache.catalina.core.AprLifecycleListener.initializeSSL OpenSSL successfully initialized (OpenSSL 1.1.0e  16 Feb 2017)
25-Apr-2017 12:59:07.801 INFO [main] org.apache.coyote.AbstractProtocol.init Initializing ProtocolHandler ["http-nio-8080"]
25-Apr-2017 12:59:07.848 INFO [main] org.apache.tomcat.util.net.NioSelectorPool.getSharedSelector Using a shared selector for servlet write/read
25-Apr-2017 12:59:07.852 INFO [main] org.apache.coyote.AbstractProtocol.init Initializing ProtocolHandler ["ajp-nio-8009"]
25-Apr-2017 12:59:07.863 INFO [main] org.apache.tomcat.util.net.NioSelectorPool.getSharedSelector Using a shared selector for servlet write/read
25-Apr-2017 12:59:07.867 INFO [main] org.apache.catalina.startup.Catalina.load Initialization processed in 1305 ms
25-Apr-2017 12:59:07.908 INFO [main] org.apache.catalina.core.StandardService.startInternal Starting service Catalina
25-Apr-2017 12:59:07.909 INFO [main] org.apache.catalina.core.StandardEngine.startInternal Starting Servlet Engine: Apache Tomcat/8.5.14
25-Apr-2017 12:59:07.942 INFO [localhost-startStop-1] org.apache.catalina.startup.HostConfig.deployDirectory Deploying web application directory /usr/local/tomcat/webapps/docs
25-Apr-2017 13:00:21.193 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server version:        Apache Tomcat/8.5.14
25-Apr-2017 13:00:21.198 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server built:          Apr 13 2017 12:55:45 UTC
25-Apr-2017 13:00:21.200 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server number:         8.5.14.0
25-Apr-2017 13:00:21.200 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log OS Name:               Linux
25-Apr-2017 13:00:21.201 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log OS Version:            4.4.0-72-generic
25-Apr-2017 13:00:21.202 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Architecture:          amd64
25-Apr-2017 13:00:21.202 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Java Home:             /usr/lib/jvm/java-8-openjdk-amd64/jre
25-Apr-2017 13:00:21.205 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log JVM Version:           1.8.0_121-8u121-b13-1~bpo8+1-b13
25-Apr-2017 13:00:21.205 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log JVM Vendor:            Oracle Corporation
25-Apr-2017 13:00:21.206 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log CATALINA_BASE:         /usr/local/tomcat
25-Apr-2017 13:00:21.206 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log CATALINA_HOME:         /usr/local/tomcat
25-Apr-2017 13:00:21.208 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.util.logging.config.file=/usr/local/tomcat/conf/logging.properties
25-Apr-2017 13:00:21.209 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.util.logging.manager=org.apache.juli.ClassLoaderLogManager
25-Apr-2017 13:00:21.209 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djdk.tls.ephemeralDHKeySize=2048
25-Apr-2017 13:00:21.210 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.protocol.handler.pkgs=org.apache.catalina.webresources
25-Apr-2017 13:00:21.211 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Dcatalina.base=/usr/local/tomcat
25-Apr-2017 13:00:21.211 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Dcatalina.home=/usr/local/tomcat
25-Apr-2017 13:00:21.212 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.io.tmpdir=/usr/local/tomcat/temp
25-Apr-2017 13:00:21.213 INFO [main] org.apache.catalina.core.AprLifecycleListener.lifecycleEvent Loaded APR based Apache Tomcat Native library 1.2.12 using APR version 1.5.1.
25-Apr-2017 13:00:21.213 INFO [main] org.apache.catalina.core.AprLifecycleListener.lifecycleEvent APR capabilities: IPv6 [true], sendfile [true], accept filters [false], random [true].
25-Apr-2017 13:00:21.214 INFO [main] org.apache.catalina.core.AprLifecycleListener.lifecycleEvent APR/OpenSSL configuration: useAprConnector [false], useOpenSSL [true]
25-Apr-2017 13:00:21.225 INFO [main] org.apache.catalina.core.AprLifecycleListener.initializeSSL OpenSSL successfully initialized (OpenSSL 1.1.0e  16 Feb 2017)
25-Apr-2017 13:00:21.442 INFO [main] org.apache.coyote.AbstractProtocol.init Initializing ProtocolHandler ["http-nio-8080"]
25-Apr-2017 13:00:21.489 INFO [main] org.apache.tomcat.util.net.NioSelectorPool.getSharedSelector Using a shared selector for servlet write/read
25-Apr-2017 13:00:21.496 INFO [main] org.apache.coyote.AbstractProtocol.init Initializing ProtocolHandler ["ajp-nio-8009"]
25-Apr-2017 13:00:21.498 INFO [main] org.apache.tomcat.util.net.NioSelectorPool.getSharedSelector Using a shared selector for servlet write/read
25-Apr-2017 13:00:21.500 INFO [main] org.apache.catalina.startup.Catalina.load Initialization processed in 1286 ms
25-Apr-2017 13:00:21.576 INFO [main] org.apache.catalina.core.StandardService.startInternal Starting service Catalina
25-Apr-2017 13:00:21.577 INFO [main] org.apache.catalina.core.StandardEngine.startInternal Starting Servlet Engine: Apache Tomcat/8.5.14
25-Apr-2017 13:00:21.628 INFO [localhost-startStop-1] org.apache.catalina.startup.HostConfig.deployDirectory Deploying web application directory /usr/local/tomcat/webapps/docs
25-Apr-2017 13:02:54.363 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server version:        Apache Tomcat/8.5.14
25-Apr-2017 13:02:54.368 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server built:          Apr 13 2017 12:55:45 UTC
25-Apr-2017 13:02:54.369 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server number:         8.5.14.0
25-Apr-2017 13:02:54.369 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log OS Name:               Linux
25-Apr-2017 13:02:54.369 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log OS Version:            4.4.0-72-generic
25-Apr-2017 13:02:54.369 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Architecture:          amd64
25-Apr-2017 13:02:54.370 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Java Home:             /usr/lib/jvm/java-8-openjdk-amd64/jre
25-Apr-2017 13:02:54.370 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log JVM Version:           1.8.0_121-8u121-b13-1~bpo8+1-b13
25-Apr-2017 13:02:54.370 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log JVM Vendor:            Oracle Corporation
25-Apr-2017 13:02:54.370 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log CATALINA_BASE:         /usr/local/tomcat
25-Apr-2017 13:02:54.371 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log CATALINA_HOME:         /usr/local/tomcat
25-Apr-2017 13:02:54.373 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.util.logging.config.file=/usr/local/tomcat/conf/logging.properties
25-Apr-2017 13:02:54.374 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.util.logging.manager=org.apache.juli.ClassLoaderLogManager
25-Apr-2017 13:02:54.374 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djdk.tls.ephemeralDHKeySize=2048
25-Apr-2017 13:02:54.376 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.protocol.handler.pkgs=org.apache.catalina.webresources
25-Apr-2017 13:02:54.376 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Dcatalina.base=/usr/local/tomcat
25-Apr-2017 13:02:54.376 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Dcatalina.home=/usr/local/tomcat
25-Apr-2017 13:02:54.377 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.io.tmpdir=/usr/local/tomcat/temp
25-Apr-2017 13:02:54.377 INFO [main] org.apache.catalina.core.AprLifecycleListener.lifecycleEvent Loaded APR based Apache Tomcat Native library 1.2.12 using APR version 1.5.1.
25-Apr-2017 13:02:54.377 INFO [main] org.apache.catalina.core.AprLifecycleListener.lifecycleEvent APR capabilities: IPv6 [true], sendfile [true], accept filters [false], random [true].
25-Apr-2017 13:02:54.378 INFO [main] org.apache.catalina.core.AprLifecycleListener.lifecycleEvent APR/OpenSSL configuration: useAprConnector [false], useOpenSSL [true]
25-Apr-2017 13:02:54.386 INFO [main] org.apache.catalina.core.AprLifecycleListener.initializeSSL OpenSSL successfully initialized (OpenSSL 1.1.0e  16 Feb 2017)
25-Apr-2017 13:02:54.598 INFO [main] org.apache.coyote.AbstractProtocol.init Initializing ProtocolHandler ["http-nio-8080"]
25-Apr-2017 13:02:54.629 INFO [main] org.apache.tomcat.util.net.NioSelectorPool.getSharedSelector Using a shared selector for servlet write/read
25-Apr-2017 13:02:54.637 INFO [main] org.apache.coyote.AbstractProtocol.init Initializing ProtocolHandler ["ajp-nio-8009"]
25-Apr-2017 13:02:54.641 INFO [main] org.apache.tomcat.util.net.NioSelectorPool.getSharedSelector Using a shared selector for servlet write/read
25-Apr-2017 13:02:54.642 INFO [main] org.apache.catalina.startup.Catalina.load Initialization processed in 1280 ms
25-Apr-2017 13:02:54.681 INFO [main] org.apache.catalina.core.StandardService.startInternal Starting service Catalina
25-Apr-2017 13:02:54.681 INFO [main] org.apache.catalina.core.StandardEngine.startInternal Starting Servlet Engine: Apache Tomcat/8.5.14
25-Apr-2017 13:02:54.712 INFO [localhost-startStop-1] org.apache.catalina.startup.HostConfig.deployDirectory Deploying web application directory /usr/local/tomcat/webapps/docs
^Z
[2]+  Stopped                 docker logs -f 4aba76e87bce9029dbd65f297cc1eb3f89886492e98b14134d04f7822a439a16
root@ird-6-0:~# docker logs -f 4aba76e87bce9029dbd65f297cc1eb3f89886492e98b14134d04f7822a439a16
25-Apr-2017 12:59:07.490 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server version:        Apache Tomcat/8.5.14
25-Apr-2017 12:59:07.494 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server built:          Apr 13 2017 12:55:45 UTC
25-Apr-2017 12:59:07.494 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server number:         8.5.14.0
25-Apr-2017 12:59:07.495 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log OS Name:               Linux
25-Apr-2017 12:59:07.496 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log OS Version:            4.4.0-72-generic
25-Apr-2017 12:59:07.496 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Architecture:          amd64
25-Apr-2017 12:59:07.496 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Java Home:             /usr/lib/jvm/java-8-openjdk-amd64/jre
25-Apr-2017 12:59:07.497 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log JVM Version:           1.8.0_121-8u121-b13-1~bpo8+1-b13
25-Apr-2017 12:59:07.497 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log JVM Vendor:            Oracle Corporation
25-Apr-2017 12:59:07.498 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log CATALINA_BASE:         /usr/local/tomcat
25-Apr-2017 12:59:07.498 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log CATALINA_HOME:         /usr/local/tomcat
25-Apr-2017 12:59:07.501 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.util.logging.config.file=/usr/local/tomcat/conf/logging.properties
25-Apr-2017 12:59:07.501 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.util.logging.manager=org.apache.juli.ClassLoaderLogManager
25-Apr-2017 12:59:07.503 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djdk.tls.ephemeralDHKeySize=2048
25-Apr-2017 12:59:07.504 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.protocol.handler.pkgs=org.apache.catalina.webresources
25-Apr-2017 12:59:07.504 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Dcatalina.base=/usr/local/tomcat
25-Apr-2017 12:59:07.504 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Dcatalina.home=/usr/local/tomcat
25-Apr-2017 12:59:07.504 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.io.tmpdir=/usr/local/tomcat/temp
25-Apr-2017 12:59:07.505 INFO [main] org.apache.catalina.core.AprLifecycleListener.lifecycleEvent Loaded APR based Apache Tomcat Native library 1.2.12 using APR version 1.5.1.
25-Apr-2017 12:59:07.506 INFO [main] org.apache.catalina.core.AprLifecycleListener.lifecycleEvent APR capabilities: IPv6 [true], sendfile [true], accept filters [false], random [true].
25-Apr-2017 12:59:07.506 INFO [main] org.apache.catalina.core.AprLifecycleListener.lifecycleEvent APR/OpenSSL configuration: useAprConnector [false], useOpenSSL [true]
25-Apr-2017 12:59:07.518 INFO [main] org.apache.catalina.core.AprLifecycleListener.initializeSSL OpenSSL successfully initialized (OpenSSL 1.1.0e  16 Feb 2017)
25-Apr-2017 12:59:07.801 INFO [main] org.apache.coyote.AbstractProtocol.init Initializing ProtocolHandler ["http-nio-8080"]
25-Apr-2017 12:59:07.848 INFO [main] org.apache.tomcat.util.net.NioSelectorPool.getSharedSelector Using a shared selector for servlet write/read
25-Apr-2017 12:59:07.852 INFO [main] org.apache.coyote.AbstractProtocol.init Initializing ProtocolHandler ["ajp-nio-8009"]
25-Apr-2017 12:59:07.863 INFO [main] org.apache.tomcat.util.net.NioSelectorPool.getSharedSelector Using a shared selector for servlet write/read
25-Apr-2017 12:59:07.867 INFO [main] org.apache.catalina.startup.Catalina.load Initialization processed in 1305 ms
25-Apr-2017 12:59:07.908 INFO [main] org.apache.catalina.core.StandardService.startInternal Starting service Catalina
25-Apr-2017 12:59:07.909 INFO [main] org.apache.catalina.core.StandardEngine.startInternal Starting Servlet Engine: Apache Tomcat/8.5.14
25-Apr-2017 12:59:07.942 INFO [localhost-startStop-1] org.apache.catalina.startup.HostConfig.deployDirectory Deploying web application directory /usr/local/tomcat/webapps/docs
25-Apr-2017 13:00:21.193 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server version:        Apache Tomcat/8.5.14
25-Apr-2017 13:00:21.198 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server built:          Apr 13 2017 12:55:45 UTC
25-Apr-2017 13:00:21.200 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server number:         8.5.14.0
25-Apr-2017 13:00:21.200 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log OS Name:               Linux
25-Apr-2017 13:00:21.201 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log OS Version:            4.4.0-72-generic
25-Apr-2017 13:00:21.202 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Architecture:          amd64
25-Apr-2017 13:00:21.202 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Java Home:             /usr/lib/jvm/java-8-openjdk-amd64/jre
25-Apr-2017 13:00:21.205 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log JVM Version:           1.8.0_121-8u121-b13-1~bpo8+1-b13
25-Apr-2017 13:00:21.205 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log JVM Vendor:            Oracle Corporation
25-Apr-2017 13:00:21.206 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log CATALINA_BASE:         /usr/local/tomcat
25-Apr-2017 13:00:21.206 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log CATALINA_HOME:         /usr/local/tomcat
25-Apr-2017 13:00:21.208 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.util.logging.config.file=/usr/local/tomcat/conf/logging.properties
25-Apr-2017 13:00:21.209 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.util.logging.manager=org.apache.juli.ClassLoaderLogManager
25-Apr-2017 13:00:21.209 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djdk.tls.ephemeralDHKeySize=2048
25-Apr-2017 13:00:21.210 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.protocol.handler.pkgs=org.apache.catalina.webresources
25-Apr-2017 13:00:21.211 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Dcatalina.base=/usr/local/tomcat
25-Apr-2017 13:00:21.211 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Dcatalina.home=/usr/local/tomcat
25-Apr-2017 13:00:21.212 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.io.tmpdir=/usr/local/tomcat/temp
25-Apr-2017 13:00:21.213 INFO [main] org.apache.catalina.core.AprLifecycleListener.lifecycleEvent Loaded APR based Apache Tomcat Native library 1.2.12 using APR version 1.5.1.
25-Apr-2017 13:00:21.213 INFO [main] org.apache.catalina.core.AprLifecycleListener.lifecycleEvent APR capabilities: IPv6 [true], sendfile [true], accept filters [false], random [true].
25-Apr-2017 13:00:21.214 INFO [main] org.apache.catalina.core.AprLifecycleListener.lifecycleEvent APR/OpenSSL configuration: useAprConnector [false], useOpenSSL [true]
25-Apr-2017 13:00:21.225 INFO [main] org.apache.catalina.core.AprLifecycleListener.initializeSSL OpenSSL successfully initialized (OpenSSL 1.1.0e  16 Feb 2017)
25-Apr-2017 13:00:21.442 INFO [main] org.apache.coyote.AbstractProtocol.init Initializing ProtocolHandler ["http-nio-8080"]
25-Apr-2017 13:00:21.489 INFO [main] org.apache.tomcat.util.net.NioSelectorPool.getSharedSelector Using a shared selector for servlet write/read
25-Apr-2017 13:00:21.496 INFO [main] org.apache.coyote.AbstractProtocol.init Initializing ProtocolHandler ["ajp-nio-8009"]
25-Apr-2017 13:00:21.498 INFO [main] org.apache.tomcat.util.net.NioSelectorPool.getSharedSelector Using a shared selector for servlet write/read
25-Apr-2017 13:00:21.500 INFO [main] org.apache.catalina.startup.Catalina.load Initialization processed in 1286 ms
25-Apr-2017 13:00:21.576 INFO [main] org.apache.catalina.core.StandardService.startInternal Starting service Catalina
25-Apr-2017 13:00:21.577 INFO [main] org.apache.catalina.core.StandardEngine.startInternal Starting Servlet Engine: Apache Tomcat/8.5.14
25-Apr-2017 13:00:21.628 INFO [localhost-startStop-1] org.apache.catalina.startup.HostConfig.deployDirectory Deploying web application directory /usr/local/tomcat/webapps/docs
25-Apr-2017 13:02:54.363 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server version:        Apache Tomcat/8.5.14
25-Apr-2017 13:02:54.368 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server built:          Apr 13 2017 12:55:45 UTC
25-Apr-2017 13:02:54.369 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Server number:         8.5.14.0
25-Apr-2017 13:02:54.369 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log OS Name:               Linux
25-Apr-2017 13:02:54.369 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log OS Version:            4.4.0-72-generic
25-Apr-2017 13:02:54.369 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Architecture:          amd64
25-Apr-2017 13:02:54.370 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Java Home:             /usr/lib/jvm/java-8-openjdk-amd64/jre
25-Apr-2017 13:02:54.370 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log JVM Version:           1.8.0_121-8u121-b13-1~bpo8+1-b13
25-Apr-2017 13:02:54.370 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log JVM Vendor:            Oracle Corporation
25-Apr-2017 13:02:54.370 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log CATALINA_BASE:         /usr/local/tomcat
25-Apr-2017 13:02:54.371 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log CATALINA_HOME:         /usr/local/tomcat
25-Apr-2017 13:02:54.373 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.util.logging.config.file=/usr/local/tomcat/conf/logging.properties
25-Apr-2017 13:02:54.374 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.util.logging.manager=org.apache.juli.ClassLoaderLogManager
25-Apr-2017 13:02:54.374 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djdk.tls.ephemeralDHKeySize=2048
25-Apr-2017 13:02:54.376 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.protocol.handler.pkgs=org.apache.catalina.webresources
25-Apr-2017 13:02:54.376 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Dcatalina.base=/usr/local/tomcat
25-Apr-2017 13:02:54.376 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Dcatalina.home=/usr/local/tomcat
25-Apr-2017 13:02:54.377 INFO [main] org.apache.catalina.startup.VersionLoggerListener.log Command line argument: -Djava.io.tmpdir=/usr/local/tomcat/temp
25-Apr-2017 13:02:54.377 INFO [main] org.apache.catalina.core.AprLifecycleListener.lifecycleEvent Loaded APR based Apache Tomcat Native library 1.2.12 using APR version 1.5.1.
25-Apr-2017 13:02:54.377 INFO [main] org.apache.catalina.core.AprLifecycleListener.lifecycleEvent APR capabilities: IPv6 [true], sendfile [true], accept filters [false], random [true].
25-Apr-2017 13:02:54.378 INFO [main] org.apache.catalina.core.AprLifecycleListener.lifecycleEvent APR/OpenSSL configuration: useAprConnector [false], useOpenSSL [true]
25-Apr-2017 13:02:54.386 INFO [main] org.apache.catalina.core.AprLifecycleListener.initializeSSL OpenSSL successfully initialized (OpenSSL 1.1.0e  16 Feb 2017)
25-Apr-2017 13:02:54.598 INFO [main] org.apache.coyote.AbstractProtocol.init Initializing ProtocolHandler ["http-nio-8080"]
25-Apr-2017 13:02:54.629 INFO [main] org.apache.tomcat.util.net.NioSelectorPool.getSharedSelector Using a shared selector for servlet write/read
25-Apr-2017 13:02:54.637 INFO [main] org.apache.coyote.AbstractProtocol.init Initializing ProtocolHandler ["ajp-nio-8009"]
25-Apr-2017 13:02:54.641 INFO [main] org.apache.tomcat.util.net.NioSelectorPool.getSharedSelector Using a shared selector for servlet write/read
25-Apr-2017 13:02:54.642 INFO [main] org.apache.catalina.startup.Catalina.load Initialization processed in 1280 ms
25-Apr-2017 13:02:54.681 INFO [main] org.apache.catalina.core.StandardService.startInternal Starting service Catalina
25-Apr-2017 13:02:54.681 INFO [main] org.apache.catalina.core.StandardEngine.startInternal Starting Servlet Engine: Apache Tomcat/8.5.14
25-Apr-2017 13:02:54.712 INFO [localhost-startStop-1] org.apache.catalina.startup.HostConfig.deployDirectory Deploying web application directory /usr/local/tomcat/webapps/docs
^Z
[3]+  Stopped                 docker logs -f 4aba76e87bce9029dbd65f297cc1eb3f89886492e98b14134d04f7822a439a16
root@ird-6-0:~# docker logs --tail 10 -f 4aba76e87bce9029dbd65f297cc1eb3f89886492e98b14134d04f7822a439a16
25-Apr-2017 13:02:54.378 INFO [main] org.apache.catalina.core.AprLifecycleListener.lifecycleEvent APR/OpenSSL configuration: useAprConnector [false], useOpenSSL [true]
25-Apr-2017 13:02:54.386 INFO [main] org.apache.catalina.core.AprLifecycleListener.initializeSSL OpenSSL successfully initialized (OpenSSL 1.1.0e  16 Feb 2017)
25-Apr-2017 13:02:54.598 INFO [main] org.apache.coyote.AbstractProtocol.init Initializing ProtocolHandler ["http-nio-8080"]
25-Apr-2017 13:02:54.629 INFO [main] org.apache.tomcat.util.net.NioSelectorPool.getSharedSelector Using a shared selector for servlet write/read
25-Apr-2017 13:02:54.637 INFO [main] org.apache.coyote.AbstractProtocol.init Initializing ProtocolHandler ["ajp-nio-8009"]
25-Apr-2017 13:02:54.641 INFO [main] org.apache.tomcat.util.net.NioSelectorPool.getSharedSelector Using a shared selector for servlet write/read
25-Apr-2017 13:02:54.642 INFO [main] org.apache.catalina.startup.Catalina.load Initialization processed in 1280 ms
25-Apr-2017 13:02:54.681 INFO [main] org.apache.catalina.core.StandardService.startInternal Starting service Catalina
25-Apr-2017 13:02:54.681 INFO [main] org.apache.catalina.core.StandardEngine.startInternal Starting Servlet Engine: Apache Tomcat/8.5.14
25-Apr-2017 13:02:54.712 INFO [localhost-startStop-1] org.apache.catalina.startup.HostConfig.deployDirectory Deploying web application directory /usr/local/tomcat/webapps/docs
^Z
[4]+  Stopped                 docker logs --tail 10 -f 4aba76e87bce9029dbd65f297cc1eb3f89886492e98b14134d04f7822a439a16
root@ird-6-0:~# docker ps
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
4aba76e87bce        tomcat              "catalina.sh run"   6 minutes ago       Up 2 minutes        8080/tcp            determined_kilby
cfde79d01b56        ubuntu:latest       "bash"              38 minutes ago      Up 38 minutes                           flamboyant_agnesi
3ab87f074a5e        ubuntu:latest       "bash"              2 hours ago         Up 2 hours                              relaxed_banach
root@ird-6-0:~# docker ps
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
4aba76e87bce        tomcat              "catalina.sh run"   6 minutes ago       Up 2 minutes        8080/tcp            determined_kilby
cfde79d01b56        ubuntu:latest       "bash"              38 minutes ago      Up 38 minutes                           flamboyant_agnesi
3ab87f074a5e        ubuntu:latest       "bash"              2 hours ago         Up 2 hours                              relaxed_banach
root@ird-6-0:~# docker inspect 4aba76e87bce 
[
    {
        "Id": "4aba76e87bce9029dbd65f297cc1eb3f89886492e98b14134d04f7822a439a16",
        "Created": "2017-04-25T12:59:05.647558942Z",
        "Path": "catalina.sh",
        "Args": [
            "run"
        ],
        "State": {
            "Status": "running",
            "Running": true,
            "Paused": false,
            "Restarting": false,
            "OOMKilled": false,
            "Dead": false,
            "Pid": 5741,
            "ExitCode": 0,
            "Error": "",
            "StartedAt": "2017-04-25T13:02:52.851230908Z",
            "FinishedAt": "2017-04-25T13:00:50.479530312Z"
        },
        "Image": "sha256:1f6eab5f63d36f66115d723f85e3140b1b5068ffe3c66a5e83a727d836990394",
        "ResolvConfPath": "/var/lib/docker/containers/4aba76e87bce9029dbd65f297cc1eb3f89886492e98b14134d04f7822a439a16/resolv.conf",
        "HostnamePath": "/var/lib/docker/containers/4aba76e87bce9029dbd65f297cc1eb3f89886492e98b14134d04f7822a439a16/hostname",
        "HostsPath": "/var/lib/docker/containers/4aba76e87bce9029dbd65f297cc1eb3f89886492e98b14134d04f7822a439a16/hosts",
        "LogPath": "/var/lib/docker/containers/4aba76e87bce9029dbd65f297cc1eb3f89886492e98b14134d04f7822a439a16/4aba76e87bce9029dbd65f297cc1eb3f89886492e98b14134d04f7822a439a16-json.log",
        "Name": "/determined_kilby",
        "RestartCount": 0,
        "Driver": "aufs",
        "MountLabel": "",
        "ProcessLabel": "",
        "AppArmorProfile": "docker-default",
        "ExecIDs": null,
        "HostConfig": {
            "Binds": null,
            "ContainerIDFile": "",
            "LogConfig": {
                "Type": "json-file",
                "Config": {}
            },
            "NetworkMode": "default",
            "PortBindings": {},
            "RestartPolicy": {
                "Name": "no",
                "MaximumRetryCount": 0
            },
            "AutoRemove": false,
            "VolumeDriver": "",
            "VolumesFrom": null,
            "CapAdd": null,
            "CapDrop": null,
            "Dns": [],
            "DnsOptions": [],
            "DnsSearch": [],
            "ExtraHosts": null,
            "GroupAdd": null,
            "IpcMode": "",
            "Cgroup": "",
            "Links": null,
            "OomScoreAdj": 0,
            "PidMode": "",
            "Privileged": false,
            "PublishAllPorts": false,
            "ReadonlyRootfs": false,
            "SecurityOpt": null,
            "UTSMode": "",
            "UsernsMode": "",
            "ShmSize": 67108864,
            "Runtime": "runc",
            "ConsoleSize": [
                0,
                0
            ],
            "Isolation": "",
            "CpuShares": 0,
            "Memory": 0,
            "NanoCpus": 0,
            "CgroupParent": "",
            "BlkioWeight": 0,
            "BlkioWeightDevice": null,
            "BlkioDeviceReadBps": null,
            "BlkioDeviceWriteBps": null,
            "BlkioDeviceReadIOps": null,
            "BlkioDeviceWriteIOps": null,
            "CpuPeriod": 0,
            "CpuQuota": 0,
            "CpuRealtimePeriod": 0,
            "CpuRealtimeRuntime": 0,
            "CpusetCpus": "",
            "CpusetMems": "",
            "Devices": [],
            "DeviceCgroupRules": null,
            "DiskQuota": 0,
            "KernelMemory": 0,
            "MemoryReservation": 0,
            "MemorySwap": 0,
            "MemorySwappiness": -1,
            "OomKillDisable": false,
            "PidsLimit": 0,
            "Ulimits": null,
            "CpuCount": 0,
            "CpuPercent": 0,
            "IOMaximumIOps": 0,
            "IOMaximumBandwidth": 0
        },
        "GraphDriver": {
            "Data": null,
            "Name": "aufs"
        },
        "Mounts": [],
        "Config": {
            "Hostname": "4aba76e87bce",
            "Domainname": "",
            "User": "",
            "AttachStdin": false,
            "AttachStdout": false,
            "AttachStderr": false,
            "ExposedPorts": {
                "8080/tcp": {}
            },
            "Tty": false,
            "OpenStdin": false,
            "StdinOnce": false,
            "Env": [
                "PATH=/usr/local/tomcat/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin",
                "LANG=C.UTF-8",
                "JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64/jre",
                "JAVA_VERSION=8u121",
                "JAVA_DEBIAN_VERSION=8u121-b13-1~bpo8+1",
                "CA_CERTIFICATES_JAVA_VERSION=20161107~bpo8+1",
                "CATALINA_HOME=/usr/local/tomcat",
                "TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib",
                "LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib",
                "OPENSSL_VERSION=1.1.0e-1",
                "GPG_KEYS=05AB33110949707C93A279E3D3EFE6B686867BA6 07E48665A34DCAFAE522E5E6266191C37C037D42 47309207D818FFD8DCD3F83F1931D684307A10A5 541FBE7D8F78B25E055DDEE13C370389288584E7 61B832AC2F1C5A90F0F9B00A1C506407564C17A3 713DA88BE50911535FE716F5208B0AB1D63011C7 79F7026C690BAA50B92CD8B66A3AD3F4F22C4FED 9BA44C2621385CB966EBA586F72C284D731FABEE A27677289986DB50844682F8ACB77FC2E86E29AC A9C5DF4D22E99998D9875A5110C01C5A2F6059E7 DCFD35E0BF8CA7344752DE8B6FB21E8933C60243 F3A04C595DB5B6A5F1ECA43E3B7BBB100D811BBE F7DA48BB64BCB84ECBA7EE6935CD23C10D498E23",
                "TOMCAT_MAJOR=8",
                "TOMCAT_VERSION=8.5.14",
                "TOMCAT_TGZ_URL=https://www.apache.org/dyn/closer.cgi?action=download&filename=tomcat/tomcat-8/v8.5.14/bin/apache-tomcat-8.5.14.tar.gz",
                "TOMCAT_ASC_URL=https://www.apache.org/dist/tomcat/tomcat-8/v8.5.14/bin/apache-tomcat-8.5.14.tar.gz.asc"
            ],
            "Cmd": [
                "catalina.sh",
                "run"
            ],
            "ArgsEscaped": true,
            "Image": "tomcat",
            "Volumes": null,
            "WorkingDir": "/usr/local/tomcat",
            "Entrypoint": null,
            "OnBuild": null,
            "Labels": {}
        },
        "NetworkSettings": {
            "Bridge": "",
            "SandboxID": "1b773719eb15f8f5b6a2bee89e85847a926623a803528d1a94acd4f8078bb073",
            "HairpinMode": false,
            "LinkLocalIPv6Address": "",
            "LinkLocalIPv6PrefixLen": 0,
            "Ports": {
                "8080/tcp": null
            },
            "SandboxKey": "/var/run/docker/netns/1b773719eb15",
            "SecondaryIPAddresses": null,
            "SecondaryIPv6Addresses": null,
            "EndpointID": "2335e75f75c2f19dbc6f6a43c66dcd433789f511c84a45b911667e4c539d5e2e",
            "Gateway": "172.17.0.1",
            "GlobalIPv6Address": "",
            "GlobalIPv6PrefixLen": 0,
            "IPAddress": "172.17.0.3",
            "IPPrefixLen": 16,
            "IPv6Gateway": "",
            "MacAddress": "02:42:ac:11:00:03",
            "Networks": {
                "bridge": {
                    "IPAMConfig": null,
                    "Links": null,
                    "Aliases": null,
                    "NetworkID": "bb54616150c984116cc181e8c7a34dee298c66dd1621e08901a603e0b5c6a042",
                    "EndpointID": "2335e75f75c2f19dbc6f6a43c66dcd433789f511c84a45b911667e4c539d5e2e",
                    "Gateway": "172.17.0.1",
                    "IPAddress": "172.17.0.3",
                    "IPPrefixLen": 16,
                    "IPv6Gateway": "",
                    "GlobalIPv6Address": "",
                    "GlobalIPv6PrefixLen": 0,
                    "MacAddress": "02:42:ac:11:00:03"
                }
            }
        }
    }
]
root@ird-6-0:~# docker inspect 4aba76e87bce | grep "IPAddress
> "
[
    {
        "Id": "4aba76e87bce9029dbd65f297cc1eb3f89886492e98b14134d04f7822a439a16",
        "Created": "2017-04-25T12:59:05.647558942Z",
        "Path": "catalina.sh",
        "Args": [
            "run"
        ],
        "State": {
            "Status": "running",
            "Running": true,
            "Paused": false,
            "Restarting": false,
            "OOMKilled": false,
            "Dead": false,
            "Pid": 5741,
            "ExitCode": 0,
            "Error": "",
            "StartedAt": "2017-04-25T13:02:52.851230908Z",
            "FinishedAt": "2017-04-25T13:00:50.479530312Z"
        },
        "Image": "sha256:1f6eab5f63d36f66115d723f85e3140b1b5068ffe3c66a5e83a727d836990394",
        "ResolvConfPath": "/var/lib/docker/containers/4aba76e87bce9029dbd65f297cc1eb3f89886492e98b14134d04f7822a439a16/resolv.conf",
        "HostnamePath": "/var/lib/docker/containers/4aba76e87bce9029dbd65f297cc1eb3f89886492e98b14134d04f7822a439a16/hostname",
        "HostsPath": "/var/lib/docker/containers/4aba76e87bce9029dbd65f297cc1eb3f89886492e98b14134d04f7822a439a16/hosts",
        "LogPath": "/var/lib/docker/containers/4aba76e87bce9029dbd65f297cc1eb3f89886492e98b14134d04f7822a439a16/4aba76e87bce9029dbd65f297cc1eb3f89886492e98b14134d04f7822a439a16-json.log",
        "Name": "/determined_kilby",
        "RestartCount": 0,
        "Driver": "aufs",
        "MountLabel": "",
        "ProcessLabel": "",
        "AppArmorProfile": "docker-default",
        "ExecIDs": null,
        "HostConfig": {
            "Binds": null,
            "ContainerIDFile": "",
            "LogConfig": {
                "Type": "json-file",
                "Config": {}
            },
            "NetworkMode": "default",
            "PortBindings": {},
            "RestartPolicy": {
                "Name": "no",
                "MaximumRetryCount": 0
            },
            "AutoRemove": false,
            "VolumeDriver": "",
            "VolumesFrom": null,
            "CapAdd": null,
            "CapDrop": null,
            "Dns": [],
            "DnsOptions": [],
            "DnsSearch": [],
            "ExtraHosts": null,
            "GroupAdd": null,
            "IpcMode": "",
            "Cgroup": "",
            "Links": null,
            "OomScoreAdj": 0,
            "PidMode": "",
            "Privileged": false,
            "PublishAllPorts": false,
            "ReadonlyRootfs": false,
            "SecurityOpt": null,
            "UTSMode": "",
            "UsernsMode": "",
            "ShmSize": 67108864,
            "Runtime": "runc",
            "ConsoleSize": [
                0,
                0
            ],
            "Isolation": "",
            "CpuShares": 0,
            "Memory": 0,
            "NanoCpus": 0,
            "CgroupParent": "",
            "BlkioWeight": 0,
            "BlkioWeightDevice": null,
            "BlkioDeviceReadBps": null,
            "BlkioDeviceWriteBps": null,
            "BlkioDeviceReadIOps": null,
            "BlkioDeviceWriteIOps": null,
            "CpuPeriod": 0,
            "CpuQuota": 0,
            "CpuRealtimePeriod": 0,
            "CpuRealtimeRuntime": 0,
            "CpusetCpus": "",
            "CpusetMems": "",
            "Devices": [],
            "DeviceCgroupRules": null,
            "DiskQuota": 0,
            "KernelMemory": 0,
            "MemoryReservation": 0,
            "MemorySwap": 0,
            "MemorySwappiness": -1,
            "OomKillDisable": false,
            "PidsLimit": 0,
            "Ulimits": null,
            "CpuCount": 0,
            "CpuPercent": 0,
            "IOMaximumIOps": 0,
            "IOMaximumBandwidth": 0
        },
        "GraphDriver": {
            "Data": null,
            "Name": "aufs"
        },
        "Mounts": [],
        "Config": {
            "Hostname": "4aba76e87bce",
            "Domainname": "",
            "User": "",
            "AttachStdin": false,
            "AttachStdout": false,
            "AttachStderr": false,
            "ExposedPorts": {
                "8080/tcp": {}
            },
            "Tty": false,
            "OpenStdin": false,
            "StdinOnce": false,
            "Env": [
                "PATH=/usr/local/tomcat/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin",
                "LANG=C.UTF-8",
                "JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64/jre",
                "JAVA_VERSION=8u121",
                "JAVA_DEBIAN_VERSION=8u121-b13-1~bpo8+1",
                "CA_CERTIFICATES_JAVA_VERSION=20161107~bpo8+1",
                "CATALINA_HOME=/usr/local/tomcat",
                "TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib",
                "LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib",
                "OPENSSL_VERSION=1.1.0e-1",
                "GPG_KEYS=05AB33110949707C93A279E3D3EFE6B686867BA6 07E48665A34DCAFAE522E5E6266191C37C037D42 47309207D818FFD8DCD3F83F1931D684307A10A5 541FBE7D8F78B25E055DDEE13C370389288584E7 61B832AC2F1C5A90F0F9B00A1C506407564C17A3 713DA88BE50911535FE716F5208B0AB1D63011C7 79F7026C690BAA50B92CD8B66A3AD3F4F22C4FED 9BA44C2621385CB966EBA586F72C284D731FABEE A27677289986DB50844682F8ACB77FC2E86E29AC A9C5DF4D22E99998D9875A5110C01C5A2F6059E7 DCFD35E0BF8CA7344752DE8B6FB21E8933C60243 F3A04C595DB5B6A5F1ECA43E3B7BBB100D811BBE F7DA48BB64BCB84ECBA7EE6935CD23C10D498E23",
                "TOMCAT_MAJOR=8",
                "TOMCAT_VERSION=8.5.14",
                "TOMCAT_TGZ_URL=https://www.apache.org/dyn/closer.cgi?action=download&filename=tomcat/tomcat-8/v8.5.14/bin/apache-tomcat-8.5.14.tar.gz",
                "TOMCAT_ASC_URL=https://www.apache.org/dist/tomcat/tomcat-8/v8.5.14/bin/apache-tomcat-8.5.14.tar.gz.asc"
            ],
            "Cmd": [
                "catalina.sh",
                "run"
            ],
            "ArgsEscaped": true,
            "Image": "tomcat",
            "Volumes": null,
            "WorkingDir": "/usr/local/tomcat",
            "Entrypoint": null,
            "OnBuild": null,
            "Labels": {}
        },
        "NetworkSettings": {
            "Bridge": "",
            "SandboxID": "1b773719eb15f8f5b6a2bee89e85847a926623a803528d1a94acd4f8078bb073",
            "HairpinMode": false,
            "LinkLocalIPv6Address": "",
            "LinkLocalIPv6PrefixLen": 0,
            "Ports": {
                "8080/tcp": null
            },
            "SandboxKey": "/var/run/docker/netns/1b773719eb15",
            "SecondaryIPAddresses": null,
            "SecondaryIPv6Addresses": null,
            "EndpointID": "2335e75f75c2f19dbc6f6a43c66dcd433789f511c84a45b911667e4c539d5e2e",
            "Gateway": "172.17.0.1",
            "GlobalIPv6Address": "",
            "GlobalIPv6PrefixLen": 0,
            "IPAddress": "172.17.0.3",
            "IPPrefixLen": 16,
            "IPv6Gateway": "",
            "MacAddress": "02:42:ac:11:00:03",
            "Networks": {
                "bridge": {
                    "IPAMConfig": null,
                    "Links": null,
                    "Aliases": null,
                    "NetworkID": "bb54616150c984116cc181e8c7a34dee298c66dd1621e08901a603e0b5c6a042",
                    "EndpointID": "2335e75f75c2f19dbc6f6a43c66dcd433789f511c84a45b911667e4c539d5e2e",
                    "Gateway": "172.17.0.1",
                    "IPAddress": "172.17.0.3",
                    "IPPrefixLen": 16,
                    "IPv6Gateway": "",
                    "GlobalIPv6Address": "",
                    "GlobalIPv6PrefixLen": 0,
                    "MacAddress": "02:42:ac:11:00:03"
                }
            }
        }
    }
]
root@ird-6-0:~#
```
```ruby root@ird-6-0:~# docker inspect  4aba76e87bce 
[
    {
        "Id": "4aba76e87bce9029dbd65f297cc1eb3f89886492e98b14134d04f7822a439a16",
        "Created": "2017-04-25T12:59:05.647558942Z",
        "Path": "catalina.sh",
        "Args": [
            "run"
        ],
        "State": {
            "Status": "running",
            "Running": true,
            "Paused": false,
            "Restarting": false,
            "OOMKilled": false,
            "Dead": false,
            "Pid": 5741,
            "ExitCode": 0,
            "Error": "",
            "StartedAt": "2017-04-25T13:02:52.851230908Z",
            "FinishedAt": "2017-04-25T13:00:50.479530312Z"
        },
        "Image": "sha256:1f6eab5f63d36f66115d723f85e3140b1b5068ffe3c66a5e83a727d836990394",
        "ResolvConfPath": "/var/lib/docker/containers/4aba76e87bce9029dbd65f297cc1eb3f89886492e98b14134d04f7822a439a16/resolv.conf",
        "HostnamePath": "/var/lib/docker/containers/4aba76e87bce9029dbd65f297cc1eb3f89886492e98b14134d04f7822a439a16/hostname",
        "HostsPath": "/var/lib/docker/containers/4aba76e87bce9029dbd65f297cc1eb3f89886492e98b14134d04f7822a439a16/hosts",
        "LogPath": "/var/lib/docker/containers/4aba76e87bce9029dbd65f297cc1eb3f89886492e98b14134d04f7822a439a16/4aba76e87bce9029dbd65f297cc1eb3f89886492e98b14134d04f7822a439a16-json.log",
        "Name": "/determined_kilby",
        "RestartCount": 0,
        "Driver": "aufs",
        "MountLabel": "",
        "ProcessLabel": "",
        "AppArmorProfile": "docker-default",
        "ExecIDs": null,
        "HostConfig": {
            "Binds": null,
            "ContainerIDFile": "",
            "LogConfig": {
                "Type": "json-file",
                "Config": {}
            },
            "NetworkMode": "default",
            "PortBindings": {},
            "RestartPolicy": {
                "Name": "no",
                "MaximumRetryCount": 0
            },
            "AutoRemove": false,
            "VolumeDriver": "",
            "VolumesFrom": null,
            "CapAdd": null,
            "CapDrop": null,
            "Dns": [],
            "DnsOptions": [],
            "DnsSearch": [],
            "ExtraHosts": null,
            "GroupAdd": null,
            "IpcMode": "",
            "Cgroup": "",
            "Links": null,
            "OomScoreAdj": 0,
            "PidMode": "",
            "Privileged": false,
            "PublishAllPorts": false,
            "ReadonlyRootfs": false,
            "SecurityOpt": null,
            "UTSMode": "",
            "UsernsMode": "",
            "ShmSize": 67108864,
            "Runtime": "runc",
            "ConsoleSize": [
                0,
                0
            ],
            "Isolation": "",
            "CpuShares": 0,
            "Memory": 0,
            "NanoCpus": 0,
            "CgroupParent": "",
            "BlkioWeight": 0,
            "BlkioWeightDevice": null,
            "BlkioDeviceReadBps": null,
            "BlkioDeviceWriteBps": null,
            "BlkioDeviceReadIOps": null,
            "BlkioDeviceWriteIOps": null,
            "CpuPeriod": 0,
            "CpuQuota": 0,
            "CpuRealtimePeriod": 0,
            "CpuRealtimeRuntime": 0,
            "CpusetCpus": "",
            "CpusetMems": "",
            "Devices": [],
            "DeviceCgroupRules": null,
            "DiskQuota": 0,
            "KernelMemory": 0,
            "MemoryReservation": 0,
            "MemorySwap": 0,
            "MemorySwappiness": -1,
            "OomKillDisable": false,
            "PidsLimit": 0,
            "Ulimits": null,
            "CpuCount": 0,
            "CpuPercent": 0,
            "IOMaximumIOps": 0,
            "IOMaximumBandwidth": 0
        },
        "GraphDriver": {
            "Data": null,
            "Name": "aufs"
        },
        "Mounts": [],
        "Config": {
            "Hostname": "4aba76e87bce",
            "Domainname": "",
            "User": "",
            "AttachStdin": false,
            "AttachStdout": false,
            "AttachStderr": false,
            "ExposedPorts": {
                "8080/tcp": {}
            },
            "Tty": false,
            "OpenStdin": false,
            "StdinOnce": false,
            "Env": [
                "PATH=/usr/local/tomcat/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin",
                "LANG=C.UTF-8",
                "JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64/jre",
                "JAVA_VERSION=8u121",
                "JAVA_DEBIAN_VERSION=8u121-b13-1~bpo8+1",
                "CA_CERTIFICATES_JAVA_VERSION=20161107~bpo8+1",
                "CATALINA_HOME=/usr/local/tomcat",
                "TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib",
                "LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib",
                "OPENSSL_VERSION=1.1.0e-1",
                "GPG_KEYS=05AB33110949707C93A279E3D3EFE6B686867BA6 07E48665A34DCAFAE522E5E6266191C37C037D42 47309207D818FFD8DCD3F83F1931D684307A10A5 541FBE7D8F78B25E055DDEE13C370389288584E7 61B832AC2F1C5A90F0F9B00A1C506407564C17A3 713DA88BE50911535FE716F5208B0AB1D63011C7 79F7026C690BAA50B92CD8B66A3AD3F4F22C4FED 9BA44C2621385CB966EBA586F72C284D731FABEE A27677289986DB50844682F8ACB77FC2E86E29AC A9C5DF4D22E99998D9875A5110C01C5A2F6059E7 DCFD35E0BF8CA7344752DE8B6FB21E8933C60243 F3A04C595DB5B6A5F1ECA43E3B7BBB100D811BBE F7DA48BB64BCB84ECBA7EE6935CD23C10D498E23",
                "TOMCAT_MAJOR=8",
                "TOMCAT_VERSION=8.5.14",
                "TOMCAT_TGZ_URL=https://www.apache.org/dyn/closer.cgi?action=download&filename=tomcat/tomcat-8/v8.5.14/bin/apache-tomcat-8.5.14.tar.gz",
                "TOMCAT_ASC_URL=https://www.apache.org/dist/tomcat/tomcat-8/v8.5.14/bin/apache-tomcat-8.5.14.tar.gz.asc"
            ],
            "Cmd": [
                "catalina.sh",
                "run"
            ],
            "ArgsEscaped": true,
            "Image": "tomcat",
            "Volumes": null,
            "WorkingDir": "/usr/local/tomcat",
            "Entrypoint": null,
            "OnBuild": null,
            "Labels": {}
        },
        "NetworkSettings": {
            "Bridge": "",
            "SandboxID": "1b773719eb15f8f5b6a2bee89e85847a926623a803528d1a94acd4f8078bb073",
            "HairpinMode": false,
            "LinkLocalIPv6Address": "",
            "LinkLocalIPv6PrefixLen": 0,
            "Ports": {
                "8080/tcp": null
            },
            "SandboxKey": "/var/run/docker/netns/1b773719eb15",
            "SecondaryIPAddresses": null,
            "SecondaryIPv6Addresses": null,
            "EndpointID": "2335e75f75c2f19dbc6f6a43c66dcd433789f511c84a45b911667e4c539d5e2e",
            "Gateway": "172.17.0.1",
            "GlobalIPv6Address": "",
            "GlobalIPv6PrefixLen": 0,
            "IPAddress": "172.17.0.3",
            "IPPrefixLen": 16,
            "IPv6Gateway": "",
            "MacAddress": "02:42:ac:11:00:03",
            "Networks": {
                "bridge": {
                    "IPAMConfig": null,
                    "Links": null,
                    "Aliases": null,
                    "NetworkID": "bb54616150c984116cc181e8c7a34dee298c66dd1621e08901a603e0b5c6a042",
                    "EndpointID": "2335e75f75c2f19dbc6f6a43c66dcd433789f511c84a45b911667e4c539d5e2e",
                    "Gateway": "172.17.0.1",
                    "IPAddress": "172.17.0.3",
                    "IPPrefixLen": 16,
                    "IPv6Gateway": "",
                    "GlobalIPv6Address": "",
                    "GlobalIPv6PrefixLen": 0,
                    "MacAddress": "02:42:ac:11:00:03"
                }
            }
        }
    }
]
root@ird-6-0:~# docker inspect --format='{{json.State}}' 4aba76e87bce 

Template parsing error: template: :1:2: executing "" at <json>: wrong number of args for json: want 1 got 0
root@ird-6-0:~# docker inspect --format='{{json.State.pid}}' 4aba76e87bce 

Template parsing error: template: :1:2: executing "" at <json>: wrong number of args for json: want 1 got 0
root@ird-6-0:~# docker inspect --format='{{json .Config}}' 4aba76e87bce 
{"Hostname":"4aba76e87bce","Domainname":"","User":"","AttachStdin":false,"AttachStdout":false,"AttachStderr":false,"ExposedPorts":{"8080/tcp":{}},"Tty":false,"OpenStdin":false,"StdinOnce":false,"Env":["PATH=/usr/local/tomcat/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin","LANG=C.UTF-8","JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64/jre","JAVA_VERSION=8u121","JAVA_DEBIAN_VERSION=8u121-b13-1~bpo8+1","CA_CERTIFICATES_JAVA_VERSION=20161107~bpo8+1","CATALINA_HOME=/usr/local/tomcat","TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib","LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib","OPENSSL_VERSION=1.1.0e-1","GPG_KEYS=05AB33110949707C93A279E3D3EFE6B686867BA6 07E48665A34DCAFAE522E5E6266191C37C037D42 47309207D818FFD8DCD3F83F1931D684307A10A5 541FBE7D8F78B25E055DDEE13C370389288584E7 61B832AC2F1C5A90F0F9B00A1C506407564C17A3 713DA88BE50911535FE716F5208B0AB1D63011C7 79F7026C690BAA50B92CD8B66A3AD3F4F22C4FED 9BA44C2621385CB966EBA586F72C284D731FABEE A27677289986DB50844682F8ACB77FC2E86E29AC A9C5DF4D22E99998D9875A5110C01C5A2F6059E7 DCFD35E0BF8CA7344752DE8B6FB21E8933C60243 F3A04C595DB5B6A5F1ECA43E3B7BBB100D811BBE F7DA48BB64BCB84ECBA7EE6935CD23C10D498E23","TOMCAT_MAJOR=8","TOMCAT_VERSION=8.5.14","TOMCAT_TGZ_URL=https://www.apache.org/dyn/closer.cgi?action=download\u0026filename=tomcat/tomcat-8/v8.5.14/bin/apache-tomcat-8.5.14.tar.gz","TOMCAT_ASC_URL=https://www.apache.org/dist/tomcat/tomcat-8/v8.5.14/bin/apache-tomcat-8.5.14.tar.gz.asc"],"Cmd":["catalina.sh","run"],"ArgsEscaped":true,"Image":"tomcat","Volumes":null,"WorkingDir":"/usr/local/tomcat","Entrypoint":null,"OnBuild":null,"Labels":{}}
root@ird-6-0:~# docker inspect --format='{{.Config}}' 4aba76e87bce 
{4aba76e87bce   false false false map[8080/tcp:{}] false false false [PATH=/usr/local/tomcat/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin LANG=C.UTF-8 JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64/jre JAVA_VERSION=8u121 JAVA_DEBIAN_VERSION=8u121-b13-1~bpo8+1 CA_CERTIFICATES_JAVA_VERSION=20161107~bpo8+1 CATALINA_HOME=/usr/local/tomcat TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib OPENSSL_VERSION=1.1.0e-1 GPG_KEYS=05AB33110949707C93A279E3D3EFE6B686867BA6 07E48665A34DCAFAE522E5E6266191C37C037D42 47309207D818FFD8DCD3F83F1931D684307A10A5 541FBE7D8F78B25E055DDEE13C370389288584E7 61B832AC2F1C5A90F0F9B00A1C506407564C17A3 713DA88BE50911535FE716F5208B0AB1D63011C7 79F7026C690BAA50B92CD8B66A3AD3F4F22C4FED 9BA44C2621385CB966EBA586F72C284D731FABEE A27677289986DB50844682F8ACB77FC2E86E29AC A9C5DF4D22E99998D9875A5110C01C5A2F6059E7 DCFD35E0BF8CA7344752DE8B6FB21E8933C60243 F3A04C595DB5B6A5F1ECA43E3B7BBB100D811BBE F7DA48BB64BCB84ECBA7EE6935CD23C10D498E23 TOMCAT_MAJOR=8 TOMCAT_VERSION=8.5.14 TOMCAT_TGZ_URL=https://www.apache.org/dyn/closer.cgi?action=download&filename=tomcat/tomcat-8/v8.5.14/bin/apache-tomcat-8.5.14.tar.gz TOMCAT_ASC_URL=https://www.apache.org/dist/tomcat/tomcat-8/v8.5.14/bin/apache-tomcat-8.5.14.tar.gz.asc] [catalina.sh run] <nil> true tomcat map[] /usr/local/tomcat [] false  [] map[]  <nil> []}
root@ird-6-0:~# 
root@ird-6-0:~# 
root@ird-6-0:~# 
root@ird-6-0:~# docker inspect --format='{{.Config}}' 4aba76e87bce 
{4aba76e87bce   false false false map[8080/tcp:{}] false false false [PATH=/usr/local/tomcat/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin LANG=C.UTF-8 JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64/jre JAVA_VERSION=8u121 JAVA_DEBIAN_VERSION=8u121-b13-1~bpo8+1 CA_CERTIFICATES_JAVA_VERSION=20161107~bpo8+1 CATALINA_HOME=/usr/local/tomcat TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib OPENSSL_VERSION=1.1.0e-1 GPG_KEYS=05AB33110949707C93A279E3D3EFE6B686867BA6 07E48665A34DCAFAE522E5E6266191C37C037D42 47309207D818FFD8DCD3F83F1931D684307A10A5 541FBE7D8F78B25E055DDEE13C370389288584E7 61B832AC2F1C5A90F0F9B00A1C506407564C17A3 713DA88BE50911535FE716F5208B0AB1D63011C7 79F7026C690BAA50B92CD8B66A3AD3F4F22C4FED 9BA44C2621385CB966EBA586F72C284D731FABEE A27677289986DB50844682F8ACB77FC2E86E29AC A9C5DF4D22E99998D9875A5110C01C5A2F6059E7 DCFD35E0BF8CA7344752DE8B6FB21E8933C60243 F3A04C595DB5B6A5F1ECA43E3B7BBB100D811BBE F7DA48BB64BCB84ECBA7EE6935CD23C10D498E23 TOMCAT_MAJOR=8 TOMCAT_VERSION=8.5.14 TOMCAT_TGZ_URL=https://www.apache.org/dyn/closer.cgi?action=download&filename=tomcat/tomcat-8/v8.5.14/bin/apache-tomcat-8.5.14.tar.gz TOMCAT_ASC_URL=https://www.apache.org/dist/tomcat/tomcat-8/v8.5.14/bin/apache-tomcat-8.5.14.tar.gz.asc] [catalina.sh run] <nil> true tomcat map[] /usr/local/tomcat [] false  [] map[]  <nil> []}
root@ird-6-0:~# 
root@ird-6-0:~# 
root@ird-6-0:~# 
root@ird-6-0:~# 
root@ird-6-0:~# docker inspect --format='{{json .Config}}' 4aba76e87bce 
{"Hostname":"4aba76e87bce","Domainname":"","User":"","AttachStdin":false,"AttachStdout":false,"AttachStderr":false,"ExposedPorts":{"8080/tcp":{}},"Tty":false,"OpenStdin":false,"StdinOnce":false,"Env":["PATH=/usr/local/tomcat/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin","LANG=C.UTF-8","JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64/jre","JAVA_VERSION=8u121","JAVA_DEBIAN_VERSION=8u121-b13-1~bpo8+1","CA_CERTIFICATES_JAVA_VERSION=20161107~bpo8+1","CATALINA_HOME=/usr/local/tomcat","TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib","LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib","OPENSSL_VERSION=1.1.0e-1","GPG_KEYS=05AB33110949707C93A279E3D3EFE6B686867BA6 07E48665A34DCAFAE522E5E6266191C37C037D42 47309207D818FFD8DCD3F83F1931D684307A10A5 541FBE7D8F78B25E055DDEE13C370389288584E7 61B832AC2F1C5A90F0F9B00A1C506407564C17A3 713DA88BE50911535FE716F5208B0AB1D63011C7 79F7026C690BAA50B92CD8B66A3AD3F4F22C4FED 9BA44C2621385CB966EBA586F72C284D731FABEE A27677289986DB50844682F8ACB77FC2E86E29AC A9C5DF4D22E99998D9875A5110C01C5A2F6059E7 DCFD35E0BF8CA7344752DE8B6FB21E8933C60243 F3A04C595DB5B6A5F1ECA43E3B7BBB100D811BBE F7DA48BB64BCB84ECBA7EE6935CD23C10D498E23","TOMCAT_MAJOR=8","TOMCAT_VERSION=8.5.14","TOMCAT_TGZ_URL=https://www.apache.org/dyn/closer.cgi?action=download\u0026filename=tomcat/tomcat-8/v8.5.14/bin/apache-tomcat-8.5.14.tar.gz","TOMCAT_ASC_URL=https://www.apache.org/dist/tomcat/tomcat-8/v8.5.14/bin/apache-tomcat-8.5.14.tar.gz.asc"],"Cmd":["catalina.sh","run"],"ArgsEscaped":true,"Image":"tomcat","Volumes":null,"WorkingDir":"/usr/local/tomcat","Entrypoint":null,"OnBuild":null,"Labels":{}}
```

### to clean

```ruby
root@ird-6-0:~# docker ps -a
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS                         PORTS               NAMES
4aba76e87bce        tomcat              "catalina.sh run"        17 minutes ago      Up 13 minutes                  8080/tcp            determined_kilby
7c3ff65d2d45        ubuntu:14.04        "ping 127.0.0.1 -c..."   24 minutes ago      Exited (0) 22 minutes ago                          wonderful_cray
6eab29ee4ca0        ubuntu:14.04        "ping 127.0.0.1 -c 50"   33 minutes ago      Exited (0) 32 minutes ago                          quizzical_northcutt
f52b385dc1b5        ubuntu:14.04        "ping 127.0.0.1 -c 50"   33 minutes ago      Exited (0) 32 minutes ago                          adoring_dubinsky
5f3934ef5c97        ubuntu:latest       "ping 127.0.0.1 -c 50"   33 minutes ago      Created                                            youthful_carson
4fab6f1e4d59        ubuntu:14.04        "ping 127.0.0.1 -c 50"   34 minutes ago      Exited (0) 33 minutes ago                          compassionate_sammet
385307d90b44        ubuntu:14.04        "ping 127.0.0.1 -c 50"   36 minutes ago      Exited (0) 35 minutes ago                          pedantic_hermann
4b8f17028ed9        ubuntu:latest       "ping 127.0.0.1 -c 50"   36 minutes ago      Created                                            angry_mclean
cfde79d01b56        ubuntu:latest       "bash"                   About an hour ago   Up About an hour                                   flamboyant_agnesi
bb5e2700e883        nginx               "nginx -g 'daemon ..."   About an hour ago   Exited (0) 17 minutes ago                          cranky_fermat
6d17a98cace1        centos:7            "ping 127.0.0.1 -c 50"   About an hour ago   Exited (0) About an hour ago                       wizardly_noether
73e9f15a3481        centos:7            "ping 127.0.0.1 -c 50"   About an hour ago   Exited (0) About an hour ago                       vibrant_lichterman
d9fb65e39bbd        ubuntu:14.04        "echo 'Hello world'"     About an hour ago   Exited (0) About an hour ago                       tender_shaw
3ab87f074a5e        ubuntu:latest       "bash"                   2 hours ago         Up 2 hours                                         relaxed_banach
46341dc98559        ubuntu:latest       "bash"                   2 hours ago         Exited (0) 2 hours ago                             amazing_franklin
b60639a139f1        ubuntu:latest       "bash"                   2 hours ago         Exited (0) 2 hours ago                             frosty_darwin
c7f596997107        ubuntu:14.04        "echo 'Hello world'"     3 hours ago         Exited (0) 3 hours ago                             gracious_wozniak
8500fd529452        ubuntu:14.04        "ps -ef"                 3 hours ago         Exited (0) 3 hours ago                             wonderful_archimedes
2285688a10fd        ubuntu:14.04        "echo 'Hello world'"     3 hours ago         Exited (0) 3 hours ago                             unruffled_bose
root@ird-6-0:~# docker rm -f $(docker ps -aq)
4aba76e87bce
7c3ff65d2d45
6eab29ee4ca0
f52b385dc1b5
5f3934ef5c97
4fab6f1e4d59
385307d90b44
4b8f17028ed9
cfde79d01b56
bb5e2700e883
6d17a98cace1
73e9f15a3481
d9fb65e39bbd
3ab87f074a5e
46341dc98559
b60639a139f1
c7f596997107
8500fd529452
2285688a10fd
root@ird-6-0:~# docker ps -a
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
root@ird-6-0:~# 

docker ps --filter='status=exited'
docker rm <container-id>
docker rm $(docker ps -ql) #running
#Delete all stopped containers 
docker rm $(docker ps -aq)

docker prune
````

http:/ip:32769
## Url

https://hub.docker.com/
