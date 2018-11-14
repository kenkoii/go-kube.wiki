# Creating a Pod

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
 