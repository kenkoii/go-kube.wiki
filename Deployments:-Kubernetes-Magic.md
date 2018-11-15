# Introduction to Deployments

A **Deployment** declaration in Kubernetes allows you to app deployments and updates. When using the deployment object, you define the state of your application, Kubernetes will then make sure the clusters matches your **desired** state. Just using replication controller or replication set might be cumbersome to deploy apps, it would just be too much manual work to do updates or rollbacks and so on. The deployment is much easier and gives you more possibilities to work with.

## A Deployment definition

```
apiVersion: extensions/v1beta1
kind: Deployment
metadata:
  labels:
    app: go-kube-deployment
  name: go-kube-deployment
spec:
  replicas: 4
  template:
    metadata:
      labels:
        app: go-kube
    spec:
      containers:
      - name: main
        image: kenkoii/go-kube
        ports:
        - containerPort: 3000
```

* First you'll notice that the `apiVersion` is set to `extensions/v1beta1`, this is because `deployments` was just recently introduced.

* Again, the definition file is very similar to the definition files we had previously. It has a `kind` of `Deployment` and `metadata` with an arbitrary `name` value of `go-kube-deployment`.

* Under `spec` we define our `template` and number of `replicas` much like what we did with Replication Controllers

## Creating a deployment

We can use the `kubectl create -f <path to definition file>` command again for creating from a definition file.

![image](https://user-images.githubusercontent.com/11359825/48528094-72af6280-e8c8-11e8-92cf-bf0f607a3064.png)

And as expected, running `kubectl get deployments` should list our newly created deployment.

![image](https://user-images.githubusercontent.com/11359825/48528106-7c38ca80-e8c8-11e8-934e-d4479afca894.png)

And if we list all pods using `kubectl get pods`, we should see 4 pods called `go-kube-deployment` with a random hash running.

![image](https://user-images.githubusercontent.com/11359825/48528114-83f86f00-e8c8-11e8-84b1-5d0e62b386fb.png)

If we delete one pod, it will automatically spawn another pod because it makes sure whatever we defined in our config file is true at all times.

![image](https://user-images.githubusercontent.com/11359825/48528288-329caf80-e8c9-11e8-818b-ffbb50540f1c.png)

## Scaling

Since under a deployment is just a replica set, we should also be able to scale our deployments.

The command would be `kubectl scale --replicas=<number> deployment/<deployment name>`.

![image](https://user-images.githubusercontent.com/11359825/48528697-1994fe00-e8cb-11e8-82f6-66bf10e0c43e.png)

## Rollouts

We can update our app in a **rollout** way, what this means is that it will update all pods in the deployment one by one so that we won't have a downtime.

![image](https://user-images.githubusercontent.com/11359825/48529700-41866080-e8cf-11e8-8128-01e0d307ce3f.png)

To update the image of the deployment we run the command `kubectl set image deployment/<deployment name> <container name>=<image name:tag>`

![image](https://user-images.githubusercontent.com/11359825/48529712-5236d680-e8cf-11e8-8503-5545f9545bdd.png)

![image](https://user-images.githubusercontent.com/11359825/48529732-6aa6f100-e8cf-11e8-8825-1f2d66b05110.png)

This should update all our running pods. We can check our revisions using the `kubectl rollout history deployment/<deployment name>`

![image](https://user-images.githubusercontent.com/11359825/48529748-801c1b00-e8cf-11e8-90c9-55a876bbfb31.png)

If do a curl request, we should see that our app should show the new update:

![image](https://user-images.githubusercontent.com/11359825/48529810-ca050100-e8cf-11e8-82b4-cff4bfd845c5.png)

If we are not happy with our update, we can choose to `undo` or `rollback` our update using the `kubectl undo deployment/<deployment name>` or rollback to a specific revision, we can do `kubectl undo deployment/<deployment name> --to-revision=<revision number>`

![image](https://user-images.githubusercontent.com/11359825/48529902-4566b280-e8d0-11e8-886b-0845e2bc37e6.png)

Now if we try to access it during a rollout, we should still be able to access it.

![image](https://user-images.githubusercontent.com/11359825/48529943-7515ba80-e8d0-11e8-8b58-28b56e3ba912.png)

This is a called a **rolling update**, it slowly takes down pods and creates new ones until all pods are updated.