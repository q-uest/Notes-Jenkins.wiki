Ref: https://www.jenkins.io/doc/book/installing/kubernetes/#:~:text=A%20Kubernetes%20cluster%20adds%20a,right%20amount%20of%20resources%20available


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

* Pull/Download the Chart from Repo:

helm pull <repo_name>/chart_name

GET THE CHART NAME FROM THE O/P OF <helm serach repo> 

```
helm pull jenkinsci/jenkins
```


* Create a persistent volume (PV) 

    * Create NFS mount:
      https://github.com/q-uest/Notes-Jenkins/wiki/Create-NFS-mount-in-Cloud

    * Create Persistent Volume on the mounted volume:
      ```
apiVersion: v1
kind: PersistentVolume
metadata:
  name: jenkins-pv
  namespace: jenkins
spec:
  storageClassName: jenkins-pv
  accessModes:
  - ReadWriteOnce
  capacity:
    storage: 10Gi
  persistentVolumeReclaimPolicy: Retain
  hostPath:
    path: /jenkins-data/

      ```
