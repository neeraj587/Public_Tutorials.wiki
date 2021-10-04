Whenever you are using any framework, you'll often find yourself using common libraries that go well with it. For unit testing, you really want to minimize the dependencies. This is the point where it's time to meet the Mockito library. Mockito is a testing library that helps stubbing and mocking objects. "Mocking" means that we're going to create an isolated version of the object that we can influence, rather than the real one. This will help us to keep our dependencies to a minimum, and isolate our test to be truly testing the simple unit.
<br>
<kbd>
  <img style="opacity: 0.5;;" src="https://github.com/McGill-ECSE429-Fall2021/tutorials-public/blob/main/figs/Mockitoflow.png" height="200">
</kbd>
## Adding the dependency for Mockito:

Add the following block of code to your dependency file (POM).
<kpd>

    <dependency>
      <groupId>org.mockito</groupId>
      <artifactId>mockito-junit-jupiter</artifactId>
      <version>2.23.4</version>
      <scope>test</scope>
    </dependency>        
    <dependency>
      <groupId>org.mockito</groupId>
      <artifactId>mockito-core</artifactId>
      <version>3.8.0</version>
      <scope>test</scope>
    </dependency>    
</kpd>

<br>
Update the project.


## Methods to create mocks:
Mockito provides several methods to create mock objects:
* Using the **@ExtendWith(MockitoExtension.class)** extension for JUnit 5 in combination with the **@Mock** annotation on fields
* Using the static **mock()** method.
* Using the **@Mock** annotation.

## A simple example for Mockito (using when.thenReturn()):
<kbd>
  <img style="opacity: 0.5;;" src="https://github.com/McGill-ECSE429-Fall2021/tutorials-public/blob/main/figs/MockwhenThenReturn.png" height="200">
</kbd>

Create a test class **CalculateMethodMockitoTest** and add the following code in your class:
<kpd>

    @ExtendWith(MockitoExtension.class)
    public class CalculateMethodMockitoTest {
	
	@Mock
	CalculateMethods calculateMethods;
	
	@BeforeEach
	public void setupMock() {
		Mockito.when(calculateMethods.divide(6, 3)).thenReturn(2.0);
		
	}
	@Test
	public void testDivide() {
		assertEquals(2.0, calculateMethods.divide(6, 3));
	}
    }
</kpd>

Now run the test. It should pass, change the value for mockito return to 1.0 and then again run the test, validate the result it should fail now.
<br>
<kbd>
  <img style="opacity: 0.5;;" src="https://github.com/McGill-ECSE429-Fall2021/tutorials-public/blob/main/figs/Mockito.png" height="400">
</kbd>
# 
_Note: As a prerequisite, you need to write a sample code for calculateMethod class in your java source folder. Initialize the constructor and define a method divide._

Reference: [here](https://www.vogella.com/tutorials/Mockito/article.html)