


 Microservices are more than writing the code.

###  Core Microservices design patterns include:-

 * Service Granalurity-
*  Communication protocols-
*  Interface Design-
*  Configuration Management of service-
*  Event Processing between services.-




### Microservices Routing Patterns-

we need to abstract away the physical Ip address of these services and have a single point of entry to  enforce security & other traits.

### Microservice client resiliency Patterns:-



  > Client-side Load  balancing:-

client look up for all(each) of a service’s instances from a service discovery agent (like Netflix Eureka) and then caches the physical location of service instances.
Whenever a service consumer  calls that service instance, the client-side load balancer will return a location from the pool of service locations it’s maintaining.
Because the client-side load balancer sits between the service &the service consumer, the load balancer can detect if a service instance is throwing errors or behaving poorly. 
If the client-side load balancer detects a problem, it can remove that service instance from the pool of available service locations and prevent any future service calls from hitting 
that service instance. This is exactly the behavior that Netflix’s Ribbon libraries provide out of the box with no extra configuration. 


  >  Circuit breaker Pattern:-

   How do you prevent a client from continuing to call a service that’s failing or suffering performance problems?You want failing microservice calls to fail fast so that the calling client can quickly respond and take an appropriate action.



  >  Fallback Pattern:-

   When a service call fails, how do you provide a “plug-in” mechanism that will allow the service client to try to carry out its work through 
   alter native means other than the microservice being called?



> Bulkhead   Pattern:-

assign each resource request to a  different Pool.


### Microservice security Patterns:-


Authentication— How do you determine the service client calling the service is who they say they are?

Authorization—How do you determine whether the service client calling a microservice is allowed to undertake the action they’re trying to undertake?

Credential management and propagation—How do you prevent a service client from constantly having to present their credentials for service calls involved 
in a transaction? Specifically, we’ll look at how token-based security standards such as OAuth2 and JavaScript Web Tokens(JWT) can be used to obtain a token that can be passed from service call to service call to authenticate and authorize the user.


Note://Using a token-based security, you can implement service authentication and authorization without passing around client credentials.

### Microservice logging and tracing Patterns:-

   Log co-relation-

   Log aggregation-

   Microservice Tracing-


###  Microservice build/deployment Patterns:-

   Build and deployment PipelIne-

   Infrastructure as Code-

   Immutable servers-

   Phoenix servers-






