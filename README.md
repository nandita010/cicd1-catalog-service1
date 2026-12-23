## Lab 9 – Mockito and MockMvc Testing

### Overview

This lab adds automated unit and controller tests to the Catalog service using Mockito and MockMvc.

### Running the tests with 
./mvnw clean test

### Reflection Questions

**1. What is the difference between @Mock and @MockitoBean (or @MockBean)?**

@Mock makes a Mockito mock object for unit testing whereas @MockitoBean uses a mock object to replace a bean 
for spring tests.

**2. Why does ProductServiceTest mock two repositories?**

ProductService uses both ProductRepository and CategoryRepository. To test the service alone without accessing a real
database, bot repositories are mocked

**3. Why would an HTTP 200 assertion alone be insufficient for the minimum-price endpoint?**

With HTTP 200, it only shows whether a request was successful and it would be insufficient for the minimum
price endpoint therefore more JSON requests are needed to for the correct response

**4. Why does the unknown-category test verify that save() is never called?**
It makes sure that the product is not saved for unnecessary reasons and helps not create invalid products

**5. Would these tests detect an incorrect JPQL JOIN in ProductRepository? What type of test would be needed?**

No these tests would not detect an incorrect JPQL JOIN in ProductRepository as it only uses mocked responses and only
the Integration test by JPA can check if the JPQL query works correctly
