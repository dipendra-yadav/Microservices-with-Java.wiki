### setting up the Eureka server

> step1# set up  a spring Initializer project/STS "EurekaServer".

> step2# bootstrap.properties 
```java
spring.application.name=eureka-server
server.port:8761
spring.cloud.config.uri=http://localhost:8888
eureka.client.serviceUrl.defaultZone:http://localhost:8761/eureka/
eureka.client.registerWithEureka: false
eureka.client.fetchRegistry: false
```

***

**/src/main/java/EurekaServerApplication.java**

```java
package com.deependra;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.netflix.eureka.server.EnableEurekaServer;

@SpringBootApplication
@EnableEurekaServer
public class EurekaServerApplication {

	public static void main(String[] args) {
		SpringApplication.run(EurekaServerApplication.class, args);
	}
}
```

***
**/src/main/java/Application.java(client application)**
```java
package com.deependra

@SpringBootApplication
@EnableEurekaClient
public class Application implements CommandLineRunner{
	private static final Logger logger = LoggerFactory.getLogger(Application.class);
	
	public static void main(String[] args) {
		SpringApplication.run(Application.class, args);
	}

	@Override
	public void run(String... strings) throws Exception {
	
	}
}
```