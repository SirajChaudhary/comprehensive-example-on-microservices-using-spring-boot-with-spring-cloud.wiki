Spring Cloud OpenFeign is a declarative REST client for spring boot microservices.

**Step1:** Add spring cloud openfeign dependency in [pom.xml](https://github.com/SirajChaudhary/comprehensive-example-on-microservices-using-spring-boot-with-spring-cloud/blob/master/airport-bookings-service/pom.xml) in microservice where we create OpenFeign client

```
<!-- spring cloud starter openfeign -->
<dependency>
	<groupId>org.springframework.cloud</groupId>
	<artifactId>spring-cloud-starter-openfeign</artifactId>
	<version>${spring-cloud.version}</version>
</dependency>
```

**Step2:** Create a [OpenFeign client](https://github.com/SirajChaudhary/comprehensive-example-on-microservices-using-spring-boot-with-spring-cloud/blob/master/airport-bookings-service/src/main/java/com/airport/bookings/feignclients/FlightFeignClient.java)

**Step3:** Use a [OpenFeign client](https://github.com/SirajChaudhary/comprehensive-example-on-microservices-using-spring-boot-with-spring-cloud/blob/master/airport-bookings-service/src/main/java/com/airport/bookings/service/BookingServiceImpl.java)