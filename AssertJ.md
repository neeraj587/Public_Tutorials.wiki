The [AssertJ](https://assertj.github.io/doc/) project provides fluent assertion statements for test code written in Java. These assert statements are typically used with Java JUnit tests. The base method for AssertJ assertions is the **assertThat** method followed by the assertion.

## Using AssertJ with Maven:
Please add the following dependency in your POM file:

<kbd>

    <dependency>
      <groupId>org.assertj</groupId>
      <artifactId>assertj-core</artifactId>
      <version>3.20.2</version>
      <scope>test</scope>
    </dependency>
</kbd>

## Exercise:
###  Using Matchers with AssertJ
Please follow along with the demo on screen:
[detailed tutorial](https://www.vogella.com/tutorials/AssertJ/article.html)

### Creating customer matchers with AssertJ 
Step 1. Create a class that extends AbstractAssert. Use the following code:
<kbd>

    public class PlayerAssert extends AbstractAssert<PlayerAssert, Player> {
      public static PlayerAssert assertThat(Player player){
          return new PlayerAssert(player);
       }

       public PlayerAssert(Player player){
           super(player, PlayerAssert.class);
       }

     public PlayerAssert hasName(String expectedName){

         isNotNull();
         if(!actual.getName().equals(expectedName)){

             failWithMessage("Expected name: " + expectedName + ", but was: " + actual.getName());
         }

         return this;
     }

  }
</kbd>
<br>
Step 2. Create a static assertThat method returning the PlayerAssert class.
<br>
<kbd>

    public static PlayerAssert assertThat(Player player){
        return new PlayerAssert(player);
     }
</kbd>

Step 3. Create a customer matcher method that returns PlayerAssert. Call isNotNull() to make sure the argument is present and use failWithMessage() to cause the test to fail following the logical test.
<kbd>

     public PlayerAssert hasName(String expectedName){

         isNotNull();
         if(!actual.getName().equals(expectedName)){

             failWithMessage("Expected name: " + expectedName + ", but was: " + actual.getName());
         }

         return this;
     }
</kbd>

Step 4. Call the customer assertThat created in your test class and run the test.
<kbd>

    public class PlayerStatisticsTestCustomMatcher {
      @Test
      public void playerConstructorAssignsName(){
          Player player = new Player("Stuart", 30);
          PlayerAssert.assertThat(player).hasName("Stuart");
        
    }

</kbd>