with reference to  Twleve factor apps , one of the thing that we can start doing is set up spring cloud config server (in order to externalize configuration) and later on connect the server to a github repository or even with file based system.


> step1# setup a spring cloud config server using STS /spring Initializer.

> step2# In application.properties/boostrap.properties --> give the path to your github repo.

**`boostrap.properties`**

`server.port=8888`

`spring.cloud.config.server.git.uri: https://github.com/{user-name}/config-repo`

`security.user.name=username`

`security.user.password=password`

***









**`Application.java `**

`package com.deependra;`


`import org.springframework.boot.SpringApplication;`

`import org.springframework.boot.autoconfigure.SpringBootApplication;`

`import org.springframework.cloud.config.server.EnableConfigServer;`

`import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;`


`@SpringBootApplication`

`@EnableConfigServer`

`@EnableWebSecurity //enables the  security`

`public class Application {`

	`public static void main(String[] args) {`

		`SpringApplication.run(Application.class, args);`
	`}`
`}`




> Note: As we have enabled security in this example, hence we need to define username/password in  .properties





