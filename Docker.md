This page contains all information and data received during the Docker training.

Installation on Ubuntu

[Docker installation](Docker-installation)

Slide presentations
`sika.link/docker`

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

**Notes**
- host can see inside containers, but not the other way around (processes, kill,...)
- docker runs either under root or under the group docker
- cncf.io - konsorcium (The Cloud Native Computing Foundation)
- `docker help run`

  `docker help help`

  `docker info`

  `docker system df`

  `docker system prune -h`

- `docker run image command args` (`-d` on background)



