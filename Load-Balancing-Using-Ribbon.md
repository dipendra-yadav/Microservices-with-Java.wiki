**/src/main/java/BookingComponent.java**
```java
package com.deependra;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.cloud.netflix.feign.EnableFeignClients;
import org.springframework.stereotype.Component;
import org.springframework.web.client.RestTemplate;

@Component
public class BookingComponent {
	private static final Logger logger = LoggerFactory.getLogger(BookingComponent.class);
	private static final String FareURL = "http://localhost:8081/fares";

	@Autowired
	private RestTemplate restTemplate;
	
	public long book(BookingRecord record) {
		Fare fare = null;
		try{
		fare = restTemplate.getForObject(FareURL + "/get?flightNumber=" + record.getFlightNumber() + "&flightDate=" + record.getFlightDate(), 
                      Fare.class);
		}catch(Exception e){
			logger.error("SERVICE IS NOT AVAILABLE");
		}
		
	}

	
	
}
```

/**src/main/resources/bootstrap.properties**

```java
fares-proxy.ribbon.listOfServers=http://localhost:8081, http://localhost:8082
```

In BookingComponent ,The URL is hardcoded(FareURL)while making  service-to-service calls,this is not a recommended approach, since there could be more than one service instance. If there are multiple instances, then ideally, we should use a load balancer to abstract the actual instance locations, and configure an alias name or the load balancer address in the clients. The load balancer then receives the alias name, and resolves it with one of the available instances. With this approach, we can configure as many instances behind a load balancer. This is achievable with Spring Cloud Netflix Ribbon. Ribbon is a client-side load balancer which can do round-robin load balancing across a set of servers.


***

The same can be developed using feign 

/**src/main/java/FareServiceProxy.java**


```java
package com.deependra;
import org.springframework.cloud.netflix.feign.FeignClient;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestMethod;
import org.springframework.web.bind.annotation.RequestParam;

@FeignClient(name = "fares-proxy", url = "localhost:8081/fares")
@RibbonClient  
public interface FareServiceProxy {

	@RequestMapping(value = "/get", method = RequestMethod.GET)
	Fare getFare(@RequestParam(value = "flightNumber") String flightNumber, @RequestParam(value = "flightDate") String flightDate);

}

```
**/src/main/java/BookingComponent.java**


```java
@Component
@EnableFeignClients
public class BookingComponent {
	private static final Logger logger = LoggerFactory.getLogger(BookingComponent.class);
	

	@Autowired
	FareServiceProxy fareServiceProxy; //abstracts service 2 service calls.

	
	public long book(BookingRecord record) {
                Fare fare = null;
		try{
                logger.info("calling fares to get fare");
		fare = fare = fareServiceProxy.getFare(record.getFlightNumber(), record.getFlightDate());		
		}catch(Exception e){
			logger.error("SERVICE IS NOT AVAILABLE");
		}
	}
}

```

