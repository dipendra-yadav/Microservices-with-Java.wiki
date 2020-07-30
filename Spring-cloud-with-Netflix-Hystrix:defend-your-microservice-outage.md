we can defend our distributed application  using Netflix's Hystrix as one of the  circuit breaker pattern implementation.
Though client resiliency we fix through client-side Load Balancer but only by not calling the service  through LoadBalancer(Ribbon), what If the service get's slow down or performing poorly -the  service client May wish to take an alternative root(Fallback).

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




we can  wrap the inter-service calls using Hystrix & 
we can  wrap the database calls using Hystrix.



Hystrix sits between each remote resource call and protects the client. It doesn’t
matter if the remote resource call is a database call or a REST-based service call.



When the Spring framework sees the @HystrixCommand, it will dynamically generate a proxy that will wrapper the method and manage all calls to that method through a thread pool of threads specifically set aside to handle remote calls.


**/src/main/java/FareController.java**

```java
@HystrixCommand   //Hystrix call out if call takes more than 1 sec.
@RequestMapping("/get")
Fare getFare(@RequestParam(value="flightNumber") String flightNumber, @RequestParam(value="flightDate") String flightDate){
	return faresComponent.getFare(flightNumber,flightDate);
}
```




Note:This can introduce problems in your application,while implementing the bulkhead pattern we will see how to segregate these remote service calls
into their own thread pools and configure the behavior of the thread pools to be independent of one another.


> **step3# customize the behaviour of circuit -breaker- customizing Time Out**

**/src/main/java/FareController.java**
```java

//Hystrix will wait for 12 seconds before failing
@HystrixCommand(commandProperties = {@HystrixProperty(name="execution.isolation.thread.timeoutInMilliseconds",value="12000")})
@RequestMapping("/get")
Fare getFare(@RequestParam(value="flightNumber") String flightNumber, @RequestParam(value="flightDate") String flightDate){
     return faresComponent.getFare(flightNumber,flightDate);
}

```

> **step4# fallback  processing**

**/src/main/java/FareController.java**
```java
@HystrixCommand(commandProperties = {@HystrixProperty(name="execution.isolation.thread.timeoutInMilliseconds",value="12000")}
,fallbackMethod = "getFareFallBack")
@RequestMapping("/get")
Fare getFare(@RequestParam(value="flightNumber") String flightNumber, @RequestParam(value="flightDate") String flightDate){
	return faresComponent.getFare(flightNumber,flightDate);
}
	
	
	
Fare  getFareFallBack(@RequestParam(value="flightNumber") String flightNumber, @RequestParam(value="flightDate") String flightDate){
	return new Fare("BF101","31-JAN-20","101");
}


```

>  **step5# implement Bulk head**

**/src/main/java/FareController.java**
```java

	
	@HystrixCommand(commandProperties = {@HystrixProperty(name = "execution.isolation.thread.timeoutInMilliseconds", value = "12000") }, 
			fallbackMethod = "getFareFallBack", 
			threadPoolKey = "fareThreadPool", 
			threadPoolProperties = {
					@HystrixProperty(name = "coreSize", value = "30"),
					@HystrixProperty(name = "maxQueueSize", value = "10") })
	@RequestMapping("/get")
	Fare getFare(@RequestParam(value = "flightNumber") String flightNumber,
			@RequestParam(value = "flightDate") String flightDate) {
		return faresComponent.getFare(flightNumber, flightDate);
	}

	Fare getFareFallBack(@RequestParam(value = "flightNumber") String flightNumber,
			@RequestParam(value = "flightDate") String flightDate) {
		return new Fare("BF101", "22-JAN-20", "101");
	}
```



> **step6# fine tune hystrix behaviour**

**/src/main/java/FareController.java**
```java
        // Hystrix-circuit behaviour fine-tuned
	// Hystrix-Thread Pool  fine-tuned
	@HystrixCommand(commandProperties = {
			@HystrixProperty(name = "execution.isolation.thread.timeoutInMilliseconds", value = "12000") ,
			@HystrixProperty(name = "circuitBreaker.requestVolumeThreshold", value = "10") ,
			@HystrixProperty(name = "circuitBreaker.errorThresholdPercentage", value = "75") ,
			@HystrixProperty(name=  "circuitBreaker.sleepWindowInMilliseconds",value="7000"),
			@HystrixProperty(name=  "metrics.rollingStats.timeInMilliseconds",value="15000"),
			@HystrixProperty(name=  "metrics.rollingStats.numBuckets",value="5")}, 
			fallbackMethod = "getFareFallBack", 
			threadPoolKey = "fareThreadPool", 
			threadPoolProperties = {@HystrixProperty(name = "coreSize", value = "30"),
					                @HystrixProperty(name = "maxQueueSize", value = "10") })
	@RequestMapping("/get")
	Fare getFare(@RequestParam(value = "flightNumber") String flightNumber,
			@RequestParam(value = "flightDate") String flightDate) {
		return faresComponent.getFare(flightNumber, flightDate);
	}

	Fare getFareFallBack(@RequestParam(value = "flightNumber") String flightNumber,
			@RequestParam(value = "flightDate") String flightDate) {
		return new Fare("BF101", "22-JAN-20", "101");
	}
```