### what is the need for Centralized configuration? and How  spring cloud-config server  solves the problem?
spring cloud-config server -The saviour :)


When we talk about the microservices the most important thing we would need to understand is each of these micro services has its
own configuration,typical enterprise applications could have with more than 200 micro services, and each of these micro services will  
have their own configuration.configuration for  database/external services/Business Logic.


And what about multiple environments?
There are multiple environment for each of these micro services 
and these environment might have multiple instances of the same Microservice,hence tons of configuration to be taken care of.
results in a tedious and error prone practice, and that's where centralized configuration comes into picture. 
spring cloud-config server solves this problem.
All you need to do is to put all the configuration for you  services in a git repository.
And spring cloud-config server will take care of managing the configuration and providing it to the specific microService.


with reference to  Twelve factor apps , one of the thing that we can start doing is set up spring cloud config server (in order to externalize configuration) and later on connect the server to a github repository or even with file based system.


> step1# setup a spring cloud config server using STS /spring Initializer.

> step2# In application.properties/boostrap.properties --> give the path to your github repo.

***

 **/src/main/resources/bootstrap.properties**
```java
server.port=8888
spring.cloud.config.server.git.uri: https://github.com/{user-name}/config-repo
security.user.name=username
security.user.password=password
```









***

**/src/main/java/com/deependra/Application.java**

```java
 

package com.deependra;`

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.config.server.EnableConfigServer;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;


@SpringBootApplication
@EnableConfigServer
@EnableWebSecurity //enables the  security`
public class Application {
      public static void main(String[] args) {`
           SpringApplication.run(Application.class, args);`
	}
}
```
Note: As we have enabled security in this example, hence we need to define username/password in  .properties





