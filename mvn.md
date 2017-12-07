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