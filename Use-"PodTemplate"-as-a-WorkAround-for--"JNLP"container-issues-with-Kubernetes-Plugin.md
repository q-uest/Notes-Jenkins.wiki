


### -- Issues with the default "jnlp" container used by Kubernetes plugin to launch an agent in Jenkins

   As long as not making any changes to the default Resource Requests/Limits to the container template, it works well.  If you make changes to it, all theJenkins jobs are getting stuck and it fails to create the container. The reason for this is yet to be found.




### Work Around: Use "podTemplate" ; Generate it with required parameters from "Pipeline Syntax":

```
podTemplate(cloud: 'kubernetes', containers: [containerTemplate(args: '', command: '', image: 'jenkins/inbound-agent:latest', livenessProbe: containerLivenessProbe(execArgs: '', failureThreshold: 0, initialDelaySeconds: 0, periodSeconds: 0, successThreshold: 0, timeoutSeconds: 0), name: 'jnlp',resourceLimitCpu: '500m', resourceLimitEphemeralStorage: '', resourceLimitMemory: '1000Mi', resourceRequestCpu: '500m', resourceRequestEphemeralStorage: '', resourceRequestMemory: '1000Mi', workingDir: '/home/jenkins/agent')], namespace: 'jenkins') {
```

### The below simple pipeline job works fine when added to the above podTemplate:

```
podTemplate(cloud: 'kubernetes', containers: [containerTemplate(args: '', command: '', image: 'jenkins/inbound-agent:latest', livenessProbe: containerLivenessProbe(execArgs: '', failureThreshold: 0, initialDelaySeconds: 0, periodSeconds: 0, successThreshold: 0, timeoutSeconds: 0), name: 'jnlp',resourceLimitCpu: '500m', resourceLimitEphemeralStorage: '', resourceLimitMemory: '1000Mi', resourceRequestCpu: '500m', resourceRequestEphemeralStorage: '', resourceRequestMemory: '1000Mi', workingDir: '/home/jenkins/agent')], namespace: 'jenkins') 
{
 node(POD_LABEL) {
 stage('Get a Maven project') 
 {
   container('jnlp') 
  {
    stage('Shell Execution') 
    {
      sh '''
      echo "Hello! I am executing shell"
      '''
    }
  }
  }
}
}
```

