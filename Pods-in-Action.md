# Setup

## This is a sample pod definition yaml

```
apiVersion: v1
kind: Pod
metadata:
  name: go-kube-pod
  labels:
    app: go-kube
spec:
  containers:
  - name: k8s-demo
    image: kenkoii/go-kube
    ports:
    - containerPort: 3000
```

* `kind: Pod` will indicate that this definition file will create a **Pod**

* The metadata section gives this definition a name `go-kube-pod` and adds an arbitrary key-value label, in our case it's `app: go-kube`. Labels can be used for easy filtering which will be covered later on.

* Under `spec` is where you define your containers, in this example we only have 1 container named `k8s-demo` and is using the image `kenkoii/go-kube`. Kubernetes will fetch this from a docker registry where kubernetes is connected. In this case I'm using dockerhub. In a real life case, this may be Container Registry for GCP or something equivalent for AWS.

* Under `ports`, there is one entry called `containerPort` with value `3000`. This means we are exposing port 3000 of the container. This value should be equivalent to what you exposed in your dockerfile.
 
# kubectl tooling

## Create the Pod

![image](https://user-images.githubusercontent.com/11359825/48465940-5acfd400-e81f-11e8-9a2b-2c049cfedd2c.png)

`kubectl create -f <path to yml file>`

This command creates a resource based of the config/yaml file. In this case, it creates a **Pod**.

## Viewing Pods

We can now then view this pod with the command `kubectl get pods`

![image](https://user-images.githubusercontent.com/11359825/48466322-7b4c5e00-e820-11e8-8326-b06241840a53.png)

It should now say it is running, if it encounters an error the status should show something else.

## Connecting to a Pod

`kubectl exec <pod name> -it -- <command>` runs a command on the container in the pod.

If the pod definition contains multiple containers, you need to add a `-c <container name>` flag to indicate which container to access.

![image](https://user-images.githubusercontent.com/11359825/48466840-f19d9000-e821-11e8-978e-5bcd56341273.png)

The command is very similar to the `docker exec` command. In this example I am running a shell on the container inside the pod.

Another way of accessing a container is using the attach command. 

![image](https://user-images.githubusercontent.com/11359825/48467001-8b653d00-e822-11e8-8777-36f5ca85042a.png)

`kubectl attach <pod name> -i` attaches the pod to our running proccess.

## Accessing the pod

### Port Forwarding

The easiest way to access a pod is by `Port Forwarding`. This can be done using the `kubectl port-forward <pod name> <local port>:<container port>` command.

![image](https://user-images.githubusercontent.com/11359825/48467276-645b3b00-e823-11e8-9ff8-2e680f69be2f.png)

The container should be now accessible at `localhost:<local port indicated>`.

![image](https://user-images.githubusercontent.com/11359825/48467332-89e84480-e823-11e8-8522-bd6b1c0f4400.png)

However, this method is not a realistic way to handle traffic since You cannot access the pod from outside the cluster.

Take a look at services and how to expose your app to the internet here.