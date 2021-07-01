Kubeadm installation for multi-node clusters and their setup
---------------------------------------
note: to prevent any network communication errors, turn off ubuntu's firewall `sudo ufw disable` and for any network communication open the proper ports in OpenStack's network interface - within Security group for between-nodes communication (port 6443) and CIDR for outside internet world communication (ports 22,80)

**Prepare necessary tools** (run on all nodes/instances)

Change to root 

```sudo su```

Turn off swap

```swapoff -a```

Configure iptable:

```vi /etc/ufw/sysctl.conf```

Add following lines to the end:

```
net/bridge/bridge-nf-call-ip6tables = 1
net/bridge/bridge-nf-call-iptables = 1
net/bridge/bridge-nf-call-arptables = 1
```

Reboot for changes

```reboot now```
```sudo su```

**Install kubeadm** (run on all nodes/instances)

Install https support

```apt-get update && apt-get install -y apt-transport-https```

Get kubernetes repo key

```curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | apt-key add -```

Add kubernetes repo to manifest

```
cat <<EOF >/etc/apt/sources.list.d/kubernetes.list
deb http://apt.kubernetes.io/ kubernetes-xenial main
EOF
```

Install kubeadm and docker

```
apt-get update && apt-get install -y kubelet kubeadm kubectl docker.io
```

**Create the cluster** 

run on master node

```kubeadm init --pod-network-cidr=10.244.0.0/16```

After a while, you will get following output

```
Your Kubernetes master has initialized successfully!To start using your cluster, you need to run the following as a regular user:


  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config

You should now deploy a pod network to the cluster.
Run "kubectl apply -f [podnetwork].yaml" with one of the options listed at:
  https://kubernetes.io/docs/concepts/cluster-administration/addons/You can now join any number of machines by running the following on each node
as root:

kubeadm join 10.244.15.80:6443 --token alpia1.8cjc1yfv5ezganq7 --discovery-token-ca-cert-hash sha256:3f2da2fa1967b8e974b9097fcdd15c66e0d136db5b1f08b3db7fe45c3e2b790b
```

Change to regular user
(careful about sudo/regular user or an error **Unable to connect to the server: x509: certificate signed by unknown authority (possibly because of "crypto/rsa: verification error" while trying to verify candidate authority certificate "kubernetes")** occures)
```
exit
```

Copy kubectl config

```
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

Install network plugin (Calico) - **These now seem to leave the nodes in a "notReady" state, below is a fix**

```
kubectl apply -f https://docs.projectcalico.org/v3.3/getting-started/kubernetes/installation/hosted/rbac-kdd.yaml
kubectl apply -f https://docs.projectcalico.org/v3.3/getting-started/kubernetes/installation/hosted/kubernetes-datastore/calico-networking/1.7/calico.yaml
```
**Fix:** (this ```kube-flannel.yml``` is critical for the DNS to work properly in the pod, sometimes after running ```kubectl get pods --all-namespaces``` you have to wait a minute for coredns pods to be created or return from a pending state)
```
kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml

Output:
podsecuritypolicy.policy/psp.flannel.unprivileged created
clusterrole.rbac.authorization.k8s.io/flannel created
clusterrolebinding.rbac.authorization.k8s.io/flannel created
serviceaccount/flannel created
configmap/kube-flannel-cfg created
daemonset.apps/kube-flannel-ds-amd64 created
daemonset.apps/kube-flannel-ds-arm64 created
daemonset.apps/kube-flannel-ds-arm created
daemonset.apps/kube-flannel-ds-ppc64le created
daemonset.apps/kube-flannel-ds-s390x created

```
or choose more appropriate at
```
https://kubernetes.io/docs/concepts/cluster-administration/addons/
```

Taint the master node for allowing deployment

```
kubectl taint nodes --all node-role.kubernetes.io/master-
```

Now let’s try with kubectl

```
kubectl get nodes
NAME        STATUS   ROLES    AGE   VERSION
master      Ready    master   15s   v1.15.3
```

```
kubectl get pods --all-namespaces
NAMESPACE     NAME                                      READY   STATUS    RESTARTS   AGE
default       jupyterhubdockercppkrb-69d59cdf5b-9tp27   1/1     Running   0          9m57s
kube-system   coredns-6955765f44-fzhpk                  1/1     Running   0          20m
kube-system   coredns-6955765f44-wsjh7                  1/1     Running   0          20m
kube-system   etcd-jupyter-master                       1/1     Running   0          21m
kube-system   kube-apiserver-jupyter-master             1/1     Running   0          21m
kube-system   kube-controller-manager-jupyter-master    1/1     Running   0          21m
kube-system   kube-flannel-ds-amd64-8gt29               1/1     Running   0          17m
kube-system   kube-proxy-fwlxq                          1/1     Running   0          20m
kube-system   kube-scheduler-jupyter-master             1/1     Running   0          21m


```
If the coredns-... nodes and other nodes you try to create end up in a `Container creating` state, and their kubectl description output is similar to `...failed to set up sandbox container...networkPlugin cni failed to set up pod...open /run/flannel/subnet.env: no such file or directory`, the fix was to create the `/run/flannel/subnet.env` file on the host with following content:

```
FLANNEL_NETWORK=10.244.0.0/16
FLANNEL_SUBNET=10.244.0.1/24
FLANNEL_MTU=1422
FLANNEL_IPMASQ=true
```


Run on worker nodes (copy the exact command from the previous `kubeadm init` output)
```
kubeadm join 192.168.15.80:6443 --token alpia1.8cjc1yfv5ezganq7 --discovery-token-ca-cert-hash sha256:3f2da2fa1967b8e974b9097fcdd15c66e0d136db5b1f08b3db7fe45c3e2b790b
```

Check on master node that the worker joined the cluster
```
kubectl get nodes
NAME        STATUS   ROLES    AGE   VERSION
master      Ready    master   47s   v1.15.3
worker1     Ready    master   11s   v1.15.3
```

And deploy a pod
```
kubectl run jupyterhub --image=jupyterhub/jupyterhub:latest --port=8000
kubectl get pods
NAME                          READY   STATUS    RESTARTS   AGE
jupyterhub-5975cd9c9d-5pvsn   1/1     Running   0          5m
```

Test the web service...
```
curl localhost:8000
```

...which results in error, because we have not the pod and the host machine
```
curl: (7) Failed to connect to localhost port 8000: Connection refused
```

So lets fix it, first expose the pod (Expose an application outside a Kubernetes cluster using a Service)
```
kubectl expose pod jupyterhub-5975cd9c9d-5pvsn --type=NodePort
```

Forward ports between the pod and the host machine (host_port:pod_port)
```
kubectl port-forward --address 0.0.0.0 jupyterhub-6557887db4-ndkxw 80:8000
```

Now the service is accessible
```
curl localhost:80
curl 147.251.124.148:80
```
To delete the pod, run
```
kubectl get deployments --all-namespaces
```
and delete it by
```
kubectl delete -n NAMESPACE deployment DEPLOYMENT
```
To delete a certain Jupyter notebook kernel, run
```
jupyter kernelspec list
```
and
```
jupyter kernelspec uninstall unwanted-kernel
```

If you want to run a pod from your own docker file, first you need to build the image with docker (the docker file is in the `.` folder) using the host network (IMPORTANT in the OpenStack environment)
```
docker image build --network host -t jupyterhub_docker .
```
And to run build image on port 8000 (`--rm` cleans after exit, `-i -t` returns terminal inside the started container)
```
docker run --rm -it -p 8000:8000  jupyterhub_docker
```
Useful commands
```
netstat -lntp
kubectl delete --all all
telnet localhost 80
ps au
kubectl get svc
kubectl describe pods ${POD_NAME}

```


Kubelet installation
--------------------
This describes an alternative way to using pip/snap, which in some cases results in kubelet service problems during kubeadm cluster setup. Luckily this is not need at the moment.

Download Kubernetes release tar, change v1.15.3 for the newest. Note that `kubernetes/server/kubernetes-server-linux-amd64.tar.gz` is not present, it has to be downloaded by running `kubernetes/cluster/get-kube-binaries.sh`.

```
sudo mkdir -p /opt/bin # not needed, I chose to save the binary into /bin instead of /opt/bin, because it is in PATH and other variables
wget https://github.com/kubernetes/kubernetes/releases/download/v1.15.3/kubernetes.tar.gz
tar -xvf kubernetes.tar.gz
tar -xvf kubernetes/server/kubernetes-server-linux-amd64.tar.gz
sudo cp kubernetes/server/bin/kubelet /bin/
sudo chmod +x /bin/kubelet
```

Create the kubelet systemd unit file:

```
curl -O https://storage.googleapis.com/configs.kuar.io/kubelet.service
```

Edit the path to the kubelet. Change (note: also mkdir had wrong path /usr/bin, correct is /bin)

```
ExecStart=/usr/bin/kubelet \
```

to:

```
ExecStart=/bin/kubelet \
```

Configure the api-servers flag (does not work at all, but does not seem to matter)

```
PROJECT_ID=$(curl -H "Metadata-Flavor: Google" \
  http://metadata.google.internal/computeMetadata/v1/project/project-id)
```

```
sed -i -e "s/PROJECT_ID/${PROJECT_ID}/g;" kubelet.service
```

Review the kubelet unit file

```
cat kubelet.service
```

Start the kubelet service

```
sudo cp kubelet.service /etc/systemd/system/
rm kubelet.service
```

```
sudo systemctl daemon-reload
sudo systemctl enable kubelet
sudo systemctl start kubelet
```

Verify

```
sudo systemctl status kubelet
kubectl get nodes
```

Source pages
============
https://stackoverflow.com/questions/52609257/coredns-in-pending-state-in-kubernetes-cluster

https://medium.com/htc-research-engineering-blog/install-a-kubernetes-cluster-with-kubeadm-on-ubuntu-step-by-stepff-c118514bc5e0

https://github.com/kelseyhightower/intro-to-kubernetes-workshop/blob/master/labs/install-and-configure-kubelet.md