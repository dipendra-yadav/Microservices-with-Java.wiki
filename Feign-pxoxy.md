the URL is constructed  programmatically when using RestTemplate, In more scenarious we will have to get to the details of HTTP API'S provided by RestTemplate  or even to dig into that at much lower level. Netflix Feign abstracts REST  calls.


> **step1# add the  Feign dependency in the client.**
> 
**/pom.xml**
````java
<dependency>
  <groupId>org.springframework.cloud</groupId>
  <artifactId>spring-cloud-starter-feign</artifactId>
</dependency>
````

> **step2# Create a  ServiceProxy interface.**

/**src/main/java/SomeServiceProxy.java**

```java
@FeignClient(name = "some-proxy", url = "http://localhost:8080/<<some-service>>")
public interface SomeServiceProxy {

     //prototype the resource end point
     @RequestMapping(value = "/get", method = RequestMethod.GET)
     SomeRecord getRecord(@RequestParam(........) );
}
```

> **step3# Inject ProxyInterface to the component**



/**src/main/java/SomeComponent.java**
```java

@Component
@EnableFeignClients
public class SomeComponent {
  
  @Autowired
  SomeServiceProxy someServiceProxy;

  public long <<some-functionality>(SomeRecord record) {
  try{
      somedata = someServiceProxy.getRecord(record.getdata(), record.getdata());	`
  }catch(Exception e){
   logger.error("SERVICE IS NOT AVAILABLE");`
  }
 }
}
````
