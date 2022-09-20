_how to configure spring transaction management_

**Step1:** Add following annotation on class level at service layer. <br />
[@Transactional(readOnly = true)](https://github.com/SirajChaudhary/comprehensive-example-on-microservices-using-spring-boot-with-spring-cloud/blob/master/airport-pilot-service/src/main/java/com/airport/pilot/service/PilotServiceImpl.java)

**Step2:** Add following annotation on create, update, delete methods which hits the DB. <br />
[@Transactional](https://github.com/SirajChaudhary/comprehensive-example-on-microservices-using-spring-boot-with-spring-cloud/blob/master/airport-pilot-service/src/main/java/com/airport/pilot/service/PilotServiceImpl.java)

**Step3:** Make sure if we are using caching (e.g. @Cacheable) with transaction management (e.g. @Transactional) then add following ordering annotations on main class otherwise the caching won't work. <br />
[@EnableCaching(order = 1) <br /> @EnableTransactionManagement(order = 2) ](https://github.com/SirajChaudhary/comprehensive-example-on-microservices-using-spring-boot-with-spring-cloud/blob/master/airport-pilot-service/src/main/java/com/airport/pilot/AirportPilotServiceApplication.java)