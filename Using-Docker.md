This page shows how to work with Jupyterhub using Docker.

The installation of the newest version of Docker (preferable)

[Docker installation](Docker-installation)

Or simple installation using `snap`, which currently (Aug 2019) installs version _18.06-ce_
```
sudo snap install docker
```

The main jupyterhub file in ```Docker Hub``` database
```
https://hub.docker.com/r/jupyterhub/jupyterhub
```

The JupyterHub docker image can be started with the following command. This command will create a container named ```jupyterhub``` that you can stop and resume with ```docker stop``` and ```docker start``` respectively. The container communicates through port 80 (the second 80 after `-p`) which is bound to port 80 on the host (the first 80 after `-p`)
```
docker run -d -p 80:80 --name jupyterhub jupyterhub/jupyterhub jupyterhub
```

If you want to run docker on a computer that has a public IP then you should (as in MUST) **secure it with ssl** by adding ssl options to your docker configuration or using a **ssl enabled proxy**.

It is necessary to open up the proper port on the server where the containers run and communicate with the outside world.

Open port 80 in OpenStack
`Project->Network->Security groups`. There should be one `default` security group if you followed the manual for creating OpenStack VMs properly, so click the right rule management button and add a HTTP rule.

If necessary (shouldn't be), open port 80 in `iptables`, but before that you must delete the previous rejecting rule to switch the order
```
sudo iptables -D FORWARD -j REJECT --reject-with icmp-host-prohibited
```
Now open incoming communication on port 80
```
sudo iptables -A INPUT -p tcp -m state --state NEW -m tcp --dport 80 -j ACCEPT
```

and in the end add it back 
```
sudo iptables -A FORWARD -j REJECT --reject-with icmp-host-prohibited
```

Now the global rejecting rule is after the port 80 rule so it does not apply on port 80.


Also allow all tcp connections on port 80 in Ubuntu's firewall
```
sudo ufw allow 80/tcp
```

[Mounting volumes](https://docs.docker.com/storage/volumes/) will allow you to store data outside the docker image (host system) so it will be persistent, even when you start a new image.

Docker Key Components
----------------------------------------------------------------
Diagram of docker key components and how it works together. The differences in our case are the authenticator, we use Kerberos, and the spawner, we use BatchSpawner and DockerSpawner.

Source https://github.com/jupyterhub/jupyterhub-deploy-docker

![jupyterhub-docker](https://user-images.githubusercontent.com/30599623/61516244-dd3f1200-aa04-11e9-9421-5594485b4aef.png)

Example Docker file using Conda
-------------------
**note:** This example uses ```conda``` to install the necessary software, which will probably be one option of all needed docker files in the future. Docker file consistent with ```pip```, ```snap```, ```npm```, etc. will be added later.
 
Source https://hub.docker.com/r/jupyterhub/jupyterhub/dockerfile

```docker
# An incomplete base Docker image for running JupyterHub
#
# Add your configuration to create a complete derivative Docker image.
#
# Include your configuration settings by starting with one of two options:
#
# Option 1:
#
# FROM jupyterhub/jupyterhub:latest
#
# And put your configuration file jupyterhub_config.py in /srv/jupyterhub/jupyterhub_config.py.
#
# Option 2:
#
# Or you can create your jupyterhub config and database on the host machine, and mount it with:
#
# docker run -v $PWD:/srv/jupyterhub -t jupyterhub/jupyterhub
#
# NOTE
# If you base on jupyterhub/jupyterhub-onbuild
# your jupyterhub_config.py will be added automatically
# from your docker directory.

FROM ubuntu:18.04
LABEL maintainer="Jupyter Project <jupyter@googlegroups.com>"

# install nodejs, utf8 locale, set CDN because default httpredir is unreliable
ENV DEBIAN_FRONTEND noninteractive
RUN apt-get -y update && \
    apt-get -y upgrade && \
    apt-get -y install wget git bzip2 && \
    apt-get purge && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*
ENV LANG C.UTF-8

# install Python + NodeJS with conda
RUN wget -q https://repo.continuum.io/miniconda/Miniconda3-4.5.11-Linux-x86_64.sh -O /tmp/miniconda.sh  && \
    echo 'e1045ee415162f944b6aebfe560b8fee */tmp/miniconda.sh' | md5sum -c - && \
    bash /tmp/miniconda.sh -f -b -p /opt/conda && \
    /opt/conda/bin/conda install --yes -c conda-forge \
      python=3.6 sqlalchemy tornado jinja2 traitlets requests pip pycurl \
      nodejs configurable-http-proxy && \
    /opt/conda/bin/pip install --upgrade pip && \
    rm /tmp/miniconda.sh
ENV PATH=/opt/conda/bin:$PATH

ADD . /src/jupyterhub
WORKDIR /src/jupyterhub

RUN pip install . && \
    rm -rf $PWD ~/.cache ~/.npm

RUN mkdir -p /srv/jupyterhub/
WORKDIR /srv/jupyterhub/
EXPOSE 8000

LABEL org.jupyter.service="jupyterhub"

CMD ["jupyterhub"]
```

Docker file using pip and snap
------------------------------
```
FROM ubuntu:18.04
LABEL maintainer="Jupyter Project <jupyter@googlegroups.com>"

# install nodejs, utf8 locale, set CDN because default httpredir is unreliable
ENV DEBIAN_FRONTEND noninteractive
RUN apt update      && \
    apt upgrade     && \
    apt autoremove  && \
    apt purge       && \
    apt clean       && \
    rm -rf /var/lib/apt/lists/*
ENV LANG C.UTF-8

# install Python + NodeJS + virtualenv
RUN apt install python3-pip python3-dev \
    pip3 install --upgrade pip \
    pip3 install virtualenv \
    apt-get install npm nodejs \
    npm install -g configurable-http-proxy

ADD . /src/jupyterhub
WORKDIR /src/jupyterhub

RUN pip install . && \
    rm -rf $PWD ~/.cache ~/.npm

RUN mkdir -p /srv/jupyterhub/
WORKDIR /srv/jupyterhub/
EXPOSE 8000
EXPOSE 20202

LABEL org.jupyter.service="jupyterhub"

CMD ["jupyterhub"]
```
To use a basic jupyter notebook with python 3 core, you need to install them right after you install jupyterhub. Either with conda
```
conda install notebook 
```
and if you need jupyterlab
```
conda install jupyterlab
```

Instead of conda you can use apt or pip
```
apt install jupyter-notebook
pip install notebook
```

Source pages
------------
https://docs.docker.com/get-started/ (outstanding tutorial)

https://docs.docker.com/engine/reference/run/#network-settings

https://docs.docker.com/v17.09/engine/userguide/networking/

https://jupyterhub.readthedocs.io/en/stable/quickstart-docker.html#alternate-installation-using-docker

https://hub.docker.com/

https://github.com/jupyterhub/jupyterhub-deploy-docker

https://github.com/bgruening/docker-jupyter-notebook/blob/master/Dockerfile

Books
-----
_Docker in Action_ (Jeff Nickoloff, ISBN 9781633430235, also as e-book)

_Docker in Practice_ (Ian Miell and Aidan Hobson Sayers, ISBN 9781617292729, also as e-book)
