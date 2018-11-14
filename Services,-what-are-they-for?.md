# Exposing Pods to the world

A **service** is a logical bridge between **pods** and other **services** or **end-users**

## LoadBalancer

In a real world Scenario, you need to be able to access the app from outside the cluster. 

On GCP or AWS you can easily add an **external LoadBalancer** 

The Load Balancer will route the traffic to the correct pod in Kubernetes.

## This is a sample Service yaml file

```
apiVersion: v1
kind: Service
metadata:
  name: go-kube-service
spec:
  ports:
  - protocol: TCP
    port: 80
    targetPort: 3000
  selector:
    app: go-kube
  type: LoadBalancer
```

* Similar to defining a pod, we are declaring that this is a definition for a `kind: Service`

* Setting a name for the Service is also similar to how to set a name for a Pod

* Under `spec` instead of defining `containers`, here we are defining:
  * which `ports` to expose
  
  * which pods to target by specifying the label under `selector`. If you can recall, we added a label to our pod called `app: go-kube`.

  * what type of service, here we are indicating `LoadBalancer`