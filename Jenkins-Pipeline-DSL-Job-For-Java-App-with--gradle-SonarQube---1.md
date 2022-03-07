
To start with a simple example, the application job runs only Sonarqube quality check against the Java code. Gradle is used as a package manager here.

```
pipeline{
       agent any
        environment{
        VERSION = "${env.BUILD_ID}"
    }
    stages{
        stage("sonar quality check"){
            steps{
                script{
                    withSonarQubeEnv(credentialsId: 'ram-sq') {
                            sh 'chmod +x gradlew'
                            sh './gradlew sonarqube'
                    }

                    
                      def qg = waitForQualityGate()
                      if (qg.status != 'OK') {
                           error "Pipeline aborted due to quality gate failure: ${qg.status}"
                      }
                    

                }  
            }
        }
       }
}
```

The important configuration on the kubernetes cluster to be done on Jenkins Master were:


1) Downloading the required Sonarqube plugins

2) Create Webhook on Sonarqube server. Provide Jenkins Endpoint like, "http://10.102.124.212:8080/sonarqube-webhook/" with or without secret. 

3) Configure Sonarqube server details @ "System Configuration" of Jenkins Master. The information to be provided are, 

   - Server URL: http://10.99.206.207:9000 (Sonarqube's service IP & Port).
   - Server Authentication Token.
   - Webhook Secret (in the "Advanced" section of "sonarqube server"), if provided while configured it on Sonarqube.


