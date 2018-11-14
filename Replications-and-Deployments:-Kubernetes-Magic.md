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

