# Introduction:

### What and Why?
<br>
You can think of Docker as a platform to develop, deploy and run applications with containers. This means that your application works in exactly the same environment whether that's on your computer or someone else's.

### Installation
1. Install docker on mac: [Steps to follow](https://docs.docker.com/desktop/mac/install/)
2. Install docker on windows: [Steps to follow](https://docs.docker.com/desktop/windows/install/)

# Working with Docker
### Using Images

Docker Image Commands:
<br>
* docker image ls -a
* docker image rm <image_id>
* docker image rm $(docker image ls -a -q)
### Running a Container
A Container is a running Docker image. So in this section on containers, let's create our own Docker file that we'll run in a container. Let's use the Ubuntu image from the previous demo, and let's add Python on top.

Follow on-screen demo for the following commands: 
* docker container build -it first .
* docker container run -it first .
* docker container ls -a -q
* docker container rm <id>

### Docker Under the Hood
The docker daemon runs on your host operating system. A daemon is just a computer program that runs as a background process. The daemon exposes a REST API. This REST API specifies interfaces which other tools can use to talk to the daemon and tell it what to do. The command-line interface, or docker CLI, is the most common means of communicating with the docker daemon. The docker daemon creates and manages Docker objects. These are images, containers, networks, and volumes. So this is a client server architecture. The daemon is the server and is always listening out for any requests, and the docker CLI that we've been using all along is one of the clients that you can use to communicate with the server and tell it what to do.
<kbd>
  <img style="opacity: 0.5;;" src="https://github.com/McGill-ECSE429-Fall2021/tutorials-public/blob/main/figs/Docke.png" height="400">

# CI and Deployment with Docker
### Continuous Integration: Travis file  
### Setup GitHub and Travis for CI 
### Application Deployement with Docker
### Application lifecycle with CI and Docker

 
