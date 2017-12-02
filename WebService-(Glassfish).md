# Web& Java

![Schema](https://docs.sitefinity.com/sf-images/default-source/developers-guide/webservicemodel.png?sfvrsn=0)

If you want to offer a service, that you can access with the browser, then you need a Web Server (Application Server) including a Web Service. There are different Server implementation out there (because you want not to program each time HTTP-request-queues and so on from your own) like Tomcat or [Glassfish](https://javaee.github.io/glassfish/) <[Dowmload](http://download.oracle.com/glassfish/5.0/release/glassfish-5.0.zip)>. We decided to use Glassfish.

## Glassfish

![Glassfish logo](http://www.opensourceazure.com/blog/wp-content/uploads/2012/04/glassfish.png)

Glassfish has a bigger offer than Tomcat and it's good to use^^
> GlassFish is an open-source application server project started by Sun Microsystems for the Java EE platform and now sponsored by Oracle Corporation. The supported version is called Oracle GlassFish Server. GlassFish is free software, [...]

### Use Glassfish...

To access a running Glassfish, use your browser:

- [User view](http://localhost:8080/)
- [Admin View](http://localhost:4848/)

#### ... in IntelliJ

Only the IntelliJ Ultimate Version supports the development of Web services. Yes, the license is expensive, but not [if you are a student](https://www.jetbrains.com/student/)!

There is a YouTube-Video, that explains how to set up a Web Server Configuration: [Run](https://www.youtube.com/watch?v=D3nnjmK1GwE&t=143s)

You can use for your first application this [tutorial](https://spring.io/guides/gs/rest-service/). You'll use the [REST-API](https://en.wikipedia.org/wiki/Representational_state_transfer) (very common) and as Framework (nice-to-have-on-the-top) [Spring](https://spring.io/).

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

#### ... with the cmd and [Docker](https://github.com/varunmaitreya/Squirrel/wiki/Docker)