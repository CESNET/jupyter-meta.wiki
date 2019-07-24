The primary objective is to finish Docker files, set up docker containers ("machine independent software packaging with libraries and dependencies with little overhead") and make sure it works on fresh ubuntu virtual machine. Also understand dockerspawner and its manual to spawn docker containers, Swarm cluster and docker machine. Run one VM master container and up to 4 notebook containers and set up NAT ssh access. Deploy docker app.

Understand Kubernetes and its relation to Docker, how kubernetes manages docker containers across multiple machines. Kubernetes is an open source container orchestration platform, allowing large numbers of containers to work together in harmony, reducing operational burden. It helps with things like. Compare kubernetes and docker swarm in its ability to manage multiple containers. The Docker engine itself is responsible for running the actual container image built by running ‘docker build’. Higher level concepts such as service-discovery, loadbalancing and network policies are handled by Kubernetes as well.

Additionally understand batchspawner and its connection to PBS, adding additional cores to jupyterhub, kerberos authentication to jupyterhub, ansible playbooks, minikube.

Summarizing bullet notes
------------------------

Jupyterhub – docker+kubernetes
- ansible - software provisioning, configuration management, and application-deployment tool
  - playbook documentation https://docs.ansible.com/ansible/latest/user_guide/playbooks_intro.html
- add jupyter core https://github.com/pupster90/io_Hub_Setup/blob/master/Start_io_Hub.sh
- authenticator - github, kerberos


Docker – finish docker files with the same instruction, starting in docker containers
- dockerspawner – use to spawn instances
- docker machine – combination of docker engine and virtual machine management
- kerberos identification - panosc (EGI) https://github.com/panosc-eu/panosc/wiki
  - **PAM-krb5** && **krb5.conf**
- requirements.txt


Kubernetes – containers over virtual machines, working over the operating system core https://zero-to-jupyterhub.readthedocs.io/en/latest/
- lightweight virtual machines
- minikube - running kubernetes locally, https://kubernetes.io/docs/setup/learning-environment/minikube/
- helm - setup https://zero-to-jupyterhub.readthedocs.io/en/latest/setup-helm.html
  - docs https://helm.sh/

Batchspawner – use it to spawn instances through PBS
- environment transfer
- appliance in cloud2

