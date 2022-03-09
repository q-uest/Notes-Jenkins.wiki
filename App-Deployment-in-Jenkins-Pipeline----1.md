The summary of steps to be performed for an application deployment:

1) Static Code Analysis with SonarQube 
2) Build image of the application
3) Identify if there is any misconfiguration with the application Helm Charts
4) Push the application helm charts to Nexus 
5) Get manual approval for deployment (option to be given on Email as well as Online)
6) Deploy application onto K8s cluster
7) Perform a smoke test of the deployment
8) Notify users about the deployment with details such as Job Name, Build#, Build URL, Build Result etc.


