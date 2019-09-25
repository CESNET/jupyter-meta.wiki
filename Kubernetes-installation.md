Minicube installation for local single-node development
------------------------------------------------------
Manual for local development
```
https://ondrej-sika.cz/kubernetes/instalace/
```

**kubectl** (https://kubernetes.io/docs/tasks/tools/install-kubectl/)
```
curl -LO https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl && chmod +x ./kubectl && sudo mv ./kubectl /usr/local/bin/kubectl
```

**Minikube** (https://kubernetes.io/docs/tasks/tools/install-minikube/#install-minikube)

note: fixed `v0.30.0` to `latest`
```
curl -Lo minikube https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64 && chmod +x minikube && sudo cp minikube /usr/local/bin/ && rm minikube
```

bash completion...
```
source <(kubectl completion bash)
source <(minikube completion bash)
```

...or save to `.bashrc`
```
echo "source <(kubectl completion bash)" >> ~/.bashrc
echo "source <(minikube completion bash)" >> ~/.bashrc
```

**Helm** (https://github.com/helm/helm/blob/master/docs/install.md)
```
curl https://raw.githubusercontent.com/helm/helm/master/scripts/get | bash
```

bash completion
```
source <(helm completion bash)
```

Kubeadm installation for multi-node clusters and their setup
---------------------------------------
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

```kubeadm init --pod-network-cidr=192.168.0.0/16```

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

kubeadm join 192.168.15.80:6443 --token alpia1.8cjc1yfv5ezganq7 --discovery-token-ca-cert-hash sha256:3f2da2fa1967b8e974b9097fcdd15c66e0d136db5b1f08b3db7fe45c3e2b790b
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
https://github.com/kelseyhightower/intro-to-kubernetes-workshop/blob/master/labs/install-and-configure-kubelet.md