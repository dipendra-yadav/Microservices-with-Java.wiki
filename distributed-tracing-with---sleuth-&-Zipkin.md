Because microservices are distributed by nature, trying to debug where a problem is occurring can be maddening.
The distributed nature of the services means that you have to trace one or more transactions across multiple services, physical machines, and different data stores,
and try to piece together what exactly is going on.


the  important things while implementing a micro services architecture is we must need distributed tracing.
to simplify Life-I would want one place where I can go and see what happened with a specific request.


To make  debugging possible in a  distributed environment, we needs to Look at 
1.How to use corelation Ids'.
2.Aggregating Log Data.
3.Visual flow of Transaction.


"Spring Cloud Sleuth"- we are using here to assign a Unique Id to a request.

"Paper Trail"-

"Zipkin Tracing server"-data visualization Tool//ditributed Tracing system
                       we will put all the Logs from each service to a queue(rabbitMQ) & send it out to he Zipkin Server.


> **step1# add dependency for the cloud-sleuth**

**/pom.xml**
```java
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-sleuth</artifactId>
</dependency>	
```

> **step2# what all requests we want to intercepts//specify this**

   **create a sampler**

**/src/main/java/Application.java**
 ```java
	@Bean 
	public AlwaysSampler  defaultSampler() {
		return new AlwaysSampler();
	}
```

> **step3# Install the Middle ware   //RabbitMQ server**

       all the service sput all the Logs in a queue.


> **step4#  download Zipkin Distributed Tracing Server**


        we will connect Zipking to a In-memory database //Ideally we should connect to a(Real) database supported backend such as Apache Cassandra or Elasticsearch.


> **step5# start Zipkin Server**

     > SET RABBIT_URI=amqp://localhost   
     > java -jar zipkin.jar


   ![](images/Zipkin-server-start.PNG)











> **step6# connect microservices to RabbitMQ**


add this dependencies to your services & Gateway
```java
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-sleuth-zipkin</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-bus-amqp</artifactId>
</dependency>
```

> **step7# use ZIPKIN  UI DashBoard**









  

