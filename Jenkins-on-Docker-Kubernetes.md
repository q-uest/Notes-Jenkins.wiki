# Create Dockerfile

```
FROM jenkins/jenkins:lts-slim 

# Pipelines with Blue Ocean UI and Kubernetes
RUN jenkins-plugin-cli --plugins blueocean kubernetes 

```

# Tag it and push it to DockerHub

```
docker tag jenkins:1.0 oshokumar/jenkins:1.0
docker push oshokumar/jenkins:1.0

```


# Create pods

```
apiVersion: v1
kind: Pod
metadata:
  name: jenmas
  labels:
    type: jencontroller
spec:
  containers:
  - name: jenmaster         
    image: oshokumar/jenkins:1.0
```

# Create NodePort Service for Jenkins pod

```
apiVersion: v1
kind: Service
metadata:
  name: jenkisvc
  labels:
    type: nportsvc
spec:
  type: NodePort
  ports: 
  - targetPort: 8080
    port: 8080
    nodePort: 31111
  selector:
    type: jencontroller
```