ModelMapper is a simple, intelligent, object Mapping library that automatically maps objects to each other (e.g. VO to DTO and vice versa)

**Step1:** Add modelmapper dependency in [pom.xml](https://github.com/SirajChaudhary/comprehensive-example-on-microservices-using-spring-boot-with-spring-cloud/blob/master/airport-pilot-service/pom.xml) in every microservice
```
<!-- modelmapper -->
<dependency>
	<groupId>org.modelmapper</groupId>
	<artifactId>modelmapper</artifactId>
	<version>2.4.4</version>
</dependency>
```

**Step2:** Use [modelmapper](https://github.com/SirajChaudhary/comprehensive-example-on-microservices-using-spring-boot-with-spring-cloud/blob/master/airport-pilot-service/src/main/java/com/airport/pilot/service/PilotServiceImpl.java) wherever it needed.