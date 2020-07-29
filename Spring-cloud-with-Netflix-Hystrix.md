we can defend our distributed application  using Netflix's Hystrix as one of the  circuit breaker pattern implementation.

> **step1# add Hystrix Libraries to  build**

**/pom.xml**

```java
<dependency>
	<groupId>org.springframework.cloud</groupId>
	<artifactId>spring-cloud-starter-hystrix</artifactId>
</dependency>
```




> **step2#  annotate bootstrap class with Hystrix**

**/src/main/java/Application.java**
```java

@EnableHystrix //makes Hystrix circuit breaker active
public class Application implements CommandLineRunner {

	private static final Logger logger = LoggerFactory.getLogger(Application.class);
       	public static void main(String[] args) {
		SpringApplication.run(Application.class, args);
	}
	
       @Bean 
	public AlwaysSampler  defaultSampler() {
		return new AlwaysSampler();
	}

```




we can  wrap the inter-service calls using Hystrix.
we can we can  wrap the databse calls using Hystrix.



Hystrix sits between each remote resource call and protects the client. It doesn’t
matter if the remote resource call is a database call or a REST-based service call.



When the Spring framework sees the @HystrixCommand, it will dynamically generate a proxy that will wrapper the method and manage all calls to that method through a thread pool of threads specifically set aside to handle remote calls.


```java
@HystrixCommand   //Hystrix call out if call takes more than 1 sec.
@RequestMapping("/get")
Fare getFare(@RequestParam(value="flightNumber") String flightNumber, @RequestParam(value="flightDate") String flightDate){
	return faresComponent.getFare(flightNumber,flightDate);
}
```




Note:This can introduce problems in your application. Later in the chapter when we talk about implementing the
bulkhead pattern, we’ll show you how to segregate these remote service calls
into their own thread pools and configure the behavior of the thread pools to
be independent of one another.


> **step3# customize the behaviour of circuit -breaker- customizing Time Out**

```java

//Hystrix will wait for 12 seconds before failing
@HystrixCommand(commandProperties = {@HystrixProperty(name="execution.isolation.thread.timeoutInMilliseconds",value="12000")})
@RequestMapping("/get")
Fare getFare(@RequestParam(value="flightNumber") String flightNumber, @RequestParam(value="flightDate") String flightDate){
     return faresComponent.getFare(flightNumber,flightDate);
}

```

> **step4# fallback  processing**

```java
@HystrixCommand(commandProperties = {@HystrixProperty(name="execution.isolation.thread.timeoutInMilliseconds",value="12000")}
,fallbackMethod = "getFareFallBack")
@RequestMapping("/get")
Fare getFare(@RequestParam(value="flightNumber") String flightNumber, @RequestParam(value="flightDate") String flightDate){
	return faresComponent.getFare(flightNumber,flightDate);
}
	
	
	
Fare  getFareFallBack(@RequestParam(value="flightNumber") String flightNumber, @RequestParam(value="flightDate") String flightDate){
	return new Fare("BF101","22-JAN-16","101");
}


```


