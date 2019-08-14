This page contains all information and data received during the Kubernetes training.

[Kubernetes installation](Kubernetes-installation)

Main repository
https://github.com/ondrejsika/kubernetes-training

Other repositories
- Kubernetes Ingress pomocí Traefiku https://github.com/ondrejsika/kubernetes-ingress-traefik
- Jednoduchy HELM balicek - https://github.com/ondrejsika/one-image-helm
- Kubernetes na Digital Ocean - https://github.com/ondrejsika/terraform-do-kubernetes-example
- Gitlab na Digital Ocean - https://github.com/ondrejsika/terraform-demo-gitlab
- NFS na Digital Ocean - https://github.com/ondrejsika/terraform-demo-nfs

Jinak vsechny zajimave repozitare jsem sepsal sem, muzete se inspirovat:
https://ondrej-sika.cz/repozitare/

**Notes**
- CNCF.io (big tool players, no docker)
- kubcadm - VMs
- link.sika/k8s
- minikube driver microk8s
- kubectl --getnodes
- fix minikube download link from v0.30.0 to latest
- chat tlk.io/k8scz
- docker desktop uses kubectl from docker - possible conflict (only on Windows?)
- nodeport - its range is 30000-32xxx, probably 32768 (for load balancing)
- kubectl apply -f "file.yml"
  kubectl get -f "file.yml"
- load balancer before cluster
- kubernetes.io/docs
- do jupyterhub like nginx (webapp)