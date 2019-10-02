This page describes how to use Jupyterhub with Kubernetes.

**Minikube** is a simple way to try and learn kubernetes. The main handicap of minikube is that it does not support multi-node clusters, only single-node, so it is mainly used on a local personal computer or server, which runs your applications in containers and you can access them via an internet connection on proper ports, instead of burning your laptop trying to run them locally.
 
Minikube
--------
Install Virtualbox 
```
sudo apt install virtualbox-qt
```

Start basic minikube and do a basic check of the cluster
```
minikube start
kubectl cluster-info
kubectl get nodes
```

Start jupyterhub from the official docker hub repository (https://hub.docker.com/r/jupyterhub/jupyterhub/dockerfile) running on port 8000
```
kubectl run jupyterhub --image=jupyterhub/jupyterhub:latest --port=8000
```

Check if it started and runs properly
```
kubectl get deployments
```

To set up a communication into localhost and the Kubernetes container, start proxy in another terminal or in background
```
kubectl proxy &
```

Get the name of the jupyterhub pod...
```
kubectl get pods
```

...and check with curl if it runs properly (replace _jupyterhub-c87496f8d-cx5zc_ with the actual name of the pod)
```
curl http://localhost:8001/api/v1/namespaces/default/pods/jupyterhub-c87496f8d-cx5zc/proxy/
```

Add user to a pod for PAM authentication
----------------------------------------
Either add a line to a docker file...
```
RUN useradd -rm -d /home/testuser -s /bin/bash -g root -G sudo -u 1000 testuser -p "$(openssl passwd -1 testpassword)"
```

...or manually get bash terminal inside a running pod
```
kubectl exec -t -i jupyterhub-6557887db4-5mwvq bash
```
Now add user standardly
```
adduser testuser
echo "c.Authenticator.admin_users = {'ubuntu', 'root', 'testuser'}" >>  jupyterhub_config.py
```

note: Create `jupyterhub_config.py` if none exists by running
```
jupyterhub --generate-config -f /etc/jupyterhub/jupyterhub_config.py
```

Deployments using YAML files
------------------------------

Simple deyployment .yml of jupyter nootebook (the basic template)

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: jupyter-notebook
  labels:
    app: jupyter-notebook
spec:
  replicas: 1
  selector:
    matchLabels:
      app: jupyter-notebook
  template:
    metadata:
      labels:
        app: jupyter-notebook
    spec:
      containers:
      - name: minimal-notebook
        image: jupyter/minimal-notebook:latest
        ports:
        - containerPort: 80
```

Apply
```
kubectl apply -f jupyter.yaml --namespace jupyter
```

Logs with UI token (replace the _jupyter-notebook-57757bf84d-rwl7m_ with the actual name)
```
kubectl logs -n jupyter jupyter-notebook-57757bf84d-rwl7m
```

Test on localhost
```
kubectl port-forward jupyter-notebook-57757bf84d-rwl7m 80:80 -n jupyter
```

The same notebook running exposed locally on a high `nodeport`, so that port forwarding is not necessary
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: jupyter-notebook
  labels:
    app: jupyter-notebook
spec:
  replicas: 1
  selector:
    matchLabels:
      app: jupyter-notebook
  template:
    metadata:
      labels:
        app: jupyter-notebook
    spec:
      containers:
      - name: minimal-notebook
        image: jupyter/minimal-notebook:latest
        ports:
        - containerPort: 8888
        command: ["start-notebook.sh"]
        args: ["--NotebookApp.token=''"]
---
kind: Service
apiVersion: v1
metadata:
  name: jupyter-notebook
spec:
  type: NodePort
  selector:
    app: jupyter-notebook
  ports:
  - protocol: TCP
    nodePort: 30040
    port: 8888
    targetPort: 8888
```

Exposing cluster to public
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: jupyter-notebook
  labels:
    app: jupyter-notebook
spec:
  replicas: 1
  selector:
    matchLabels:
      app: jupyter-notebook
  template:
    metadata:
      labels:
        app: jupyter-notebook
    spec:
      containers:
      - name: minimal-notebook
        image: jupyter/minimal-notebook:latest
        ports:
        - containerPort: 8888
        command: ["start-notebook.sh"]
        args: ["--NotebookApp.token=''"]
---
kind: Service
apiVersion: v1
metadata:
  name: jupyter-notebook
spec:
  type: NodePort
  selector:
    app: jupyter-notebook
  ports:
  - protocol: TCP
    nodePort: 30040
    port: 8888
    targetPort: 8888
---
apiVersion: extensions/v1beta1
kind: Ingress
metadata:
  name: jupyter-notebook
  namespace:
  annotations:
    kubernetes.io/tls-acme: "true"
    kubernetes.io/ingress.class: "nginx"
spec:
  rules:
  - host: yourhost.yourdomain.com
    http:
      paths:
      - path: /
        backend:
          serviceName: jupyter-notebook
          servicePort: 8888
  tls:
  - secretName: jupyter-notebook-tls
    hosts:
      - yourhost.yourdomain.com
```

Source pages
------------
https://kubernetes.io/docs/tutorials/kubernetes-basics/

https://cwienczek.com/2018/05/jupyter-on-kubernetes-the-easy-way/

https://zero-to-jupyterhub.readthedocs.io/en/latest/

https://tsi-ccdoc.readthedocs.io/en/master/

https://developers.caffeina.com/a-kubernetes-cluster-on-virtualbox-20d64666a678


Slack message
-------------
jo a az se budeme nekdy pozdeji bavit o produkcnim postaveni toho kubernetes sveta, tak se muzeme inspirovat/oprit o https://github.com/kubenow/KubeNow . jednak se na tom asi spolupodili pak znamych ze sveta a hlavne to pouziva nastroje, ktere stejne nasi lidi pouzivaji - terraform, packer, ansible. pro management kubernetes to pouziva kubeadm https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/ co taky vypada dobre a muzes si zkusit postavit pidicuster na jednom stroji i touhle cestou, misto minikube

