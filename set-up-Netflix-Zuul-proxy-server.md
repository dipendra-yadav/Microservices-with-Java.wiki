Spring Cloud integrates with the Netflix open source project Zuul.
Zuul offers a number of capabilities, including

routing capabilities-
can make route mapping extremely fine-grained.

filter  capabilities-
using these filters we can enforce PEP(Policy Enforcement Points).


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




Note: http://localhost:8761/routes    //shows all the mappings to services



