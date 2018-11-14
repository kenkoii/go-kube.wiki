# Kubernetes Building Blocks

## Pod
```                     
                        10.0.10.1          10.0.10.2     
                    +---------------+   +---------------+
                    |               |   |               |
                    | +----+ +----+ |   |    +----+     |
                    | |    | |    | |   |    |    |     |
                    | | DC | | DC | |   |    | DC |     |
                    | +----+ +----+ |   |    +----+     |
                    | image0 image1 |   |    image2     |
                    |               |   |               |
                    +---------------+   +---------------+
                           POD1               POD2              
```
A **Pod** is a Kubernetes abstraction that represents a group of **one or more application containers** (such as Docker or rkt), and some shared resources for those containers. Those resources include:
* Shared storage, as Volumes

* Networking, as a unique cluster IP address

* Information about how to run each container, such as the container image version or specific ports to use


## Nodes
```
        +----------------------------------------------------------------------+
        | NODE          +-----------+       +------------+     +-------------+ |
        |               |  KUBELET  |       | KUBE-PROXY |     |  IP TABLES  | |
        |               +-----------+       +------------+     +-------------+ |
        |  +----------------------------------------------------------------+  |
        |  |     10.0.10.1          10.0.10.2                        DOCKER |  |
        |  | +---------------+   +---------------+                          |  |
        |  | |               |   |               |                          |  |
        |  | | +----+ +----+ |   |    +----+     |                          |  |
        |  | | |    | |    | |   |    |    |     |                          |  |
        |  | | | DC | | DC | |   |    | DC |     |                          |  |
        |  | | +----+ +----+ |   |    +----+     |                          |  |
        |  | | image0 image1 |   |    image2     |                          |  |
        |  | |               |   |               |                          |  |
        |  | +---------------+   +---------------+                          |  |
        |  |        POD1               POD2                                 |  |
        |  +----------------------------------------------------------------+  |
        +----------------------------------------------------------------------+
```

A Pod always runs on a **Node**. A Node is a worker machine in Kubernetes and may be either a virtual or a physical machine, depending on the cluster. Each Node is managed by the Master. A Node can have multiple pods, and the Kubernetes master automatically handles scheduling the pods across the Nodes in the cluster. The Master's automatic scheduling takes into account the available resources on each Node.

## Services
### Pods
* Are very dynamic, they come and go on the Kubernetes cluster
    * When using a Replication Controller, pods are terminated and created during scaling operations
    * When using Deployments, updating the image version, pods are terminated and new pods take the place of older pods

```
 +----------------------------------------------------------------------+       +---------------+       +----------+     
  NODE1          +-----------+       +------------+     +-------------+ |       |    SERVICE:   |       |          |     
 |               |  KUBELET  |       | KUBE-PROXY | +---|  IP TABLES  |---------| LOAD BALANCER |-------| INTERNET |     
 |               +-----------+       +------------+ |   +-------------+ |       |               |       |          |     
 |  +-----------------------------------------------|-----|----------+  |       +---------------+       +----------+     
 |  |     10.0.10.1          10.0.10.2              |     |   DOCKER |  |              |                                 
 |  | +---------------+   +---------------+         |     |          |  |              |                                 
 |  | |               |-----------------------------------+          |  |              |                                 
 |  | | +----+ +----+ |   |    +----+     |         |     |          |  |              |                                 
 |  | | |    | |    | |   |    |    |     |         |     |          |  |              |                                 
 |  | | | DC | | DC | |   |    | DC |     |---------------+          |  |              |                                 
 |  | | +----+ +----+ |   |    +----+     |         |                |  |              |                                 
 |  | | image0 image1 |   |    image2     |         |                |  |              |                                 
 |  | |               |   |               |         |                |  |              |                                 
 |  | +---------------+   +---------------+         |                |  |              |                                 
 |  |        POD1               POD2                |                |  |              |                                 
 |  +-----------------------------------------------|----------------+  |              |                                 
 +--------------------------------------------------|-------------------+              |                                 
                                                    |                                  |                                 
 +--------------------------------------------------|-------------------+              |                                 
  NODE2         +-----------+        +------------+ |   +-------------+ |              |                                 
 |              |  KUBELET  |        | KUBE-PROXY | +---|  IP TABLES  |----------------+                                 
 |              +-----------+        +------------+     +-------------+ |                                                
 |  +-----------------------------------------------------|----------+  |                                                
 |  |     10.0.10.3          10.0.10.4                    |    DOCKER|  |                                                
 |  | +---------------+   +---------------+               |          |  |                                                
 |  | |               |-----------------------------------+          |  |                                                
 |  | | +----+ +----+ |   |    +----+     |               |          |  |                                                
 |  | | |    | |    | |   |    |    |     |               |          |  |                                                
 |  | | | DC | | DC | |   |    | DC |     |---------------+          |  |                                                
 |  | | +----+ +----+ |   |    +----+     |                          |  |                                                
 |  | | image0 image1 |   |    image2     |                          |  |                                                
 |  | |               |   |               |                          |  |                                                
 |  | +---------------+   +---------------+                          |  |                                                
 |  |        POD3               POD4                                 |  |                                                
 |  +----------------------------------------------------------------+  |                                                
 +----------------------------------------------------------------------+                                                
```

* For this reason is why pods should never be accessed directly, but always through a service.

* A service is the logical bridge between the "mortal" pods and other services or end-users

* Creating a service will create an endpoint for your pod(s):
    * ClusterIP: a virtual IP address only reachable from within the cluster (this is the default)

    * NodePort: a port that is the same on each node that is also reachable externally

    * LoadBalancer: a LoadBalancer created by the cloud provider that will route external traffic to every node on the NodePort (ELB on AWS, Cloud Loadbalancer on GCP)