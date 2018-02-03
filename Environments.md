<table>
<tr>
  <td>Document status</td><td>DRAFT</td>
</tr>
<tr>
  <td>Document owner</td><td><a href="https://github.com/khdevnet">Anton Shcherbyna</a></td>
</tr>
<tr>
  <td>Designer</td><td><a href="https://github.com/khdevnet">Anton Shcherbyna</a></td>
</tr>
</table>

### Environment endpoints
 
* [Development](http://13.29.25.31:4200)
* [Production](http://13.29.25.31:4200)

### Development Cluster

![Warehouse Development Servers Vision](https://github.com/khdevnet/warehouse/blob/master/docs/MaintenanceSupport/DevelopmentEnvironment.png)

#### Master, Node1, Node2 Servers Specification
* Red Hat Enterprise Linux
* Opteron X3421 2.1 GHz
* 4GB DDR4
* 16GB Max Memory Capacity
* 500GB
* 1 built-in power supply Multi-output

#### NFS Server Specification
* Red Hat Enterprise Linux
* Opteron X3421 2.1 GHz
* 4GB DDR4
* 16GB Max Memory Capacity
* 1TB
* 1 built-in power supply Multi-output

### Production Cluster
![Warehouse Production Servers Vision](https://github.com/khdevnet/warehouse/blob/master/docs/MaintenanceSupport/ProductionEnvironment.png)

#### Master, Node1, Node2 Servers Specification
* Red Hat Enterprise Linux
* Opteron X3421 2.1 GHz
* 8GB DDR4
* 32GB Max Memory Capacity
* 1TB
* 1 built-in power supply Multi-output

#### NFS Server Specification
* Red Hat Enterprise Linux
* Opteron X3421 2.1 GHz
* 4GB DDR4
* 16GB Max Memory Capacity
* 1TB
* 1 built-in power supply Multi-output

### Setting Up Instructions
* [Setting up NFS](https://github.com/khdevnet/warehouse/wiki/Setting-up-NFS)
* [Setting up Kubeadmin](https://kubernetes.io/docs/setup/independent/install-kubeadm/)