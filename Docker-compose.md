# Integrating the Application

![](https://miro.medium.com/max/453/1*QVFjsW8gyIXeCUJucmK4XA.png)

Docker-compose is an amazing tool to connect Docker containers together and manage them at the same time. With only one command the three containers used in the project are created and connected on the same network as "services".

## Spring-app Service

This service uses the Spring app image and it adds the project to our Jenkins server and starts the application server. For this reason it needs information stored in environment variables, The elastic server and Jenkins information.

## Elastic Server Service

This service starts the Elastic Server and attaches a volume to the container so that the information stored is not lost.

## Jenkis Service

This service starts our Jenkins container. Docker is needed for our Jenkins to work so the docker service from our host is linked to the container, as well as its own information folder located in this project's jenkins/data folder. 

## Testing docker-compose.yml

This special version of our docker-compose file only runs the elastic server and spring app containers to run the tests provided. They have no volumes so that they start fresh every time a test is run. It is located on the test folder.

## Networks
There are two networks needed for the docker-compose to work, elastic and test_elastic. The elastic network is the one used for the project normally. It connects the spring app, jenkins, and elastic server together. The elastic_test network, on the other hand, is used only for testing purposes. Only the test containers and the jenkins container are on that network. 