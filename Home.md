Installation locally for testing
=========
[Prepare environment](Prepare-environment)

[Jupyterhub and Jupyter notebook](Jupyterhub-and-Jupyter-notebook)

[Using Docker](Using-Docker)

[Kubernetes](Kubernetes-installation)

Setting up OpenStack virtual machine
=========
Detailed description at https://cloud.gitlab-pages.ics.muni.cz/documentation/quick-start/ 

1. Sign in to https://dashboard.cloud.muni.cz
2. Create Key Pair, Update Security Group (ssh access at minimum)
3. Create Virtual Machine Instance with image ```ubuntu-bionic-x86_64``` and assigned ssh key pair
4. Associate Floating IP
5. Connect via ssh to ```ubuntu@floating_ip``` using the created and assigned key pair

It is also possible to use `Terraform` for spawning a virtual machine through a series of terminal commands: [Terraform](Terraform)

Running Jupyterhub and Jupyter notebooks 
=========
**Primary cluster node:** ```jupyter.cloud.metacentrum.cz```

**Jupyterhub webserver:** ```https://jupyter.cloud.metacentrum.cz``` (cloud cluster - port 443, PBS spawner 8443)

[Basic usage](Basic-usage)

[Local authentication](Local-authentication)

[SSL authentication](SSL-authentication)

[Kerberos authentication](Kerberos-authentication)

[PBS spawner](pbs-spawner)

[Spawners](Spawners)

[Kubernetes](Kubernetes)

[Kubernetes with kubeadm](Kubernetes-with-Kubeadm)

[](Testing)

[Using personal notebook](Using-personal-notebook)

[Running docker on gpu](Running-docker-on-gpu)

Docker and Kubernetes training (Aug 5th - 9th, 2019, Prague)
=========

[General info](General-info)

[Docker](Docker)

[Kubernetes](Kubernetes-Training)

Others
=========
[Fixing a minor -h bug in Jupyterhub](Fixing-a-minor-help-bug-in-Jupyterhub)

[Saving git credentials](Saving-git-credentials)

[Useful pages](Useful-www-pages)

Markdown Formatting Example
=========
[Formatting example](tcl-and-end) 

[](Plan)

