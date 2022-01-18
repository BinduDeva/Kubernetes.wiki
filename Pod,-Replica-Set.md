Replica Set:
* A replica set's purpose is to maintain a stable set of replica pods at any given time.

_**?? If a Pod is having a label called 'xy' and if a replica set is created with the same label and vice versa, what happens?**_

**1. when a pod is created first with a label xy and then you try to create a replica set with the label 'xy' and replicas set to '3'. Since already there is a pod with the same label, the replica set will create 2 new pods instead of 3.**

**ReplicaSet will acquire the Pods and will only create new ones according to its spec until the number of its new Pods and the original matches its desired count. A replicaSet can own a non-homogenous set of Pods**

**2. Suppose you create the Pods after the frontend ReplicaSet has been deployed and has set up its initial Pod replicas to fulfill its replica count requirement.**
**The new Pods will be acquired by the ReplicaSet, and then immediately terminated as the ReplicaSet would be over its desired count. When you try to getch the pods, the output shows that the new Pods are either already terminated, or in the process of being terminated.**
![](https://github.com/BinduDeva/Kubernetes/blob/cfa30a98f073903215234acbe133a6f1ccce246a/pods_1.png)

**Control Loop:** - Observe-> Check DIfferences->Take Action
Replica Set always Observes and checks if there is any difference in the number of replicas. If yes, it will take action to generate the replicas till it reaches the desired count. If not, it will continue observing.


