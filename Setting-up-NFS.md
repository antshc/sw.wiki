### Setting up NFS Server

Steps in this section should be performed on storage server.

1. Install NFS utilities and create a shared path:

```javascript
$ yum install nfs-utils
$ mkdir -p /shared/kubernetes/web
$ mkdir -p /shared/kubernetes/db
```
2. Add following line into /etc/exports:

```javascript
/shared 192.168.50.0/24(rw,sync,no_root_squash,no_all_squash)
```

3. Restart NFS related services:
```javascript
$ systemctl enable rpcbind
$ systemctl enable nfs-server
$ systemctl restart rpcbind
$ systemctl restart nfs-server
````

### Setting up NFS Client

Steps in this section should be performed on all Kubernetes nodes (master and minions).

1. install NFS client so Kubernetes can mount it for persistent disk:

```javascript
$ yum install nfs-utils
```

2. Ensure you can see the NFS share on the storage server:
```javascript
$ showmount -e 192.168.50.135
```