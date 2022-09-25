Project Lombok is a java library that automatically plugs into your editor. It is used to minimize/remove the boilerplate code by just using some annotations. It also increases the readability of the source code and saves space. It saves the development time.

**Step1:** Download [Lombok jar](https://mvnrepository.com/artifact/org.projectlombok/lombok) file<br />

**Step2:** Start Lombok installation by running following command and then select eclipse installed "eclipse.exe" path (It will auto detect eclipse installation)
```
java -jar lombok-1.16.18.jar
```
![image](https://user-images.githubusercontent.com/76120970/192159351-e92cab0d-f4c5-452a-ae74-605b585af5a6.png)

**Step3:** Add Lombok dependency in [pom.xml](https://github.com/SirajChaudhary/comprehensive-example-on-microservices-using-spring-boot-with-spring-cloud/blob/master/airport-pilot-service/pom.xml) in every microservice
```
<!-- lombok -->
<dependency>
	<groupId>org.projectlombok</groupId>
	<artifactId>lombok</artifactId>
	<scope>provided</scope>
</dependency>
```

**Step4:** Use Lombok for your [VO](https://github.com/SirajChaudhary/comprehensive-example-on-microservices-using-spring-boot-with-spring-cloud/blob/master/airport-pilot-service/src/main/java/com/airport/pilot/request/Pilot.java), [DTO](https://github.com/SirajChaudhary/comprehensive-example-on-microservices-using-spring-boot-with-spring-cloud/blob/master/airport-pilot-service/src/main/java/com/airport/pilot/response/PilotResponse.java), [Entity](https://github.com/SirajChaudhary/comprehensive-example-on-microservices-using-spring-boot-with-spring-cloud/blob/master/airport-pilot-service/src/main/java/com/airport/pilot/entity/PilotEntity.java) 