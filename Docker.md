# Docker - must-have for SQUIRREL

![Docker_logo](https://upload.wikimedia.org/wikipedia/commons/7/79/Docker_%28container_engine%29_logo.png)

## General information

You can read the [Wikipedia entry](https://de.wikipedia.org/wiki/Docker_(Software))!

In general, for us (Windows user), Docker creates a Virtual machine with Linux-OS and with that Docker simulates different Containers (VM). So, in the end, you'll have a bunch of running computers on your computer, that communicate with each other. And why we need that? Well, students are not rich and we've not lots of computers - but e.g. Google (and his crawlers components run on different machines). And if you think about our test examples, where we create different endpoints... so, it's obvious that we need lots of computers... and that we can do with virtual machines. Docker meets our requirements in a good way because here you can create easily VMs (containers) from images [we do it often] and it's no problem to have several VMs running on one single Lap-Top. With Hyper-V alone mostly you'll get trouble if you want to start a second VM!

You can configure the execution of specific Docker containers cia the [yml-file](https://docs.docker.com/compose/compose-file/compose-file-v2/).

### Communication

~~In SQUIRREL, all messages between the container should go over the **rabbit**.~~ The rabbit is only a message queue withe Java serialization. You can imagine that like the post service DHL: you put a Java class into a package, the rabbit carries the package to the endpoint and in the end, the receiver has the same Java object. Other ways to communicate is via HTTP (if you want to access with a Browser, you need a [port](./Docker#build-a-container-vm-from-image)) or some other API. Note, that Docker puts all container if you don't define a network on your own, in the same network. You can access the container in the network by calling them by name!

## How to: SQUIRREL, IntelliJ and Docker

1. Start Docker (this takes some minutes)
1. Go into our SQUIRREL project (see the Dockerfile)
1. ~~if you're working in the Web branch, take care of the related projects, see this [Makefile](https://github.com/phhei/Squirrel-Webservice/blob/master/Makefile)!~~
1. build the working java executable file for the main Container: `mvn clean package shade:shade -U -DskipTests -Dmaven.javadoc.skip=true`
1. if you want to have a completely fresh execution later (_docker-compose_), go into your `[path_to_squirrel]\data\` and delete the content of all non-empty folders, especially of `rethinkdb` and `sparqlHost`
1. Create the main image: `docker build -t squirrel .`
1. in addition, if you're working with SPARQL and/ or Web, follow the [ReadMe](https://github.com/varunmaitreya/Squirrel/blob/master/README.md)
1. Execute SQUIRREL with docker-compose.yml with the help of our SQUIRREL image: `docker-compose -f docker-compose.yml up`
1. _(only in Windows)_: you will ask to share (file access), accept it. Docker will create some formulas, where you must type in your username and Windows login password. Do it (**only one time in the whole Windows life is sufficient**)
1. wait
1. after that, you can execute: `docker-compose -f docker-compose.yml down`
1. (Quit Docker)

**Hint**: time by time it's recommended because of the huge disk space waste of Docker to **reset** Docker to the state of a fresh installation.

With `docker ps -a`, you can see all your containers _(specific instances/ VMs)_. So, you can check if for example "docker-compose-simulation-scenario1.yml" creates all necessary containers.

You can see all your images _(image of a container)_ with `docker image ls`

Or you look into your IntelliJ:
![Docker-plugin in IntelliJ](https://philippheinisch.de/img/PG/docker_intelliJ.jpg)

### Troubleshooting Windows

#### My Container doesn't run!

In Windows, you have to be insecure
![Activate Expose daemon on tcp://localhost:2375 without TLS](https://philippheinisch.de/img/PG/docker_setting.jpg)
You can open the settings panel, of you go to the small icon bar in your Windows taskbar and rightclick on the Docker symbol > Settings. Here you can quit Docker, too.

#### Hyper-V, virtualization... Docker shows a strange error message during the starting process

Open the cmd with admin rights and type in: `bcdedit /set hypervisorlaunchtype Auto`. Reboot your PC then!

#### In IntelliJ I can not connect with Docker (JavaConnectionException)

[Install](https://docs.docker.com/docker-for-windows/install/#download-docker-for-windows) the stable version and start [Docker](https://docs.docker.com/docker-for-windows/) first! By the way, in Windows 10 Home Edition you have to use the Docker Toolbar, but Docker for Windows is better. So, upgrade your Windows-10-version (Pro)!

#### If I want to start my yml file (Docker), I get for each service (Container) this error message, e.g.: "ERROR: for rabbit  Cannot create container for service rabbit: Conflict. The container name "/rabbit" is already in use by container "008bbcc67c986766ce8ac58b4b7d5e701a707394badd423e"

Maybe you're in debugging mood and you started already your yml and want to start it again. **And you forgot to execute `docker-compose -f docker-compose-simulation-scenario1.yml down`.** In this case, you must clean up your Docker from the old (running) containers:

- Stop them: `docker container stop frontier rabbit squirrelsubgroupnew_rethinkdb_1 worker1 web NodeA NodeB NodeC`
- and remove: `docker container rm frontier rabbit squirrelsubgroupnew_rethinkdb_1 worker1 web NodeA NodeB NodeC`

#### Problem with the file `entrypoint.sh` while `docker-compose`

Error-message:
`/entrypoint.sh: line 1: syntax error near unexpected token $'\r''
/entrypoint.sh: line 1: function wait_for_it()`

Solution: Change the line separator to windows [In Intellij in the bottom-right corner switch to LF- Windows] in the .sh-files.

If it doesn't help and if you execute the docker commands in the internal IntelliJ console, switch to the Windows-cmd-console.

##### Another Problem with the file `entrypoint.sh` while `docker-compose` --> containers exit with code 2

![issue#2entrypoint.sh](https://s17.postimg.cc/7j5w326pb/issue2.png)
Solution: In the highlighted space Intellij gives suggestions just add those 

#### DTraceback (most recent call last)- error: failure in `compose\cli\main.py`? (`docker-compose`)

````sh
DTraceback (most recent call last)
File "docker-compose", line 6, in <module>
File "compose\cli\main.py", line 68, in main
````

The problem is the IntelliJ terminal in some versions of IntelliJ!. You can follow the issue at https://youtrack.jetbrains.com/issue/IDEA-181817

Solution: Open CMD, Power Shell or Git Bash to execute docker-compose up (to docker-compose down you can use IntelliJ terminal)

#### Problem during creating the main image - error : no matching manifest for windows/amd64 in the manifest list entries

If you have the problem `docker pull java:latest` will fail with the error, that it can't use Linux on Windows.

So, make sure that you use Linux containers in Docker. If not switch it back from Windows containers to Linux containers.

**Steps:** 

Right-click on the Docker symbol in Taskbar and select the option switch to Linux containers. 

![Screenshot](https://docs.docker.com/docker-for-windows/images/docker-menu-switch.png)