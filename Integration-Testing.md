# Introduction to Spring Boot

**1. Spring Framework**

* The Spring framework provides comprehensive support for developing Java applications.
* Provides the plumbing
* OOP best practices built-in
* DRY Principle


**2. Why Spring Boot:**
* Supports rapid development 
* Removes boilerplate of application setup
* Many uses
* Cloud-native support, but also traditional

**3. BDD (Behaviour Driven Development):**
This to the table a human-friendly style of writing test scenarios by structuring the test into three parts. 
<br>
_**Given**_ - _**When**_ - _**Then**_ 
<br>
[Reference](https://spring.io/guides/gs/spring-boot/) to explore more on this topic. 

# Integration Testing Against a Real Database
### Key 1: Choosing the right interaction to test 
### Key 1: Make your tests fast by using test slices.
The spring boot test module includes a number of annotation test slices. Each test slide loads only the parts of the configuration that are required to test the slice of your application which can drastically speed up your tests.
### Key 3: In-memory database is not equal to the production database.
Springboot provides a convenient way to set up an environment with an embedded database such as age two or age as SQL to test our database interactions. Even though each tool comes with compatibility mode for my SQL or Postgres. However, if compatibility is not in sync with the version of DB you're using, you can almost get lulled into a false sense of security, thinking that all SQL interactions are fine. What is the alternative? How can we mitigate such risks with test containers? This container is a lightweight library that provides throwaway instances of a common database in a docker container. But without requiring complex setups for developers, we can define exactly which database type and version we want to work with. We don't need to worry about tests, having polluted the database, or left things in a broken state as each time our test starts with a fresh instance. By choosing right interactions to test, using test slices with embedded databases or test containers. We can produce integration tests with more efficiency and with more reliability to deliver first-class software.
### Writing Integration Test for JPA Repository



# IntegrationTesting Against a Web Controller 


# Integration Testing For a Client App

# Demo (Writing Integration Tests for Rest Service)

### Overview
Following is the order we do things in this guide:
<br>
* Bootstrap a project using Spring Initializr.
* Implement a Business Service for our API - StudentService.
* Implement the API - using StudentController. First, we implement the GET methods and then the POST methods.
* Write Integration Tests for our API.

### 1. Creating REST Services Application with Spring Initializr
Spring Initializr _[http://start.spring.io/](http://start.spring.io/)_ is great tool to bootstrap your Spring Boot projects.
<br>
<kbd>
_**image for spring analyzer**_
</kbd>
<br>
As shown in the image above, the following steps have to be done
<br>
* Launch Spring Initializr and choose the following:
  * Choose com.in28minutes.springboot as Group
  * Choose student services as Artifact
  * Choose the following dependencies
    * Web
    * Actuator
    * DevTools
* Click Generate Project.
* Import the project into Eclipse.


### 2. Implementing Business Service for your Application
All applications need data. Instead of talking to a real database, we will use an ArrayList - kind of an in-memory data store.
<br>
A student can take multiple courses. A course has an id, name, description and a list of steps you need to complete to finish the course. A student has an id, name, description and a list of courses he/she is currently registered for. We have StudentService exposing methods to
<br>
* **public List<Student> retrieveAllStudents()** - Retrieve details for all students
* **public Student retrieveStudent(String studentId)** - Retrieve a specific student details
* **public List<Course> retrieveCourses(String studentId)** - Retrieve all courses a student is registered for
* **public Course retrieveCourse(String studentId, String courseId)** - Retrieve details of a specific course a student is registered for
* **public Course addCourse(String studentId, Course course)** - Add a course to an existing student

Refer to these files at the bottom of the article for exact implementation of the Service <kbd>StudentService</kbd> and the model classes <kbd> Course </kbd> and <kbd>Student</kbd>.
<br>
* src/main/java/com/in28minutes/springboot/model/Course.java
* src/main/java/com/in28minutes/springboot/model/Student.java
* src/main/java/com/in28minutes/springboot/service/StudentService.java

### 3. Adding a Couple of GET Rest Services

The Rest Service <kbd>StudentController</kbd> exposes a couple of get services.

* <kbd>@Autowired private StudentService studentService</kbd> : We are using Spring Autowiring to wire the student service into the StudentController.
* <kbd>@GetMapping("/students/{studentId}/courses")</kbd>: Exposing a Get Service with studentId as a path variable
* <kbd>@GetMapping("/students/{studentId}/courses/{courseId}")</kbd>: Exposing a Get Service for retrieving specific course of a student.
* <kbd>@PathVariable String studentId </kbd>: Value of studentId from the uri will be mapped to this parameter.

### 4. Integration Testing the Get Rest Service

When we are writing an integration test for a rest service, we would want to launch the entire spring context.

* <kbd>@SpringBootTest(classes = StudentServicesApplication.class, webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)</kbd> : Launch the entire Spring Boot Application on a Random Port

* <kbd>@LocalServerPort private int port;</kbd>: Autowire the random port into the variable so that we can use it to create the url.
* <kbd>createURLWithPort(String uri)<kbd>: Utility method to create the url given an uri. It appends the port.
* <kbd>HttpEntity<String> entity = new HttpEntity<String>(null, headers);<kbd>: We use entity so that we have the flexibility of adding in request headers in future.
* <kbd>restTemplate.exchange(createURLWithPort("/students/Student1/courses/Course1"),HttpMethod.GET, entity, String.class)</kbd>: Fire a GET request to the specify uri and get the response as a String.
* <kbd>JSONAssert.assertEquals(expected, response.getBody(), false)</kbd>: Assert that the response contains expected fields.