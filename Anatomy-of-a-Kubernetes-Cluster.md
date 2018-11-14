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
A Pod is a Kubernetes abstraction that represents a group of one or more application containers (such as Docker or rkt), and some shared resources for those containers. Those resources include:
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

A Pod always runs on a *Node*. A Node is a worker machine in Kubernetes and may be either a virtual or a physical machine, depending on the cluster. Each Node is managed by the Master. A Node can have multiple pods, and the Kubernetes master automatically handles scheduling the pods across the Nodes in the cluster. The Master's automatic scheduling takes into account the available resources on each Node.
                                     