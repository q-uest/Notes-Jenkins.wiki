*  Install Helm

```
   wget https://get.helm.sh/helm-v3.8.0-linux-amd64.tar.gz
   gunzip helm-v3.8.0-linux-amd64.tar.gz
   tar -xvf helm-v3.8.0-linux-amd64.tar
   sudo mv helm /usr/local/bin/helm
```

* Add Jenkins to Helm Charts Repo:

```
  helm repo add jenkinsci https://charts.jenkins.io
  helm repo list
  helm repo update
```
* Search Repo for Jenkins:

```
  helm search repo jenkinsci
```

* Create a persistent volume (PV) 


