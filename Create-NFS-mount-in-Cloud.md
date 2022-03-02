**Reference:**

1) Create Disks (in GCP) & Attach it to the VM instance which acts like a NFS Server Host:
https://devopscube.com/mount-extra-disks-on-google-cloud/


2) Configure NFS Server/Client(s):
https://www.digitalocean.com/community/tutorials/how-to-set-up-an-nfs-mount-on-ubuntu-20-04


On NFS Master Host:

```
#.List block device on the master and identify the device name of the disk
 #############################

lsblk

#.Found the device name, in this case, it was - /dev/sdc
 #######################

sudo mkfs.ext4 -m 0 -F -E lazy_itable_init=0,lazy_journal_init=0,discard /dev/sdc

sudo mkdir -p /jenkins-data
mount -o discard,defaults /dev/sdc /jenkins-data

```

* Configure NFS Server host:

Note:
The kubernetes Master has been choosen as the NFS server host in this case.

```
sudo apt update
sudo apt install nfs-kernel-server
```
**@/etc/fstab:**

```
/dev/sdc /jenkins-data ext4 discard,defaults,noatime,nofail 0 2
```

* Check the auto mount done above works fine:

```
mount -a
```

* Get IP addresses of those NFS clients and configure /etc/exports as below:

**@/etc/exports:**

```
/jenkins-data 10.128.0.12(rw,sync,no_root_squash,no_subtree_check)
/jenkins-data 10.128.0.13(rw,sync,no_root_squash,no_subtree_check)
```

* Restart NFS Server to effect the changes done on the host:

```
sudo systemctl restart nfs-kernel-server
```

* Change the owner/group of files to be created in the volume

```
sudo chown ubuntu:ubuntu /jenkins-data
```

* Configure the below on ALL NFS clients:

```
sudo apt update
sudo apt install nfs-common -y
```


* Configure NFS clients:

Create Mount path:

```
 mkdir -p /jenkins-data
```

Add an entry like below @ /etc/fstab:

```
NFS-Server:Mount-Path      Client-mnt   mount-type  parameters 
10.128.0.11:/jenkins-data /jenkins-data nfs         auto,nofail,noatime,nolock,intr,tcp,actimeo=1800 0 0
```

* Check the configuration works fine:

```
mount -a;df -h
```
You should be able to see the NFS mount in the o/p.
