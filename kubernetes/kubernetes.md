# Kubernetes (K8S)

## Kubernetes Cluster

Cluster of machines, (e.g. VMs), normally at least three, in which there is one master and the rest are nodes.

Containerised applications are deployed to the cluster.

`kubectl` is used to interact with the cluster on the command-line...

```bash
$ kubectl version
$ kubectl cluster-info
$ kubectl get nodes
$ kubectl version
$ kubectl version
$ kubectl version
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
* ExternalName - Exposes the Service using an arbitrary name (specified by externalName in the spec) by returning a CNAME record with the name. No proxy is used. This type requires v1.7 or higher of kube-dns.

## Namespace

If we have numerous users whom we would like to organize into teams/projects, we can partition the Kubernetes cluster into sub-clusters using Namespaces.

```bash
kubectl get namespaces
```

Generally, Kubernetes creates two default Namespaces: kube-system and default. The kube-system Namespace contains the objects created by the Kubernetes system. The default Namespace contains the objects which belong to any other Namespace. By default, we connect to the default Namespace. kube-public is a special Namespace, which is readable by all users and used for special purposes, like bootstrapping a cluster.
