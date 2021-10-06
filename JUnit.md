# Intro to Junit
<br>
Let's say you have an amazing application that's running well, but you'd like to make some changes to it. Without techniques such as JUnit this would be a very dangerous thing to do. Writing unit tests is very different from writing regular code. We'll start with the heart of JUnit, annotations. Then we'll move on to assertions. We also dive into some more advanced topics such as (indistinct) and running test parallel.

### Prerequisite
Basic Java and experience working with an IDE.

### Unit testing
Unit testing is a software testing method by which individual units of source code—sets of one or more computer program modules together with associated control data, usage procedures, and operating procedures—are tested to determine whether they are fit for use.

### Advantages of unit testing
1. Validate the smallest unit of software.
2. Find bugs easy and early.
3. Save time and money.
4. Can force developers to write better and cleaner code.

**Quiz:**
1. Why do we need more testing than just unit testing?
<br>
2. What does unit testing do for code quality?
<br>
3. What are the advantages of TDD for your software?
<br>
**_Note: Be aware that, only performing unit testing will not catch all the bugs._**

### Junit
* Unit testing framework for java.
* Part of the xUnit series.
* Enables automated unit testing.
* Must-have for TDD.

### Setting up Junit for eclipse

**Assumption:** Eclipse and SDK is installed.
<br>
**Steps:**
1. Create a new project.
<kbd>
  <img style="opacity: 0.5;;" src="https://github.com/McGill-ECSE429-Fall2021/tutorials-public/blob/main/figs/Create_Project1.png" height="400">
<br>
  <img style="opacity: 0.5;;" src="https://github.com/McGill-ECSE429-Fall2021/tutorials-public/blob/main/figs/Create_Project2.png" height="300">
<br>
  <img style="opacity: 0.5;;" src="https://github.com/McGill-ECSE429-Fall2021/tutorials-public/blob/main/figs/Create_Project3.png" height="300">
</kbd>
<br>
2. Update the properties and add the following dependency.
<br>
<kbd>

    <properties>
      <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
      <maven.compiler.source>16</maven.compiler.source>
      <maven.compiler.target>16</maven.compiler.target>
    </properties>
    <dependency>
      <groupId>org.junit.jupiter</groupId>
      <artifactId>junit-jupiter</artifactId>
      <version>5.7.2</version>
      <scope>test</scope>
    </dependency>
</kbd>
<br>
3. Test setup.
<br>
Please make sure your test runner is set to Junit5.
<br>
<hbd>
  <img style="opacity: 0.5;;" src="https://github.com/McGill-ECSE429-Fall2021/tutorials-public/blob/main/figs/junit_runner.png" height="300">
</kbd>