# Managing Kubernetes Pods

In a real world scenario we need our app to keep on running, and we need to be able to scale our app horizontally as well. With just Pods and Services, we were able to deploy and expose an app over the internet but it is no different to creating an EC2 or GCE instance, running our docker image and putting a load balancer in front of it. It is very tedious to manage and scale. This is where Kubernetes comes in.

## ReplicationController

A **replication controller** helps in scaling our app. It can manage how many replicas of our app should be running and in which node they should be running. It will ensure a specified number of pod replicas will run at all times. It will also automatically replace pods that fail, get deleted or are terminated.

This is why using the **replication controller** is also **recommended** if you just want to make sure 1 pod is always running, even after reboots or crashes.

### Sample ReplicationController yaml

```
apiVersion: v1
kind: ReplicationController
metadata:
  name: go-kube-rc
spec:
  replicas: 2
  selector:
    app: go-kube
  template:
    metadata:
      labels:
        app: go-kube
    spec:
      containers:
      - name: k8s-demo
        image: kenkoii/go-kube
        ports:
        - containerPort: 3000
```

* Again, we specify the `Kind` as a `ReplicationController`

* `metadata` again contains the `name` we assign it

* It also has a `spec`, which specifies that we want `2` replicas and this is for the `app: go-kube` which specifies we want this to be for pods with the same label.

* `template` is where our pod definition goes, it similar to how we defined our Pod yml file.

### Creating the ReplicationController

Again we use the `kubectl create -f <path to yaml>` command to create our replication controller.

![image](https://user-images.githubusercontent.com/11359825/48478123-5666e380-e83e-11e8-8f22-88152a0da4ca.png)

And checking the pods, should give us:

![image](https://user-images.githubusercontent.com/11359825/48478137-5d8df180-e83e-11e8-800b-074a0182c041.png)
 
If we try to delete one of the pods using the command `kubectl delete pod <pod name>`

![image](https://user-images.githubusercontent.com/11359825/48478282-ca08f080-e83e-11e8-825f-b588f2377ed6.png)

The replication controller will immediately spawn another replica because it ensures that there are always `2` replicas that should be running as specified in our yaml file earlier.

## Scaling

There are 2 ways of scaling our replicas. First way is by specifying path of yaml file, and the second way is to specify the replication controller name.

If you forget the name of the replication controller you can either check your yaml file or just type `kubectl get rc`. Your replication controller should be listed there.

### Scaling by Name

`kubectl scale --replicas=4 rc/<rc-name>`

![image](https://user-images.githubusercontent.com/11359825/48478941-b78fb680-e840-11e8-8ca6-c9256cf9cced.png)

### Scaling by Yaml path

`kubectl scale --replicas=2 -f <path of yaml>`

Which should still give you the same result:

![image](https://user-images.githubusercontent.com/11359825/48478926-ad6db800-e840-11e8-853a-f4d696de173b.png)

## Replica Set

**Replica Set** is the next-generation Replication Controller. It supports a new selector that can do selection based on filtering according to a set of values.
* e.g. `environment` either `dev` or `qa`

* not only based on equality like the Replication Controller

This **Replica Set**, rather than the Replication Controller, is used by the Deployment object. I won't be discussing this since it is very similar to what the Replication Controller does.