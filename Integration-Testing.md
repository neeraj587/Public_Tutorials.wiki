# Introduction to Spring Boot








# Integration Testing Against a Real Database
### Key 1: Choosing the right interaction to test 
### Key 1: Make your tests fast by using test slices.
The spring boot test module includes a number of annotation test slices. Each test slide loads only the parts of the configuration that are required to test the slice of your application which can drastically speed up your tests.
### Key 3: In-memory database is not equal to the production database.
Springboot provides a convenient way to set up an environment with an embedded database such as age two or age as SQL to test our database interactions. Even though each tool comes with compatibility mode for my SQL or Postgres. However, if compatibility is not in sync with the version of DB you're using, you can almost get lulled into a false sense of security, thinking that all SQL interactions are fine. What is the alternative? How can we mitigate such risks with test containers? This container is a lightweight library that provides throwaway instances of a common database in a docker container. But without requiring complex setups for developers, we can define exactly which database type and version we want to work with. We don't need to worry about tests, having polluted the database, or left things in a broken state as each time our test starts with a fresh instance. By choosing right interactions to test, using test slices with embedded databases or test containers. We can produce integration tests with more efficiency and with more reliability to deliver first-class software.
### Writing Integration Test for JPA Repository



# IntegrationTesting Against a Web Controller
# Integration Testing For a Client App