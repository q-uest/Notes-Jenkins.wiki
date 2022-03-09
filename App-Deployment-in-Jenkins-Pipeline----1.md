The summary of steps to be performed for an application deployment:

1) Get the application code/scripts from the SCM Repo and perform Static Code Analysis with SonarQube 
2) Build the Docker image of the application and push into Repository (Nexus) 
3) Identify if there is any misconfiguration with the application Helm Charts
4) Push the application helm charts to Nexus 
5) Get manual approval for deployment (option to be given on Email as well as Online)
6) Deploy application onto K8s cluster
7) Perform a smoke test of the deployment
8) Notify users about the deployment with details such as Job Name, Build#, Build URL, Build Result etc.


**The application code + jenkinsfile,Dockerfile etc. are available @ https://github.com/q-uest/CICD_Java_gradle_application**


** Get the code from Repo and perform Static Code Analysis with SonarQube **

```
pipeline{
       agent any
        environment{
        VERSION = "${env.BUILD_ID}"
    }
    stages{
        stage('Get SCM Repository'){
            steps 
            {
            checkout([$class: 'GitSCM', branches: [[name: '*/main']], extensions: [], userRemoteConfigs: [[url: 'https://github.com/q-uest/CICD_Java_gradle_application.git']]])
            }
        }
        stage("sonar quality check"){
            steps{
                script{
                    withSonarQubeEnv(credentialsId: 'ram-sq') {
                            sh 'chmod +x gradlew'
                            sh './gradlew sonarqube'
                    }

                    timeout(time: 1, unit: "HOURS")
                    {
                      def qg = waitForQualityGate()
                      if (qg.status != 'OK') 
                      {
                           error "Pipeline aborted due to quality gate failure: ${qg.status}"
                      }
                    }

                }  
            }
        }
       }
}

````
**Build Docker image of the application & Push it onto Nexus repo**


* Dockerfile  ( Stored in the SCM along with Jenkinsfile & others) :
  
  1) Build image

     * Start a container with the base image openjdk:11.
     * Copy the SCM repo contents of the application from the job's workspace into the container.
     * Generate the build with gradle.

  2) Copy the application WAR file into a tomcat container at the required path.


```
# this is multi stage 

FROM openjdk:11 as base 
WORKDIR /app
COPY . . 
RUN chmod +x gradlew
RUN ./gradlew build 

FROM tomcat:9
WORKDIR webapps
COPY --from=base /app/build/libs/sampleWeb-0.0.1-SNAPSHOT.war .
RUN rm -rf ROOT && mv sampleWeb-0.0.1-SNAPSHOT.war ROOT.war
```

* Build the image & Push it onto Nexus Repo:

```
stage("docker build & docker push"){
            steps{
                script{
                    withCredentials([string(credentialsId: 'docker_pass', variable: 'docker_password')]) {
                             sh '''
                                docker build -t 34.125.214.226:8083/springapp:${VERSION} .
                                docker login -u admin -p $docker_password 34.125.214.226:8083 
                                docker push  34.125.214.226:8083/springapp:${VERSION}
                                docker rmi 34.125.214.226:8083/springapp:${VERSION}
                            '''
                    }
                }
            }
        }
```