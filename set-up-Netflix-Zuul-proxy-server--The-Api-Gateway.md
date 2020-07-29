In a distributed architecture/microservices  environment, how to deal with cross cutting concerns? like logging/security etc.
we need to ensure that these  key behaviors such as security/logging/and tracking of users across multiple service calls should happend uniformly. 
now  in order to implement this functionality,and consistently enforced across all of your services one solution is to build your own solutions in each service by each team using common libraries & frameworks but still the challenges would be
 
* "developers are busy in delivering functionality", so take care of these cross cutting concerns is kind of pushing the responsibilities.

* secondly it's challenging  -it could be even more challenging when it comes to security to configure in each individual service.

* third - we are creating  hard dependencies across all our services.  think about this-the more capabilities you build into a common framework & share across all your services, the more difficult it is to change or add behavior in your common code without having to recompile and redeploy all your services.not a big deal in case of small set of micro-services but what in case of 50 or even more & a sudden change/upgrade of core capabilities built into a shared library becomes a months-long migration process.

so the solution to the above problem is a standalone service(sits independently) who abstracts all above cross-cutting concerns and acts as a filter & router.
 we can call this a "service Gateway",service clients no longer directly call the service,Instead all calls are routed through the service gateway,which acts as a 
 single Policy Enforcement Point (PEP), and are then routed to a final destination.


 Spring Cloud integrates with the Netflix open source project Zuul. Zuul offers a number of capabilities, including

 * routing capabilities- can make route mapping extremely fine-grained.

*  filter capabilities - using these filters we can enforce PEP(Policy Enforcement Points).






 Without service-Gateway How you were calling services?

*  directly calling  the individual services through a web client.

*  calling them programmatically via a service discovery engine(Eureka).

  In the absence of gateway  there is no way to skip writing  cross-cutting concerns inside service itself.
  because A service gateway acts as an intermediary between the service client and a service being invoked.
  hence a service gateway takes  care of all the inbound traffic to microservices,your service clients never directly call the URL of an individual 
  service,but instead place all calls to the service gateway.
  service gateway will be a correct place to set up Authentication and Authorization & Metrics Collection(number of times a service is invoked & service 
  response time) & Logging.


***


Let's set up a proxy server

step1#set up a Zuul project using STS(spring Tool suite)/spring Initializer.

**/pom.xml**

```java
<dependency>
   <groupId>org.springframework.cloud</groupId>
   <artifactId>spring-cloud-starter-zuul</artifactId>
</dependency>
```
      
step2# configure Zuul to communicate with Eureka.


**/src/main/resources/common-apigateway.properties**

```java
spring.application.name=common-apigateway
server.port=8098
spring.cloud.config.uri=http://localhost:8888   //connecting to cloud -config server

#zuul proxy -API gateway
zuul.routes.search-api.serviceId=search-service
zuul.routes.booking-api.serviceId=booking-service
zuul.routes.checkin-api.serviceId=checkin-service
zuul.routes.fare-api.serviceId=fares-service

zuul.prefix=/api



eureka.client.serviceUrl.defaultZone: http://localhost:8761/eureka/  //connecting to eureka server
eureka.client.registerWithEureka: true
eureka.client.fetchRegistry: true

```
**/src/main/java/ApplicationZuulServer.java**
```java
package com.deependra;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.client.discovery.EnableDiscoveryClient;
import org.springframework.cloud.netflix.zuul.EnableZuulProxy;

@EnableZuulProxy
@EnableDiscoveryClient
@SpringBootApplication
public class ApplicationZuulServer {
	public static void main(String[] args) {
		SpringApplication.run(Application.class, args);
	}
}
```

Now Zuul will automatically use Eureka to look up services by their service IDs and then use
Netflix Ribbon to do client-side load balancing of requests from within Zuul.

here Zuul (the reverse proxy server) takes a microservice call from a client and forwards it onto the downstream service. 
For the  Zuul server  to communicate with the downstream clients, Zuul has to know how to map the incoming call to a downstream route. 
This mapping can be done in two ways mainly.

**Manual mapping of routes using service discovery**
```java
zuul:
ignored-services: '*'
prefix: /api
routes:
aservice: /aservice/**
bservice: /bservice/**
```

**Manual mapping of routes using static URLs**
```java
zuul:
routes:
somestatic:
path: /someservice/**
url:
http://someservice-static:8081

```

```java
http://localhost:<<gate-wayport>>/routes                //shows all the mappings to services

http://localhost:<<gate-wayport>>/refresh  //to  reload routing rules if at all changed in repository.
```


