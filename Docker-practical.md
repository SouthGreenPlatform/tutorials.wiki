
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
root@ird-6-0:~# docker ps -a
CONTAINER ID        IMAGE               COMMAND                CREATED             STATUS                         PORTS               NAMES
d9fb65e39bbd        ubuntu:14.04        "echo 'Hello world'"   3 minutes ago       Exited (0) 3 minutes ago                           tender_shaw
3ab87f074a5e        ubuntu:latest       "bash"                 About an hour ago   Up About an hour                                   relaxed_banach
46341dc98559        ubuntu:latest       "bash"                 About an hour ago   Exited (0) About an hour ago                       amazing_franklin
b60639a139f1        ubuntu:latest       "bash"                 About an hour ago   Exited (0) About an hour ago                       frosty_darwin
c7f596997107        ubuntu:14.04        "echo 'Hello world'"   About an hour ago   Exited (0) About an hour ago                       gracious_wozniak
8500fd529452        ubuntu:14.04        "ps -ef"               About an hour ago   Exited (0) About an hour ago                       wonderful_archimedes
2285688a10fd        ubuntu:14.04        "echo 'Hello world'"   About an hour ago   Exited (0) About an hour ago                       unruffled_bose
root@ird-6-0:~# docker ps -a --no-trunk
unknown flag: --no-trunk
See 'docker ps --help'.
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
root@ird-6-0:~# docker --filter running
unknown flag: --filter
See 'docker --help'.

Usage:	docker COMMAND

A self-sufficient runtime for containers

Options:
      --config string      Location of client config files (default "/root/.docker")
  -D, --debug              Enable debug mode
      --help               Print usage
  -H, --host list          Daemon socket(s) to connect to (default [])
  -l, --log-level string   Set the logging level ("debug"|"info"|"warn"|"error"|"fatal") (default "info")
      --tls                Use TLS; implied by --tlsverify
      --tlscacert string   Trust certs signed only by this CA (default "/root/.docker/ca.pem")
      --tlscert string     Path to TLS certificate file (default "/root/.docker/cert.pem")
      --tlskey string      Path to TLS key file (default "/root/.docker/key.pem")
      --tlsverify          Use TLS and verify the remote
  -v, --version            Print version information and quit

Management Commands:
  checkpoint  Manage checkpoints
  container   Manage containers
  image       Manage images
  network     Manage networks
  node        Manage Swarm nodes
  plugin      Manage plugins
  secret      Manage Docker secrets
  service     Manage services
  stack       Manage Docker stacks
  swarm       Manage Swarm
  system      Manage Docker
  volume      Manage volumes

Commands:
  attach      Attach to a running container
  build       Build an image from a Dockerfile
  commit      Create a new image from a container's changes
  cp          Copy files/folders between a container and the local filesystem
  create      Create a new container
  deploy      Deploy a new stack or update an existing stack
  diff        Inspect changes to files or directories on a container's filesystem
  events      Get real time events from the server
  exec        Run a command in a running container
  export      Export a container's filesystem as a tar archive
  history     Show the history of an image
  images      List images
  import      Import the contents from a tarball to create a filesystem image
  info        Display system-wide information
  inspect     Return low-level information on Docker objects
  kill        Kill one or more running containers
  load        Load an image from a tar archive or STDIN
  login       Log in to a Docker registry
  logout      Log out from a Docker registry
  logs        Fetch the logs of a container
  pause       Pause all processes within one or more containers
  port        List port mappings or a specific mapping for the container
  ps          List containers
  pull        Pull an image or a repository from a registry
  push        Push an image or a repository to a registry
  rename      Rename a container
  restart     Restart one or more containers
  rm          Remove one or more containers
  rmi         Remove one or more images
  run         Run a command in a new container
  save        Save one or more images to a tar archive (streamed to STDOUT by default)
  search      Search the Docker Hub for images
  start       Start one or more stopped containers
  stats       Display a live stream of container(s) resource usage statistics
  stop        Stop one or more running containers
  tag         Create a tag TARGET_IMAGE that refers to SOURCE_IMAGE
  top         Display the running processes of a container
  unpause     Unpause all processes within one or more containers
  update      Update configuration of one or more containers
  version     Show the Docker version information
  wait        Block until one or more containers stop, then print their exit codes

Run 'docker COMMAND --help' for more information on a command.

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
```

http:/ip:32769
## Url

https://hub.docker.com/
