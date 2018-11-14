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

## Running the Service

### Creating the Service(via YML config)

Once again, similar to creating pods, we just run this command to create a resource based on our yaml config.

![image](https://user-images.githubusercontent.com/11359825/48472523-7a6ff800-e831-11e8-8124-10106460f68b.png)

`kubectl create -f <path of the service yaml>`

![image](https://user-images.githubusercontent.com/11359825/48472626-a4c1b580-e831-11e8-8c23-d441af405c4d.png)

`kubectl get services` lists all services, we should be able to see our loadbalancer on the list.

### Creating the Service(via YML config)

We can achieve the same result by using the `kubectl expose` command.

![image](https://user-images.githubusercontent.com/11359825/48474004-99bc5480-e834-11e8-9a0d-53c065c67fa9.png)

`kubectl expose pod go-kube-pod --port=80 --target-port=3000 --selector=app=go-kube --name=go-kube-service --type=LoadBalancer`

![image](https://user-images.githubusercontent.com/11359825/48475091-fe78ae80-e836-11e8-84d7-885ce254d82c.png)

With this we should still arrive with the same result.

### Accessing the Service

Now that we have our LoadBalancer running, we should now be able to access it.

First we should check the IP to access it. We can run `kubectl describe service <service-name>` to view the details of the service.

![image](https://user-images.githubusercontent.com/11359825/48472935-4943f780-e832-11e8-9b0e-117c382cc29a.png)

There are a lot of information that is displayed but for accessing, we only need the `LoadBalancer Ingress` value and the `Port` value. Go ahead and access it in your browser or using curl.

![image](https://user-images.githubusercontent.com/11359825/48473146-d5561f00-e832-11e8-9ed5-53286a6c68b5.png)

We now have an internet facing **LoadBalancer** that routes requests to the pod that we created.

