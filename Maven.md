# Maven

[Maven Hompage](https://maven.apache.org/)

We need maven for
> Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
building our project.

So, maven is like an artefact-builder ((e.g. jar)-packer) with `mvn clean package`, but independent from any IDE.

To realize that, the **pom.xml** is relevant. For example, if you want to add a library (so you can use that via import this, see API):

1. download the zip of the library
1. File > Project Structure > Add-Button (API-jar)
1. edit the **pom.xml**, add:
``<dependency>
            <groupId>_NAME_</groupId>
            <artifactId>_EXTENDEDNAME_</artifactId>
            <version>_VERSION_</version>
   </dependency>``

## Installing maven (on Windows)

You must install maven first. For that, follow the [instruction](http://www.baeldung.com/install-maven-on-windows-linux-mac).

You can execute maven with `mvn` in your command line.

### Troubleshooting

#### I setted all environment variables, but it seems that Windows ignore the new settings

Restart your PC ;)

#### I get still compile errors :(

Do you have a `JAVA_HOME` environment variable with the path to the Java JDK on your system?

#### [WARNING] Error injecting: org.apache.maven.plugin.javadoc.JavadocJar; java.lang.ExceptionInInitializerError

You can ignore this first - all works except the creation of the not necessary Javadoc. A solution to that problem will coming soon...

If you have this in other Plugins, then it's more critical

````sh
[WARNING] Error injecting: org.codehaus.plexus.archiver.jar.JarArchiver

java.lang.ExceptionInInitializerError

[...]

[ERROR] Failed to execute goal org.apache.maven.plugins:maven-jar-plugin:2.6:jar (default-jar) on project gs-rest-service: Execution default-jar of goal org.apache.maven.plugins:mave

n-jar-plugin:2.6:jar failed: An API incompatibility was encountered while executing org.apache.maven.plugins:maven-jar-plugin:2.6:jar: java.lang.ExceptionInInitializerError: null
````

~~Try following (if you resolve the bug after a step, don't continue) - **in Windows**~~

1. Prove your environment variables (`M2_HOME`, `MAVEN_HOME`)
1. delete the folder `_[USER\_HOME]_\.m2\repository` and try it again
1. ~~deinstall Java 9, install Java 8 (take care of the `JAVA_HOME` variable - you need the _jdk_)~~
1. ~~reset your OS to a state before you installed Maven and [install Maven again](./mvn#installing-maven-on-windows) (there is no uninstall in Maven)~~
1. ~~give up - try your luck with the IDE packager like the _Artifacts_ (you can find it in IntelliJ in Project Structure)~~

Analyse the broken broken plugin and enforce maven to use the latest (are an other) version by adding in the pom.xml (`plugins`):

````xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <!-- In the example case it was the maven-jar-plugin, but have a individually close look to your WARNING/ ERROR message -->
  <artifactId>maven-jar-plugin</artifactId>
  <!-- Google is your friend -->
  <version>3.0.2</version>
</plugin>
````
#### Dependencies which cannot be resolved mvn local repository dependencies

If your intellij is showing you such kind of error then don't need to be worried. Then just follow the following steps.

1. Click on File in intellij.
1. Now click on open Folder.
1. Then go to that directory/folder where your project is.
1. Then open the project folder and open `pom.xml` "open pom.xml as a project" resp. right click on the `pom.xml` and check, if you can click _add as maven project/ file_
1. It will automatically load all of the mvn dependencies.