This page describes how to use Jupyterhub with Kubernetes.


Minikube
--------
```
minikube start
kubectl cluster-info
kubectl get nodes
```
```
kubectl run jupyterhub --image=jupyterhub/jupyterhub:latest --port=8000
kubectl get deployments
kubectl proxy
kubectl get pods
curl http://localhost:8001/api/v1/namespaces/default/pods/jupyterhub-c87496f8d-cx5zc/proxy/
```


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

Logs with UI token
```
kubectl logs -n jupyter jupyter-notebook-57757bf84d-rwl7m
```

Test on localhost
```
kubectl port-forward jupyter-notebook-57757bf84d-rwl7m 80:80 -n jupyter
```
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

https://zero-to-jupyterhub.readthedocs.io/en/latest/

https://tsi-ccdoc.readthedocs.io/en/master/

https://developers.caffeina.com/a-kubernetes-cluster-on-virtualbox-20d64666a678

https://cwienczek.com/2018/05/jupyter-on-kubernetes-the-easy-way/

Slack message
-------------
jo a az se budeme nekdy pozdeji bavit o produkcnim postaveni toho kubernetes sveta, tak se muzeme inspirovat/oprit o https://github.com/kubenow/KubeNow . jednak se na tom asi spolupodili pak znamych ze sveta a hlavne to pouziva nastroje, ktere stejne nasi lidi pouzivaji - terraform, packer, ansible. pro management kubernetes to pouziva kubeadm https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/ co taky vypada dobre a muzes si zkusit postavit pidicuster na jednom stroji i touhle cestou, misto minikube

