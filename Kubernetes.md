This page describes how to use Jupyter with Kubernetes.


Minikube
--------
Simple deyployment .yml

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
```

Apply
```
kubectl apply -f jupyter.yaml --namespace jupyter
```

Logs with UI token
```
kubectl logs -n jupyter jupyter-notebook-57757bf84d-rwl7m
```

Source pages
------------
https://zero-to-jupyterhub.readthedocs.io/en/latest/

https://tsi-ccdoc.readthedocs.io/en/master/

https://developers.caffeina.com/a-kubernetes-cluster-on-virtualbox-20d64666a678

Slack message
-------------
jo a az se budeme nekdy pozdeji bavit o produkcnim postaveni toho kubernetes sveta, tak se muzeme inspirovat/oprit o https://github.com/kubenow/KubeNow . jednak se na tom asi spolupodili pak znamych ze sveta a hlavne to pouziva nastroje, ktere stejne nasi lidi pouzivaji - terraform, packer, ansible. pro management kubernetes to pouziva kubeadm https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/ co taky vypada dobre a muzes si zkusit postavit pidicuster na jednom stroji i touhle cestou, misto minikube

