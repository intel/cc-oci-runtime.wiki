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

This setup will launch kubernetes with the CRI-O socket as its main CRI endpoint.

### Requirements
* Tested on Fedora 25
* Clear Containers 2.1.0-rc.3 [installed](https://github.com/01org/cc-oci-runtime/wiki/Installation)

### Setup

* Fetch and start CRI-O:
```bash
# go get -d github.com/sameo/cri-o
# cd $GOPATH/src/github.com/sameo/cri-o
# git checkout --track origin/topic/k8s-demo
# make install.tools
# make
# ./ocid --runtime=`which cc-oci-runtime` --conmon $GOPATH/src/github.com/sameo/cri-o/conmon/conmon --debug &
```

* Install the CNI plugins
```bash
# go get -d github.com/containernetworking/cni
# cd $GOPATH/src/github.com/containernetworking/cni`
# ./build
# mkdir -p /opt/cni/bin
# cp bin/* /opt/cni/bin/
# mkdir -p /etc/cni/net.d
# sh -c 'cat >/etc/cni/net.d/10-mynet.conf <<-EOF
{
    "cniVersion": "0.2.0",
    "name": "mynet",
    "type": "bridge",
    "bridge": "cni0",
    "isGateway": true,
    "ipMasq": true,
    "ipam": {
        "type": "host-local",
        "subnet": "10.88.0.0/16",
        "routes": [
            { "dst": "0.0.0.0/0" }
        ]
    }
}
EOF'

# mkdir -p /etc/containers
# sh -c 'cat >/etc/containers/policy.json <<-EOF
{
    "default": [
        {
            "type": "insecureAcceptAnything"
        }
    ]
}
EOF'
```

* Install kubernetes and cfssl
```bash
# go get -d github.com/cloudflare/cfssl/cmd/...
# curl -L https://github.com/coreos/etcd/releases/download/v3.0.15/etcd-v3.0.15-linux-amd64.tar.gz -o /tmp/etcd-v3.0.15-linux-amd64.tar.gz
# mkdir -p /tmp/test-etcd && tar xzvf /tmp/etcd-v3.0.15-linux-amd64.tar.gz -C /tmp/test-etcd --strip-components=1
# cp /tmp/test-etcd/etcd /usr/bin/

# go get -d k8s.io/kubernetes
# cd $GOPATH/src/k8s.io/kubernetes
# git reset --hard dca0b2a73d6daf89924c1aa7469bd3ea63cf1f5f
# sh -c 'cat >timeout.patch <<-EOF
diff --git a/hack/local-up-cluster.sh b/hack/local-up-cluster.sh
index 30aa9f6..2a811b5 100755
--- a/hack/local-up-cluster.sh
+++ b/hack/local-up-cluster.sh
@@ -538,6 +538,7 @@ function start_kubelet {
         --experimental-cgroups-per-qos=${EXPERIMENTAL_CGROUPS_PER_QOS} \
         --cgroup-driver=${CGROUP_DRIVER} \
         --cgroup-root=${CGROUP_ROOT} \
+	--runtime-request-timeout=5m \
         ${auth_args} \
         ${dns_args} \
         ${net_plugin_dir_args} \
EOF'
# 
# EXPERIMENTAL_CRI=true CONTAINER_RUNTIME=remote CONTAINER_RUNTIME_ENDPOINT=/var/run/ocid.sock ./hack/local-up-cluster.sh
```

* Start a nginx pod
```bash
# cluster/kubectl.sh get nodes
# cluster/kubectl.sh run nginx --image=nginx -- nginx '-g' 'daemon off;'
# cluster/kubectl.sh get pods
# curl $(cluster/kubectl.sh get -o json pods $POD_NAME | jq -r '.status.podIP')
```