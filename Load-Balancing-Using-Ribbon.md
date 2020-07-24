
```java
@Component
@EnableFeignClients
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

In BookingComponent ,The URL is hardcoded(FAREURL)while making  service-to-service calls,this is not a recommended approach, since there could be more than one service instance. If there are multiple instances, then ideally, we should use a load balancer to abstract the actual instance locations, and configure an alias name or the load balancer address in the clients. The load balancer then receives the alias name, and resolves it with one of the available instances. With this approach, we can configure as many instances behind a load balancer. This is achievable with Spring Cloud Netflix Ribbon. Ribbon is a client-side load balancer which can do round-robin load balancing across a set of servers.