Lets discuss what is a Microservice ? and what is this new fuss about Microservices.

**Monothilic application vs Microservice**

In a monolithic architecture, an application is delivered as a single deployable artifact. All the(user interface), business,and database access logic are packaged together into 
a single application artifact(JAR/WAR) and deployed to an application server.


when multiple development teams working on the application,each team have their application(part) they are working on, 
some might be working on UI team, some might be working on data-ware house team,few can be working on integration,
This makes the monolithic applications force  multiple development teams to  sync their delivery because their code needs to be 
build/test/deployed as an entire unit.


The problem rises even  more when the size  and complexity of such monolithic applications grow vs the communications & coordination costs of teams.
(we know how communication happens right :)  )  as  not everything  scales up accordingly hence  a small change of code leades to  build/test/deploy the entire application.


so the concept of microservice  came in response to solve the challenges of trying to scale both technically and organizationally large, monolithic
applications.Therefore, a microservice is a small, loosely coupled, distributed service.
Microservices allow you to take a large application and decompose it into easy-to manage components with  very well thought defined responsibilities.


"so In essence Microservices are autonomous, self-contained, loosely coupled, independently deployable units that contains its own presentation layer, business layer, and database layer".

so it's a powerful design Paradigm for breaking down complex monolithic software systems into smaller, more manageable pieces.
so no   more application development here onwards rather service developments who are first class citizens who exposes REST end points as API'S  and abstract all the realization details(internal architecture/technologies), should be light weighted(by bye to typical web application servers and say hello to Apache Tomcat /Jetty), use dockers instead of VirtuaL machines to keep the infrastructure footprint as minimal as possible,
poly-got architecture would be appreciated, and automation would be a practice from build(Jenkins) to test,from test(selenium) to deploy(dev ops) and from deploy to Infrastructure provisioning(spring cloud).


**Microservices Advantages**

New Technology & practices Adaption,fast pace Release Cycles,Dynamic scaling. 




**Bellow are some of the common patterns & theirs respective  implementations  in order to develop cloud -native solutions.**
```java
* Centralized configuration  //spring cloud-config server 
* Dynamic scaling            //using(NetFlix Eureka Naming server)
* Api Gateway                //NetFlix Zuul ApiGateWay server
* Tracing/Logs	             //Zipkin Distributed Tracing server
```



since in Java world to develop microservices spring boot is  a essential framework to know,we needs to understand 
why just spring is not enough for the task at hand,
being as a developer we are supposed to hunt for compatible Libraries if not all the time at least initially & this sucks right, 
secondly most of the times we have to configure similar kinds of beans say DataSource/Jdbctemplate/TransactionManager/ViewResolver/DispatcherServlet -which leades to a tedious process,
plus we are highly dependent on an external server to get the application deployed, beyond this we doesn't know  which beans are autowired together no mechanisms to get insights of components.


spring boot solves all above just by adding few annotations and dependencies in project's maven or gradle build.
In essence it works on convention over configuration(scans available Libraries in the classpath) to autowire dependencies at container(spring) startup,
@SpringBootApplication is the annotation who does all this magic behind the scenes.
we are supposed to  annotate the class which is having the psvm(public static void main) we call it "Bootstrap class".

As spring boot increases the  speed of development-thnks to spring starters projects and almost eliminates the need of traditional XML based configurations spring boot has become a one stop solution for developing microservices in Java world.


Tip# spring-boot-autoconfigure jar  -->META-INF/spring.factories  -->contains classes in order to autoconfigure beans.


**/src/main/java/Example.java**

```java

package com.deependra;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.EnableAutoConfiguration;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@EnableAutoConfiguration    //enabling spring boot autoconfiguration
public class Example {      //bootstrap class

	@RequestMapping("/")
	String home() {
		return "Hello World!";
	}
        public static void main(String[] args) throws Exception {
	   SpringApplication.run(Example.class, args);
	}
}
```
