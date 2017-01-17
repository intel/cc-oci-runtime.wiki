This page describes how to run Kubernetes on top of Clear Containers 2.1

## Kubernetes
[Kubernetes](https://kubernetes.io/docs/whatisk8s/) is a Google project and the dominant container orchestration engine.

Kubernetes clusters run [containers pods](https://kubernetes.io/docs/user-guide/pods/). Inside a pod, all containers share the pod resources (networking, storage, etc...) and all pods within a cluster have their own IP address.

By default Kubernetes runs the full Docker stack to start pods and containers within a pod. Rkt is an alternative container runtime for Kubernetes.

## Problem Statement
A Docker controlled Clear Container will start one VM per container. Providing the kubernetes pod semantics with one VM per container is very challenging, especially from a networking standpoint.
Instead Clear Containers should be able to start one VM per pod and launch containers within those VMs/Pods.

## Solution
With the recent addition of [the Container Runtime Interface (CRI)](http://blog.kubernetes.io/2016/12/container-runtime-interface-cri-in-kubernetes.html) to Kubernetes, Clear Containers can now be controlled by any OCI compatible CRI implementation and get passed container annotations to let it know when and how to run Pod VMs or container workload within those VMs.

[CRI-O](https://github.com/kubernetes-incubator/cri-o) is the main OCI compatible CRI implementation and now supports Clear Containers.

## Local Kubernetes and Clear Containers setup
Due to Clear Containers lacking support for host networking, we can only run Kubernetes locally for now. 

On a networking enabled Kubernetes cluster, [kube-proxy](https://kubernetes.io/docs/admin/kube-proxy/) is launched as a privileged container running on the host networking namespace on each kubernetes node. It will set some local iptables rules for example, and needs access to the host networking namespace. As of 2.1.0-rc.3, Clear Containers can thus not launch kube-proxy containers and we can only run a local setup.

### Requirements
* Tested on Fedora 25
* Clear Containers 2.1.0-rc.3 [installed](https://github.com/01org/cc-oci-runtime/wiki/Installation)

### Setup