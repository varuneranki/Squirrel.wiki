# Docker - must-have for SQUIRREL

![Docker_logo](https://upload.wikimedia.org/wikipedia/commons/7/79/Docker_%28container_engine%29_logo.png)

## General information

You can read the [Wikipedia entry](https://de.wikipedia.org/wiki/Docker_(Software))!

In general, for us (Windows user), Docker creates a Virtual machine with Linux-OS and with that Docker simulates different Containers (VM). So, in the end, you'll have a bunch of running computers on your computer, that communicate with each other. And why we need that? Well, students are not rich and we've not lots of computers - but e.g. Google (and his crawlers components run on different machines). And if you think about our test examples, where we create different endpoints... so, it's obvious that we need lots of computers... and that we can do with virtual machines. Docker meets our requirements in a good way because here you can create easily VMs (containers) from images [we do it often] and it's no problem to have several VMs running on one single Lap-Top. With Hyper-V alone mostly you'll get trouble if you want to start a second VM!

### Communication

~~In SQUIRREL, all messages between the container should go over the **rabbit**.~~ The rabbit is only a message queue withe Java serialization. You can imagine that like the post service DHL: you put a Java class into a package, the rabbit carries the package to the endpoint and in the end, the receiver has the same Java object. Other ways to communicate is via HTTP (if you want to access with a Browser, you need a [port](https://github.com/ph1l1pF/Squirrel_Subgroup_Final/wiki/Docker#build-a-container-vm-from-image)) or some other API. Note, that Docker puts all container if you don't define a network on your own, in the same network. You can access the container in the network by calling them by name!

## How to: SQUIRREL, IntelliJ and Docker

1. Start Docker (this takes some minutes)
1. Go into our SQUIRREL project (see the Dockerfile)
1. Create the main image: `docker build -t squirrel.`
1. Compile your code (IntelliJ - build)
1. build the working java executable file for the main Container: `mvn clean package shade:shade -U -DskipTests -Dmaven.javadoc.skip=true`
1. Execute SQUIRREL with docker-compose-simulation-scenario1.yml with the help of our SQUIRREL image: `docker-compose -f docker-compose-simulation-scenario1.yml up`
1. (only in Windows): you will ask to share (file access), accept it. Docker will create some formulas, where you must type in your username and Windows login password. Do it!
1. wait
1. after that, you can execute: `docker-compose -f docker-compose-simulation-scenario1.yml down`
1. (Quit Docker)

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

***

## By the way... how to set up a Web Service by hand with cmd

We decided, that Glassfish is fine...

### Get the image

`docker pull oracle/glassfish`

Control it with `docker image ls`

### Build a container (VM from image)

`docker run -d -ti -p 4848:4848 -p 8080:8080 oracle/glassfish` (maybe, you must `docker container start CONTAINER_ID`)

Control it with `docker ps -a` (see the CONTAINER ID)

Now you can see the default page in [localhost:8080](localhost:8080/) (admin: https://localhost:4848/)

#### Helpful commands

- `docker container top CONTAINER_ID`
- `docker container port CONTAINER_ID`
- `docker container exec CONTAINER_ID [ls|...]`
  - List all commands: `docker container exec CONTAINER_ID ls ./bin/ -alh`

### "Hello World"  (add a new page)

1. Find out, where the root is: `docker container exec CONTAINER_ID find / -name index.html` (e.g.: glassfish5/glassfish/domains/domain1/docroot/)
   (Read the first lines to ensure you're right:  `docker container exec 551f0d55eb16 head glassfish5/glassfish/domains/domain1/docroot/index.html`)
1. Create your costum web page, e.g.: `echo "Hello World">>hello.html`
1. Upload this web page: `docker container cp ./hello.html CONTAINER_ID:/glassfish5/glassfish/domains/domain1/docroot/`
1. Check your success with visiting [hello.html](http://localhost:8080/hello.html)

### Make it dynamic! (PHP feature - just in Java)

#### Flat approach

1. write a Java console application, that runs endless and writes the output periodically e.g. in hello.html or URI.xml
1. build an artefact > jar
1. copy the jar into the Container `docker container cp ...`
1. `docker container exec CONTAINER_ID java -jar [PATHFILE].jar [INPUTPARAMS_JAR]` or `docker container exec CONTAINER_ID jar [PATHFILE].jar [INPUTPARAMS_JAR]`
1. now you can reload/ access the periodically new content with Ajax (notice, that the main work will done on the client side - and all content is visible for all (no data protection))

#### Professional apprach: Webservice with REST

Some general links:

- [Why Glassfish is fine](https://stackoverflow.com/questions/23614238/deploying-simple-rest-example-on-glassfish-4-0#23615836)
- [Simple approach with maven](http://www.andygibson.net/blog/article/simple-restful-web-services-with-glassfish/)

***