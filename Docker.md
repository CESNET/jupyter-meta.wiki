This page contains all information and data received during the Docker training.

Installation on Ubuntu

[Docker installation](Docker-installation)

Slide presentations
`sika.link/docker` on here in repo [Docker Introduction.pdf](https://github.com/CESNET/jupyter-meta/blob/master/TrainingDockerKubernetes2019/Presentations/Docker%20Introduction.pdf) and [Docker Advanced.pdf](jupyter-meta/TrainingDockerKubernetes2019/Presentations/Compose,%20Machine%20&%20CI.pdf)

**Docker examples repository**
https://github.com/ondrejsika/docker-training-examples

Traefik Let's Encrypt 
https://github.com/ondrejsika/traefik-le

Other covered topics
- Graylog, ELK - Agregace logu
- Ansible - Automatizace
- Frontend - React + Next.js
- Terraform - Infrastructure as a code
- Cloudflare - Dns, DDoS ochrana, CDN
- Cloudy - DigitalOcean (nejevnejsi, nejjednodusi), AWS, CGP

Zde je ukazka nasazeni Docker Compose pomoci Ansible (Docker Compose with Ansible)
https://github.com/ondrejsika/ansible-docker-compose--example

Zde ukazka Automatickeho nasazeni pomoci Gitlab CI (Automatic deployment with Gitlab CI)
https://github.com/ondrejsika/gitlab-ci-docker-compose-traefik--example

Jinak zajimave repozitare jsem sepsal sem (list of interesting repositories)
https://ondrej-sika.cz/repozitare/

How to code
12factor.net

The Cloud Native Computing Foundation
cncf.io - konsorcium

Docker and Kubernetes code editor
vscode https://github.com/microsoft/vscode

**Notes for docker**
- host can see inside containers, but not the other way around (processes, kill,...)
- docker runs either under root or under the group docker
- `docker help run`

  `docker help help`

  `docker info`

  `docker system df`

  `docker system prune -h`

- `docker run image command args` (`-d` on background)
- entry point? `/`?
- `docker run -ti debian` - interactive bach from container (ctrl+c to end)
- `docker start -a hash` - persistent data in /var/lib/docker/volumes
- `docker run --ipc=container_id` - file sharing between containers

**Notes for dockerfiles**
- FROM system (hub.docker.com)
- RUN bash -c "command"
- apt install no recommends packages - RUN bash -c 'special_command'
- docker build -t tag:name
- .dockerignore
- COPY . .
- LAYERS!!! &&
- RUN rm -rf /var/lib/apt /var/cache
- Speed up - COPY requirements.txt . (does not go through them again)
           - COPY . .
           - the most expensive commands should be on top of a dockerfile (apt)
- faster build - export DOCKER_BUILDKIT=1

**Notes for docker composer**
- YAML - learnxinyminutes.com
- compose file - docs.docker.com
- docker-compose.yml mandatory
- docker-compose config - shows how he run it
- COMMAND: bash -c '...'
- proxy - traefik (instead of apache and enginx)
- NIP.IO - DNS for ip
- multiple compose files with -f

**Notes for docker machine**
- it is docker in virtual machine
- tlk.io/docker
- docker-machine ssh name