**Step1:** Add Sleuth & Zipkin dependencies in pom.xml in every [microservice](https://github.com/SirajChaudhary/comprehensive-example-on-microservices-using-spring-boot-with-spring-cloud/blob/master/airport-pilot-service/pom.xml), and [api gateway](https://github.com/SirajChaudhary/comprehensive-example-on-microservices-using-spring-boot-with-spring-cloud/blob/master/api-gateway/pom.xml)
```
<!-- spring cloud starter sleuth -->
<dependency>
	<groupId>org.springframework.cloud</groupId>
	<artifactId>spring-cloud-starter-sleuth</artifactId>
</dependency>

<!-- spring cloud starter zipkin -->
<dependency>
	<groupId>org.springframework.cloud</groupId>
	<artifactId>spring-cloud-sleuth-zipkin</artifactId>
</dependency>
```

**Step2:** Configure Sleuth properties in [application.yaml](https://github.com/SirajChaudhary/comprehensive-example-on-microservices-using-spring-boot-with-spring-cloud/blob/master/api-gateway/src/main/resources/application.yml) in api gateway
```
spring:
  # SLEUTH PROPERTY
  sleuth:
    reactor:
      instrumentation-type: decorate-on-each
```

**Step3:** Configure Zipkin properties in [application.yaml](https://github.com/SirajChaudhary/comprehensive-example-on-microservices-using-spring-boot-with-spring-cloud/blob/master/airport-pilot-service/src/main/resources/application.yml) in every microservice
```
spring:
  # ZIPKIN SERVER
  zipkin:
    base-url: 'http://localhost:9411'
```


**Step4:** Download & start the zipkin server with command `java -jar zipkin-server-2.23.4-exec.jar`

![](https://github.com/SirajChaudhary/comprehensive-example-on-microservices-using-spring-boot-with-spring-cloud/blob/master/snapshots/start-zipkin-server.PNG)

**Step5:** Run zipkin server and trace any sleuth request <br />
http://localhost:9411
![](https://github.com/SirajChaudhary/comprehensive-example-on-microservices-using-spring-boot-with-spring-cloud/blob/master/snapshots/run-zipkin-server-and-trace-any-sleuth-request.PNG)