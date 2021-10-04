Whenever you are using any framework, you'll often find yourself using common libraries that go well with it. For unit testing, you really want to minimize the dependencies. This is the point where it's time to meet the Mockito library. Mockito is a testing library that helps for stubbing and mocking objects. "Mocking" means that we're going to create an isolated version of the object that we can influence, rather than the real one. This will help us to keep our dependencies to a minimum, and isolate our test to be truly testing the simple unit.

## Adding the dependency for Mockito:

Add the following block of code to your dependency file (POM).
