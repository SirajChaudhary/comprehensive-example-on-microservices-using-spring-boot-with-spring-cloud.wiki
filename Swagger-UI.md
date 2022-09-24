Swagger UIs will be used just for testing purpose. It won't route via API Gateway. We run like an independent swagger-ui of each microservice.

**Step1:** Add maven depedency in pom.xml of every microservice
```
<!-- openapi ui (swagger-ui) -->
<dependency>
	<groupId>org.springdoc</groupId>
	<artifactId>springdoc-openapi-ui</artifactId>
	<version>1.5.10</version>
</dependency>
```
**Step2:** Add swagger-ui custom URL in application.yml
```
springdoc:
  swagger-ui:
    path: /swagger-ui.html
```
**Step3:** Swagger UIs for microservices
* airport-pilot-service http://localhost:8081/swagger-ui.html

![](https://github.com/SirajChaudhary/comprehensive-example-on-microservices-using-spring-boot-with-spring-cloud/blob/master/snapshots/airport-pilot-service-swagger-ui.PNG)
* airport-flight-service http://localhost:8082/swagger-ui.html

![](https://github.com/SirajChaudhary/comprehensive-example-on-microservices-using-spring-boot-with-spring-cloud/blob/master/snapshots/airport-flight-service-swagger-ui.PNG)
* airport-booking-service http://localhost:8083/swagger-ui.html

![](https://github.com/SirajChaudhary/comprehensive-example-on-microservices-using-spring-boot-with-spring-cloud/blob/master/snapshots/airport-booking-service-swagger-ui.PNG)
* airport-security-service http://localhost:8084/swagger-ui.html

![](https://github.com/SirajChaudhary/comprehensive-example-on-microservices-using-spring-boot-with-spring-cloud/blob/master/snapshots/airport-security-service-swagger-ui.PNG)
* airport-checkin-service http://localhost:8085/swagger-ui.html

![](https://github.com/SirajChaudhary/comprehensive-example-on-microservices-using-spring-boot-with-spring-cloud/blob/master/snapshots/airport-checkin-service-swagger-ui.PNG)
* airport-boarding-service http://localhost:8086/swagger-ui.html

![](https://github.com/SirajChaudhary/comprehensive-example-on-microservices-using-spring-boot-with-spring-cloud/blob/master/snapshots/airport-boarding-service-swagger-ui.PNG)
