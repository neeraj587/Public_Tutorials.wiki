
In this tutorial, we'll learn a brief about the following concepts:

1. API & API type
2. Postman: Introduction and installation
3. Demo on CRUD operation using postman
4. Break: exercise 
5. Exploratory Testing: Introduction & terminologies
6. Short demo (5 minutes time-boxed) on exploratory testing
7. Questions?

# 1. Application Programming Interface
An API (Application Programming Interface) is a software-to-software interface that enables two applications to exchange data among each other. 
<kbd>
  <img style="opacity: 0.5;;" src="https://github.com/McGill-ECSE429-Fall2021/tutorials-public/blob/main/figs/API.png" height="600">
</kbd>
### A. API verbs
**GET**: Request to retrieve resource representation/information. As GET requests do not change the state of the resource, these are said to be safe methods. 
<br>
Standard response code: 200 (OK)
<br>
<br>
**POST**: Request to create new subordinate resources, e.g., a file is subordinate to a directory containing it or a row is subordinate to a database table.
<br>
Standard response code: 201 (Created)
<br>
<br>
**PUT**: Requests primarily to update an existing resource (if the resource does not exist, then API may decide to create a new resource or not).
<br>
Standard response code: 200 (OK) or 201 (Created)
<br>
<br>
**DELETE**: As the name applies, DELETE requests are used to delete resources (identified by the Request-URI). A successful response of DELETE requests SHOULD be HTTP response code 200 (OK) if the response includes an entity describing the status, 202 (Accepted) if the action has been queued, or 204 (No Content) if the action has been performed but the response does not include an entity.
<br>
<br>
**IDEMPOTENCY**:
<br>
<br>
**SAFETY**:
<br>
<br>
Sample url: https://api.github.com/users/octocat 
<br>
<br>
### A. API verbs
**REST**: (Representation State transfer) -  This is a very common way of creating APIs. When you make a REST API, you're following a set of standards laid out in the doctoral thesis of a guy named Roy Fielding. Probably most APIs created today are RESTful in nature, and if you aren't sure what kind of API you're working with, a good guess is that it's RESTful. In really simple terms, a RESTful API is one that consistently applies the actions that we talked about before, like GET, POST, PUT and DELETE, to resources, we could call these nouns, which are usually a URL that may have some parameters. We've got verbs, and nouns, working together in a RESTful API.
<br>
<br>
**SOAP**: This stands for Simple Object Access Protocol approach. So we won't get into too much detail on how SOAP APIs work, but they are very popular, and they were much more popular before. There are still many of them around, so it's worth knowing about them, and being aware that you might run into them. So the biggest difference between REST and a SOAP API, is that a SOAP API is more standardized. It needs to follow a stricter set of rules than a REST API. These rules are known as the Web Services Description Language, or WSDL, and they define what form a SOAP message should take, and also what the response should look like. So this does have some advantages, compared to REST API, in that it's self-documenting. So if you give someone the XML that has the rules for a SOAP API, you can build up the entire API, and there's tools that will do this automatically. But, it also has some disadvantages, in that any changes to the specification, require all users of the API to rebuild the entire thing. So it helps keep things more controlled, but it also means that there's less independence between the server and the client. 
<br>
<br>
**GraphQL**: There are also some other types of APIs that you might hear about, such as GraphQL. So, we won't get into these too much, but GraphQL is kind of trying to bridge the gap between REST and SOAP in some ways, so it's a little bit more standardized rules, but it still has some of the freedom of REST APIs.
<br>
<br>
**Hypermedia**: Then one last thing that I wanted to mention, is hypermedia. So, you might have heard about hypermedia APIs, or you might not, but really, it's just a term that describes a way of using RESTful APIs, in a way that the API itself tells you what commands are available to use. Really, this is something that should be familiar to you already. In essence, when we send a request to the server, we get back the actions that are available to you, for the object that you're looking at. And if this sounds confusing, it shouldn't be, because we're actually pretty used to it. This is exactly what happens when we go to a web page. You ask for a resource, you get back the page, and on that page, there are links that allow you to go to other places on the web. This is the same thing, except at an API level. So, doing this helps make APIs work a little bit better, a little bit more web like, in the way that they work, and so many people suggest that if you're working with REST APIs, you should use a hypermedia approach.
<br>
<br>
_Talk about the importance of Documentation and author of the API._

# 2. Postman

If we want to test APIs, we're going to need to use a tool that will let us easily send and receive commands to the APIs that we're testing. 
Postman is a very intuitive and easy to use tool when it comes to API testing. It's free to use and it has a large active user base, so there's many resources if you find yourself Googling for answers. 

_**Postman is an application used for API testing. It is an HTTP client that tests HTTP requests, utilizing a graphical user interface, through which we obtain different types of responses that need to be subsequently validated.**_

### Installation

_Step 1_: Go to [https://www.postman.com/downloads/](https://www.postman.com/downloads/) 
Add the image.
<
_Step 2_: Download the file best suitable based on the configuration of your computer.
_Step 3_: Follow on-screen instructions and install it.

# 3. Demo: Postman
# 4. Excercise: 10 mins
Let’s take a break now and do a bit of exercise on our own.
<br>
**Challenge**
<br>
_I want you to go through this API_ [https://dog.ceo/dog-api/](https://dog.ceo/dog-api/) _and figure out what you think is interesting or important in this API. So the idea of this challenge is to try and map out all the different paths that you might want to test in this API. You can write them down in any way you want, maybe in a mind map or just a list, but try to create a fairly comprehensive summary of the API paths and commands that should be tested. As I mentioned, there are a few different sources of information that can help you with this. You can look at the documentation that is provided on this site, as well as some of the values returned by various calls that you use_.
# 5. Exploratory Testing: Introduction & Terminologies
# 6. Demo: Exploratory Testing
# 7. Questions?
