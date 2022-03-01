
1) Create Disks/Volumes on the NFS Server Host:
https://devopscube.com/mount-extra-disks-on-google-cloud/

2) Configure NFS Server/Client(s):
https://www.digitalocean.com/community/tutorials/how-to-set-up-an-nfs-mount-on-ubuntu-20-04



Add a disk and attach it to the node which is to be used as NFS server (mastser) host:

```
####List block device on the master and identify the device name of the disk
###############################

lsblk

####Found the device name to be /dev/sdb
#####################

sudo mkfs.ext4 -m 0 -F -E lazy_itable_init=0,lazy_journal_init=0,discard /dev/sdb

```

* Configure NFS Server host:

Note:
The kubernetes Master has been chooen as the NFS server host.

```
sudo apt update
sudo apt install nfs-kernel-server
```

* Configure NFS client(s)

```
sudo apt update
sudo apt install nfs-common -y
```


* Create General Purpose Mount (on NFS Server host)

we’ll create a general-purpose NFS mount that uses default NFS behavior to make it difficult for a user with root privileges on the client machine to interact with the host using those client superuser privileges. You might use something like this to store files which were uploaded using a content management system or to create space for users to easily share project files.



The directory being created below will be owned by the host’s root user. NFS will translate any root operations on the client to the nobody:nogroup credentials as a security measure. Therefore, we need to change the directory ownership to match those credentials.

```
sudo mkdir /var/nfs/general -p
ls -la /var/nfs/general
sudo chown nobody:nogroup /var/nfs/general
```


*  
