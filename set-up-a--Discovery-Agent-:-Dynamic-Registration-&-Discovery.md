

step1# set up a Eureka Server

**/pom.xml**
```java
<dependency>
     <groupId>org.springframework.cloud</groupId>
     <artifactId>spring-cloud-starter-eureka-server</artifactId>
 </dependency>

```

**/src/main/java/EurekaServerApplication.java**

```java
package com.deependra;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.netflix.eureka.server.EnableEurekaServer;

@SpringBootApplication
@EnableEurekaServer   //enables eureka server
public class EurekaServerApplication {

	public static void main(String[] args) {
		SpringApplication.run(EurekaServerApplication.class, args);
	}
}
```


step2# connect eureka with cloud-config server

**/bootstrap.properties**

```java
spring.application.name=eureka-server
server.port:8761
spring.cloud.config.uri=http://localhost:8888      
```

step3# create Eureka Client Application

**/src/main/java/Application.java**

```java
package com.deependra;

import java.util.Date;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.client.discovery.EnableDiscoveryClient;
import org.springframework.cloud.netflix.eureka.EnableEurekaClient;


@SpringBootApplication
//@EnableDiscoveryClient
@EnableEurekaClient              //Register itself to eureka
public class Application implements CommandLineRunner {
	private static final Logger logger = LoggerFactory.getLogger(Application.class);

	@Autowired
	CheckinRepository repository;
	
	
	@Autowired
	CheckinComponent checkinComponent;
	
	
	public static void main(String[] args) {
		SpringApplication.run(Application.class, args);
	}
	
	@Override
	public void run(String... strings) throws Exception {
		
	}
}
```