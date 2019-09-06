# Dockerizing the application

![](https://logz.io/wp-content/uploads/2016/01/docker-facebook-1024x536-1-1024x536.png)

The Dockerfiles are essential in this project to make it portable and easy to setup in an environment only needing Docker to work. The Spring app and the Jenkins build needed custom Dockerfiles to create a Continuous Integration environment. All of the images used in the project are available on DockerHub for easy access.

## Jenkins Dockerfile

![](https://miro.medium.com/max/800/1*LOFbTP2SxXcFpM_qTsUSuw.png)

A custom Jenkins image was needed to edit specific configurations of our project. For this purpose a jenkins configuration structure was created. The Jenkins folder contains all of the necessary configurations to be used on our custom Jenkins.  

```bash
jenkins/
├── data
│   ├── config.xml
│   ├── init.groovy.d
│   │   └── disable_script_security.groovy
│   ├── jobs
│   │   └── elastic_search
│   │       ├── config.xml
│   │       └── workspace
│   │           └── elastic_search.groovy
│   └── users
│       └── admin
│           └── config.xml
└── run_job.sh

```

This structure configures an initial user, named admin, that can be used to access to Jenkins. Users on this custom build have minimal permissions. The elastic_search folder is our base project with a .groovy file with the pipeline information for our project. This is executed automatically when the project is run.

Image: https://cloud.docker.com/u/dafg/repository/docker/dafg/jenkins
Tutorial: https://www.linkedin.com/pulse/build-custom-jenkins-2-docker-image-konstantinos-demiris
## Spring Application Dockerfile

![](https://javatutorial.net/wp-content/uploads/2017/12/spring-featured-image.png)

This image is built using an Alpine base with the purpose of being lightweight. The needed Java Development Kit is installed and the Java environment variables are configured. This application was created using Gradle. Taking advantage of this we can use the gradlew script to skip installing gradle on our image ourselves. This script downloads everything needed to execute the project's targets. When the container runs a special script, run_job.sh runs. This adds the build job inside our Jenkins server.

Image: https://cloud.docker.com/u/dafg/repository/docker/dafg/elasticsearch

## Test Dockerfile

This Dockerfile is similar to the Spring App Dockerfile. Since it is for testing it does not need to connect to our jenkins container. If any testing specific dependencies are needed they can be added to this file.
