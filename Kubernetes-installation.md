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

