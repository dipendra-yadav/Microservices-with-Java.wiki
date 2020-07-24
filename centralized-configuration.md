with reference to  Twleve factor apps , one of the thing that we can start doing is set up spring cloud config server (in order to externalize configuration) and later on connect the server to a github repository or even with file based system.


step1# setup a spring cloud config server using STS.

step2# In application.properties/boostrap.properties --> give the path to your github repo.

`bootstrap.properties`

`server.port=8081`

`spring.cloud.config.uri=http://localhost:8888`






