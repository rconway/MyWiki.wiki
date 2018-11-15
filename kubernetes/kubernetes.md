# Kubernetes (K8S)

Quick setup: [Your instant Kubernetes cluster](https://blog.alexellis.io/your-instant-kubernetes-cluster/)

## Kubernetes Cluster

Cluster of machines, (e.g. VMs), normally at least three, in which there is one master and the rest are nodes.

Containerised applications are deployed to the cluster.

`kubectl` is used to interact with the cluster on the command-line...

```bash
$ kubectl version
$ kubectl cluster-info
$ kubectl get nodes
```

More generally useful commands...
```bash
$ kubectl get # list resources
$ kubectl describe # show detailed information about a resource
$ kubectl logs # print the logs from a container in a pod
$ kubectl exec # execute a command on a container in a pod
```

The master exposes an API that the nodes use to talk to it, plus it exposes a web UI for users.

## Node

A Node is a worker machine in Kubernetes and may be either a virtual or a physical machine.

Each Node is managed by the Master. A Node can have multiple pods, and the Kubernetes master automatically handles scheduling the pods across the Nodes in the cluster. The Master's automatic scheduling takes into account the available resources on each Node.

## Deployment

Applications are deployed to the cluster by creating a Deployment configuration.

```bash
$ kubectl run <name> <image-info etc.>
$ kubectl get deployments
```

## Proxy

Create a proxy that will forward communications into the cluster-wide private network.

```bash
$ kubectl proxy
```

## Pods

Pods are the atomic unit on the Kubernetes platform.

A Pod is a Kubernetes abstraction that represents a group of one or more application containers. A Pod always runs on a Node.

The containers in a Pod share an IP Address and port space, are always co-located and co-scheduled, and run in a shared context on the same Node.

```bash
$ kubectl get pods
```

## Services

A Service in Kubernetes is an abstraction which defines a logical set of Pods and a policy by which to access them. Services enable a loose coupling between dependent Pods.

Although each Pod has a unique IP address, those IPs are not exposed outside the cluster without a Service. Services allow your applications to receive traffic.

You can create a Service at the same time you create a Deployment by using `--expose` in `kubectl`.

Or, after the event with `kubectl expose <deployment> <options>` command.

Services can be exposed in different ways by specifying a type in the ServiceSpec:
* ClusterIP (default) - Exposes the Service on an internal IP in the cluster. This type makes the Service only reachable from within the cluster.
* NodePort - Exposes the Service on the same port of each selected Node in the cluster using NAT. Makes a Service accessible from outside the cluster using <NodeIP>:<NodePort>. Superset of ClusterIP.
* LoadBalancer - Creates an external load balancer in the current cloud (if supported) and assigns a fixed, external IP to the Service. Superset of NodePort.
* ExternalIP - A Service can be mapped to an ExternalIP address if it can route to one or more of the worker nodes. Traffic that is ingressed into the cluster with the ExternalIP (as destination IP) on the Service port, gets routed to one of the the Service endpoints. Note that ExternalIPs are not managed by Kubernetes. The cluster administrators has configured the routing to map the ExternalIP address to one of the nodes.
* ExternalName - Exposes the Service using an arbitrary name (specified by externalName in the spec) by returning a CNAME record with the name. No proxy is used. This type requires v1.7 or higher of kube-dns.

### ClusterIP

**ClusterIP** is the default _ServiceType_. A Service gets its Virtual IP address using the ClusterIP. That IP address is used for communicating with the Service and is accessible only within the cluster.

### NodePort

With the **NodePort** _ServiceType_, in addition to creating a ClusterIP, a port from the range 30000-32767 is mapped to the respective Service, from all the worker nodes. For example, if the mapped NodePort is 32233 for the service frontend-svc, then, if we connect to any worker node on port 32233, the node would redirect all the traffic to the assigned ClusterIP - 172.17.0.4.

By default, while exposing a NodePort, a random port is automatically selected by the Kubernetes Master from the port range 30000-32767. If we don't want to assign a dynamic port value for NodePort, then, while creating the service, we can also give a port number from the earlier specific range.

The NodePort ServiceType is useful when we want to make our Services accessible from the external world. The end-user connects to the worker nodes on the specified port, which forwards the traffic to the applications running inside the cluster. To access the application from the external world, administrators can configure a reverse proxy outside the Kubernetes cluster and map the specific endpoint to the respective port on the worker nodes.

### LoadBalancer

With the **LoadBalancer** _ServiceType_:

* NodePort and ClusterIP Services are automatically created, and the external load balancer will route to them
* The Services are exposed at a static port on each worker node
* The Service is exposed externally using the underlying cloud provider's load balancer feature.

The LoadBalancer ServiceType will only work if the underlying infrastructure supports the automatic creation of Load Balancers and have the respective support in Kubernetes, as is the case with the Google Cloud Platform and AWS.

### ExternalName

**ExternalName** is a special _ServiceType_, that has no Selectors and does not define any endpoints. When accessed within the cluster, it returns a CNAME record of an externally configured Service.

The primary use case of this ServiceType is to make externally configured Services like my-database.example.com available inside the cluster, using just the name, like my-database, to other Services inside the same Namespace.

## Namespace

If we have numerous users whom we would like to organize into teams/projects, we can partition the Kubernetes cluster into sub-clusters using Namespaces.

```bash
$ kubectl get namespaces
```

Generally, Kubernetes creates two default Namespaces: kube-system and default. The kube-system Namespace contains the objects created by the Kubernetes system. The default Namespace contains the objects which belong to any other Namespace. By default, we connect to the default Namespace. kube-public is a special Namespace, which is readable by all users and used for special purposes, like bootstrapping a cluster.

## Ingress

An Ingress is a collection of rules that allow inbound connections to reach the cluster Services.

With Services, routing rules are attached to a given Service. They exist for as long as the Service exists. If we can somehow decouple the routing rules from the application, we can then update our application without worrying about its external access. This can be done using the Ingress resource.

To allow the inbound connection to reach the cluster Services, Ingress configures a Layer 7 HTTP load balancer for Services. Users don't connect directly to a Service. Users reach the Ingress endpoint, and, from there, the request is forwarded to the respective Service.

### Ingress Controller

An Ingress Controller is an application which watches the Master Node's API server for changes in the Ingress resources and updates the Layer 7 Load Balancer accordingly. Kubernetes has different Ingress Controllers, and, if needed, we can also build our own. GCE L7 Load Balancer and Nginx Ingress Controller are examples of Ingress Controllers.

## Jobs

A Job creates one or more Pods to perform a given task. The Job object takes the responsibility of Pod failures. It makes sure that the given task is completed successfully. Once the task is over, all the Pods are terminated automatically.

Starting with the Kubernetes 1.4 release, we can also perform Jobs at specified times/dates, such as cron jobs.
