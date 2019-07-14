# Overview

To work with Kubernetes, you use Kubernetes API objects to describe your cluster’s desired state. You set your desired state by creating objects using the Kubernetes API, typically via the command-line interface, `kubectl`.

Once you’ve set your desired state, the Kubernetes Control Plane makes the cluster’s current state match the desired state via the **_Pod Lifecycle Event Generator (PLEG)_**. The Kubernetes Control Plane consists of a collection of processes running on your cluster:

* The Kubernetes Master is a collection of three processes that run on a single node in your cluster, which is designated as the master node. Those processes are: 

  * kube-apiserver: The Kubernetes API server validates and configures data for the API objects which include pods, services, replicationcontrollers, and others.

  * kube-controller-manager: In Kubernetes, a controller is a control loop that watches the shared state of the cluster through the apiserver and makes changes attempting to move the current state towards the desired state. Examples of controllers that ship with Kubernetes today are 
    * replication controller
    * endpoints controller
    * namespace controller
    * serviceaccounts controller.

  * kube-scheduler.

* Each individual non-master node in your cluster runs two processes:

  * kubelet, which communicates with the Kubernetes Master.

  * kube-proxy, a network proxy which reflects Kubernetes networking services on each node.

Other than from a PodSpec from the apiserver, there are three ways that a container manifest can be provided to the Kubelet.

* File: Path passed as a flag on the command line. Files under this path will be monitored periodically for updates. The monitoring period is 20s by default and is configurable via a flag.

* HTTP endpoint: HTTP endpoint passed as a parameter on the command line. This endpoint is checked every 20 seconds (also configurable with a flag).

* HTTP server: The kubelet can also listen for HTTP and respond to a simple API (underspec’d currently) to submit a new manifest