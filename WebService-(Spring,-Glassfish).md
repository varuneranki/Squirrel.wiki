# Web& Java

![Schema](https://docs.sitefinity.com/sf-images/default-source/developers-guide/webservicemodel.png?sfvrsn=0)

If you want to offer a service, that you can access with the browser, then you need a Web Server (Application Server) including a Web Service. There are different Server implementation out there (because you want not to program each time HTTP-request-queues and so on from your own) like Tomcat or [Glassfish](https://javaee.github.io/glassfish/) <[Download](http://download.oracle.com/glassfish/5.0/release/glassfish-5.0.zip)>. ~~We decided to use Glassfish.~~

## Spring

![Logo](https://spring.io/img/homepage/icon-spring-framework.svg)

A nice-to-have-on-the-top Framework is [Spring](https://spring.io/). But Spring is not only a Framework, it supplies all, what you're need: a Web service _(Tomcat)_ with your own java-logic as a jar! For that, we'll realize that with [maven](./mvn)!
You can use for your first application this [tutorial](https://spring.io/guides/gs/rest-service/). You'll use the [REST-API](https://en.wikipedia.org/wiki/Representational_state_transfer) (very common).

````java
@SpringBootApplication
[...]
public static void main(String[] args) { SpringApplication.run(Application.class, args); }
[...]
@RestController
[...]
 @RequestMapping("/greeting")
    public Greeting greeting(@RequestParam(value="name", defaultValue="World") String name) {
        return new Greeting(counter.incrementAndGet(),
                            String.format(template, name));
    }
````

### Q&A

#### Do I need the the [Spring Tool Suite](https://spring.io/tools)?

No, not really, especially if you have IntelliJ. The Spring Tool Suite is based on Eclipse and Eclipse is not our friend. You can do all the stuff (except debugging with breakpoints) with the maven-generated jar in combination with rough Java-Container from [Docker](https://github.com/varunmaitreya/Squirrel/wiki/Docker#how-to-squirrel-intellij-and-docker) for example.

### Troubleshooting Spring

#### `org.springframework.beans.factory.BeanDefinitionStoreException: Failed to read candidate component class: URL[...]`: My Application is not runing!

You see, all starts with `** WARNING ** : Your ApplicationContext is unlikely to start due to a @ComponentScan of the default package.`

First, here is a list of points, that **NOT** trigger that error:
- in the `pom.xml` you use `<java.version>1.9</java.version>`
  - that's only an issue, if you [use](https://stackoverflow.com/questions/22771826/beandefinitionstoreexception-failed-to-read-candidate-component-class) an old version of SPRING. [Spring Version >=5](https://projects.spring.io/spring-framework/) (org.springframework.boot >= 1.5.9.RELEASE) supports Java 9
  - maybe you must add this to your `pom.xml`:

````xml
<dependency>
  <groupId>org.springframework</groupId>
  <artifactId>spring-framework-bom</artifactId>
   <!-- Now the current version of SPRING, in Dec 2017 it was: -->
  <version>5.0.2.RELEASE</version>
  <type>pom</type>
  <scope>compile</scope>
</dependency>
````

- your list of dependencies is incomplete (you have only the dependencies from the [tutorial](https://spring.io/guides/gs/rest-service/))
  - it's sufficient! If you use the Spring-Boot, you have not to list all the components from SPRING (so, this [advise}(http://crunchify.com/how-to-import-all-spring-mvc-dependencies-to-your-maven-project/) leads to another direction)
  - but Michael said, that Maven put only the dependencies for Spring into the jar and suggest to bring maven to pack the whole spring content into the jar (define more dependencies and unicorn stuff) - a big jar file
    - this is wrong
- you don't use the `mvnw.cmd` (with the jar wrapper) from the [tutorial](https://spring.io/guides/gs/rest-service/)
  - fine! This batch script is completely unnecessary and doesn't work if you do not edit to `set MAVEN_CMD_LINE_ARGS=clean package`. The command `mvn clean package` is sufficient!
- you have no `WEB-INF/mvc-servlet.xml`
  - that's more interesting, but not the reason for the bug. Read further information about this hint [here](http://www.baeldung.com/spring-beandefinitionstoreexception).

**And here is the true reason**:

You have the `main`-Point (_Application.java_: @SpringBootApplication) in the default folder `src\main\java`. That is a problem! Your Starting point must at least in 1 subpackage!

1. Right-click to the java-Folder->New->Package (e.g. com.example)
1. write here your Application.java ([->](https://stackoverflow.com/questions/28211049/spring-boot-gs-componentscan-and-classnotfoundexception-for-connectionfactory#28218315))
1. now you must say maven, where the starting point is. For that, ass in the `pom.xml` in `properties` `<start-class>[packagePathFromJavaFolder].[nameOfYourSpringBootClass]</start-class>` ([->](https://stackoverflow.com/questions/23217002/how-do-i-tell-spring-boot-which-main-class-to-use-for-the-executable-jar#23217203))

#### My Application is still not running! It seems to be another `BeanDefinitionStoreException` :(

Have a look in this beautiful [article](http://www.baeldung.com/spring-beandefinitionstoreexception)!

***

## Glassfish _**(obsolete)**_

![Glassfish logo](http://www.opensourceazure.com/blog/wp-content/uploads/2012/04/glassfish.png)

Glassfish has a bigger offer than Tomcat and it's good to use^^
> GlassFish is an open-source application server project started by Sun Microsystems for the Java EE platform and now sponsored by Oracle Corporation. The supported version is called Oracle GlassFish Server. GlassFish is free software, [...]

***

### Use Glassfish...

To access a running Glassfish, use your browser:

- [User view](http://localhost:8080/)
- [Admin View](http://localhost:4848/)

#### ... in IntelliJ

Only the IntelliJ Ultimate Version supports the development of Web Applications directly to the Web Application Servers in the Web service. Yes, the license is expensive, but not [if you are a student](https://www.jetbrains.com/student/)!

There is a YouTube-Video, that explains how to set up a Web Server Configuration: [Run](https://www.youtube.com/watch?v=D3nnjmK1GwE&t=143s)

#### ... with the cmd without Docker

Read [this](https://docs.oracle.com/cd/E19798-01/821-1757/ghgjj/index.html)!

#### ... with the cmd and [Docker](https://github.com/varunmaitreya/Squirrel/wiki/Docker)

##### Get the image

`docker pull oracle/glassfish`

Control it with `docker image ls`

##### Build a container (VM from image)

`docker run -d -ti -p 4848:4848 -p 8080:8080 oracle/glassfish` (maybe, you must `docker container start CONTAINER_ID`)

Control it with `docker ps -a` (see the CONTAINER ID)

Now you can see the default page in [localhost:8080](localhost:8080/) (admin: https://localhost:4848/)

###### Helpful commands

- `docker container top CONTAINER_ID`
- `docker container port CONTAINER_ID`
- `docker container exec CONTAINER_ID [ls|...]`
  - List all commands: `docker container exec CONTAINER_ID ls ./bin/ -alh`

##### "Hello World"  (add a new page)

1. Find out, where the root is: `docker container exec CONTAINER_ID find / -name index.html` (e.g.: glassfish5/glassfish/domains/domain1/docroot/)
   (Read the first lines to ensure you're right:  `docker container exec 551f0d55eb16 head glassfish5/glassfish/domains/domain1/docroot/index.html`)
1. Create your costum web page, e.g.: `echo "Hello World">>hello.html`
1. Upload this web page: `docker container cp ./hello.html CONTAINER_ID:/glassfish5/glassfish/domains/domain1/docroot/`
1. Check your success with visiting [hello.html](http://localhost:8080/hello.html)

##### Make it dynamic! (PHP feature - just in Java)

###### Flat approach

1. write a Java console application, that runs endless and writes the output periodically e.g. in hello.html or URI.xml
1. build an artefact > jar
1. copy the jar into the Container `docker container cp ...`
1. `docker container exec CONTAINER_ID java -jar [PATHFILE].jar [INPUTPARAMS_JAR]` or `docker container exec CONTAINER_ID jar [PATHFILE].jar [INPUTPARAMS_JAR]`
1. now you can reload/ access the periodically new content with Ajax (notice, that the main work will done on the client side - and all content is visible for all (no data protection))

###### Professional apprach: Webservice with REST

Some general links:

- [Why Glassfish is fine](https://stackoverflow.com/questions/23614238/deploying-simple-rest-example-on-glassfish-4-0#23615836)
- [Simple approach with maven](http://www.andygibson.net/blog/article/simple-restful-web-services-with-glassfish/)

***

### Troubleshooting Glassfish

#### Immediately after I start Glassfish, I get a NullPointerException - always

`thread "main" java.lang.nullpointerexception at com.sun.enterprise.module.common_impl.abstractmodulesregistryimpl.initializeservicelocator`

If you get this, you use the Glassfish version 5.0.0 and you've Java 9 on your PC. These are two are enemies - will be solved in Glassfish version [5.0.1.](http://download.oracle.com/glassfish/5.0.1/nightly). A Workaround is:

1. go to `.\glassfish5\glassfish\config`
1. edit the _asenv.bat_ by adding the line: `set AS_JAVA=C:\Program Files\Java\[Folder_jdk1.8]`
1. edit the _asenv.config_ by adding the line: `AS_JAVA=C:\Program Files\Java\[Folder_jdk1.8]`

#### Why have my SPRING application no influence to the Web server? (e.g. you have a `@RequestMapping("/greeting")`, but http://localhost:8080/greeting receives a 404)

**Problem**: `Artifact hello: Waiting for server connection to start artefact deployment...`. ends with a LoginException

**Bug research**: Glassfish and the code itself is not the problem, but IntelliJ. IntelliJ cannot connect to the running Glassfish server. The problem is, that IntelliJ has hidden configurations, that disabled the WebService-Support by default.

**Solution**: Please create a WebService-Project and implement there your stuff! Here is a [HowTo](https://www.jetbrains.com/help/idea/developing-a-java-ee-application.html).
But then you will still have trouble to get your java programmed stuff via browser.

**Final Solution/ Workaround**: you should not trust IntelliJ anymore - do it with [command line](https://github.com/varunmaitreya/Squirrel/wiki/WebService-(Glassfish)#-with-the-cmd-without-docker). For that, you need a .war-file, that you can load into the running Glassfish with `deploy myproject.war`. You can create a .war-file with [maven](./mvn) if you created your project as a maven-project (take care of the _pom.xml_:
````xml
[...]
<packaging>war</packaging>
````
)