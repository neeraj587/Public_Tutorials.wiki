# First Test:
* Write some code that we can test.
* Add test class.
* Write test.
* Run test.

Add a class named _Code_ and copy-paste the following code.
<br>
"paste the code block here for Code"
<br>
Add a test class named _CodeTest _ and copy-paste the following code.
<br>
"paste the code block for test
<br>
Run the test and should see the test passes.
<br>
<kbd>
  <img style="opacity: 0.5;;" src="https://github.com/McGill-ECSE429-Fall2021/tutorials-public/blob/main/figs/Firstrun.png" height="350">
</kbd>
<br>

_Excercise: Do it for the failure flow._
<br>

## 1. Annotations
* Starts with @
* JUnit uses them a lot
* Source code metadata 
JUnit Annotations is a special form of syntactic meta-data that can be added to Java source code for better code readability and structure.
<br>
Example: we have already seen an example of annotation in our previous exercise of CodeTest. Some of the popular annotations are:
<br>
@Test, @Before, @BeforeClass, @After, @AfterClass and _@Ignores_. There are many more others, I'll let you explore this part.

## Write and Run test classes and methods:
Create a class **BankAccount** and copy-paste the following code:

<kbd>
public class BankAccount {
	private double balance;
	private double minBalance;
	
	public BankAccount(double balance, double minBalance) {
		this.balance = balance;
		this.minBalance = minBalance;
	}
	//Getter 
	public double getBalance() {
		return balance;
	}

	public double getMinBalance() {
		return minBalance;
	}
	//methods
	public double withdraw(double amount) {
		if(balance-amount > minBalance) {
			balance -= amount;
			return balance;
		}
		else {
			throw new RuntimeException();
		}
	}
	
	public double deposit(double amount) {
		balance += amount;
		return balance;
		
	}
}
</kbd>
<br>
Create a Test class **BankAccountTest** and copy-paste the following code:
<br>
<kbd>
public class BankAccountTest {
	
	@Test
	public void testWithdraw() {
		BankAccount bankAccount = new BankAccount(500, -1000);
		bankAccount.withdraw(300); 
		assertEquals(200, bankAccount.getBalance());
	}
</kbd>
<br>
Run the test. 
<br>
Exercise: Trigger the exception. Write a test method for deposit and check both success and failure scenarios.
<br>

## 2. Display Name
* Improves the report.
* Adding a display name for a test.
* How? using an annotation!

So we have written our first unit tests already. That's great. Let's inspect how we can improve the report that is coming out of this test using the display name. Display name is an annotation that allows us to replace a default name with a custom name. This allows us to make the report more descriptive.

**Exercise:** 
Add the following code under @Test annotation of your test class and execute the test. Identify the difference.
<br>
<kbd>
@DisplayName("Withdraw 500 successfully")
<br>
<br>
@DisplayName("Deposite 500 successfully")
</kbd>
<br>
<kbd>
  <img style="opacity: 0.5;;" src="https://github.com/McGill-ECSE429-Fall2021/tutorials-public/blob/main/figs/dname.png" height="350">
</kbd>

## 3. Assertions:
* Check the outcome of the test.
* If the assertion fails, the * test fails.
* Assertion class in **org.junit.jupiter.api** package.
* Many assertions available.

Assertions are used to check a certain condition. If an assertion fails, the test fails. We can find the assertions in the assertions class in the org.junit.jupiter.api package. We usually use a static import for this one so that we can use all the methods without having the assertions. in front of them. There are very many methods inside this class, and they're all used to perform the actual tests. We have seen one already, assertEquals. you can find full list of assert statements [here](https://junit.org/junit4/javadoc/4.12/org/junit/Assert.html#assertNotEquals(double,%20double,%20double)).

**Exercise:**
<br>
Add the following code into your **BankAccountTest** class: 

<kbd>

   public void testWithdrawNotStuckAtZero() {

		BankAccount bankAccount = new BankAccount(500, -1000);
		bankAccount.withdraw(500);
	        assertNotEquals(0, bankAccount.getBalance());
}
</kbd>
<br>
Run the test.
<br>
Show demo on isActive bank account and accountHolderName. (assertTrue & assertNotNull).
## 4. Assumptions:
Assumptions are a way of setting conditions for executing a test. If we meet the assumption, the test will get executed. If we don't meet the assumption, the test won't be executed. Assumptions are in a class in the **org.junit.jupiter.api** package. This class contains methods that will test assumptions. The main difference between assertions and assumptions is that a failed assumption does not lead to a failed test but to an aborted test instead.

<kbd>
  <img style="opacity: 0.5;;" src="https://github.com/McGill-ECSE429-Fall2021/tutorials-public/blob/main/figs/assumption.png" height="350">
</kbd>

**Exercise**: Follow the demo on the previous **assertTrue** example. (assumeTrue, bankAccount is not null).

<kbd>
  <img style="opacity: 0.5;;" src="https://github.com/McGill-ECSE429-Fall2021/tutorials-public/blob/main/figs/assume.png" height="250">
</kbd>

## 5. Test Ordered Execution:

Create a new test class **BankAccountOrderedExecution** inside test and paste the following code:

<kpd>
    
    public class BankAccountOrderedExecution {

	static BankAccount bankAccount = new BankAccount(0, 0);
	
	@Test
	public void testWithdraw() {
		bankAccount.withdraw(300); 
		assertEquals(200, bankAccount.getBalance());
	}
	@Test
        public void testDeposit() {
		bankAccount.deposit(500);
		assertEquals(500, bankAccount.getBalance());
   }
</kpd>

* Run the test. And Analyse the issue. Run for one method should fail.
<br>
Now update the code with the following snippet and run it again.
<kpd>

    @TestMethodOrder(MethodOrderer.OrderAnnotation.class)
    public class BankAccountOrderedExecution {

	static BankAccount bankAccount = new BankAccount(0, 0);
	
	@Test
	@Order(2)
	public void testWithdraw() {
		bankAccount.withdraw(300); 
		assertEquals(200, bankAccount.getBalance());
	}

	@Test
	@Order(1)
       public void testDeposit() {
		bankAccount.deposit(500);
		assertEquals(500, bankAccount.getBalance());
        }

     }
</kpd>

## 6. Nested tests:
* Uses to control the relationship between tests.
* Useful when: feature separation; code organized around method or feature.

We have just seen test execution and how we can influence the order of our tests. With nested tests, we can control the relationship between tests. This can, for example, be useful when you would want to separate a certain feature or a specific method and organize your code around it. It is often also used to execute, in case of certain conditions, such as when you, when something is not found, when something is found, and for example, when an exception gets thrown.

**Exercise:**
Create a test class BankAccountNested and use the following code:

<kpd>

    public class BankAccountNested {

	@Test
	public void testWithdraw() {
		BankAccount bankAccount = new BankAccount(500, -1000);
		bankAccount.withdraw(300); 
		assertEquals(200, bankAccount.getBalance());
	}

	@Test
        public void testDeposit() {
		BankAccount bankAccount = new BankAccount(500, 0);
		bankAccount.deposit(500);
		assertEquals(1000, bankAccount.getBalance());
      }
	
       @Nested
       class WhenBalanceEqualsZero {
	   @Test
	   public void testWithdrawMinimumBalanceIs0() {
		BankAccount bankAccount = new BankAccount(0, 0);
		assertThrows(RuntimeException.class, () -> bankAccount.withdraw(500));
		}
	    @Test
		public void testWithdrawMinimumBalanceNegative1000() {
		BankAccount bankAccount = new BankAccount(0, -1000);
		assertEquals(-500, bankAccount.withdraw(500));
		}	   
       }		  
	
    }

</kpd>

Run the test. 

## 7. Dependency Injection:
* Less tightly coupled classes.
* Separation of concerns.
* No need to manually create the instance; we get it handed to us.
* In our case, **no new BankAccount(0,0)** anymore!
Dependency injection is a way of having less tightly coupled classes, which is a good thing. Definitely for tests because it encourages separation of concerns even more, which is what we want when we're only testing units. Dependency injection occurs when we don't need to create the instance but we just get it handed to us. Dependency injection can be done in several ways on the field of a class but also on the method and the constructor parameters.

**Example:** In the figure you can see an example of some pseudocode with dependency injection and without dependency injection. First, we have the without dependency injection. We have some sort of class, a car, and this car, it has an engine, and we need to instantiate this engine, either here or in the constructor or whenever we want to use it first. Then we have the rest of the code of the class. With dependency injection, we actually have the @Inject annotation, and the framework will be giving us our Engine object. So no need to instantiate it before moving on with the rest of your code. And this is on the field level but this can also be done on the method and on the constructor level.
<br>
<kbd>
  <img style="opacity: 0.5;;" src="https://github.com/McGill-ECSE429-Fall2021/tutorials-public/blob/main/figs/DependencyInj.png" height="350">
</kbd>

## 8. Repeated Test:
* Use @RepeatedTest.
* Great for executing multiple times and testing the responses after the first time.
<br>
We can repeat a test a certain number of times. You might guess how, using an annotation of course. We use the @RepeatedTest annotation for this, and this is great for several reasons. For example, testing the behaviour of an endpoint when you access it multiple times.

**Exercise:** 
Create a test class **BankAccountRepeatedTest** and use the following code.
<kpd>

    public class BankAccountRepeatedTest {
	
	   @Test
	   @RepeatedTest(5)
	   public void testDeposit() {
			BankAccount bankAccount = new BankAccount(500, 0);
			bankAccount.deposit(500);
			assertEquals(1000, bankAccount.getBalance());
	   }

    }
</kpd>
Run the test.
<br>
<kbd>
  <img style="opacity: 0.5;;" src="https://github.com/McGill-ECSE429-Fall2021/tutorials-public/blob/main/figs/RepeatedTest.png" height="350">
</kbd>

## 9. Parameterized Test:
We've just learned how to repeat a test a certain number of times. This becomes way more interesting, combining it with parameterized tests. Using the @ParameterizedTest annotation enables us to specify a data source for our parameters. And when we want to run the test, a certain number of times, we can do so with different parameters.

**Exercise:** Create a test class called **BankAccountParameterizedTest** and copy-paste the following code:

<kpd>

    public class BankAccountParameterizedTest {
	@Test
	@ParameterizedTest
	@ValueSource(ints = {100, 200, 500, 800})
	@DisplayName("Depositing successfully")
       public void testDeposit(int amount) {
		BankAccount bankAccount = new BankAccount(0, 0);
		bankAccount.deposit(amount);
		assertEquals(amount, bankAccount.getBalance());
       }
	
     }
</kpd>
* Run the test.
<br>
<kbd>
  <img style="opacity: 0.5;;" src="https://github.com/McGill-ECSE429-Fall2021/tutorials-public/blob/main/figs/ParameterizedTest.png" height="350">
</kbd>

## 10. Lifecycle-control: Before and after

Many cases, you would want to do something before and after your tests. We can perform certain actions before and after our test methods using, well, of course, annotations.
<br>
**Exercise**: Follow on-screen demo.
<br>
Reference for more exploration: [here](https://www.vogella.com/tutorials/JUnit/article.html#junit5).