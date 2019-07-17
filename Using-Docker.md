This page shows how to work with Jupyter using Docker.

Install docker
```
sudo snap install docker
```

The main docker file in ```Docker Hub``` database
```
https://hub.docker.com/r/jupyterhub/jupyterhub
```

The JupyterHub docker image can be started with the following command. This command will create a container named ```jupyterhub``` that you can stop and resume with ```docker stop``` and ```docker start``` respectively.
```
docker run -d -p 8000:8000 --name jupyterhub jupyterhub/jupyterhub jupyterhub
```

If you want to run docker on a computer that has a public IP then you should (as in MUST) **secure it with ssl** by adding ssl options to your docker configuration or using a **ssl enabled proxy**.

[Mounting volumes](https://docs.docker.com/storage/volumes/) will allow you to store data outside the docker image (host system) so it will be persistent, even when you start a new image.

Source pages
------------

https://jupyterhub.readthedocs.io/en/stable/quickstart-docker.html#alternate-installation-using-docker

https://hub.docker.com/

https://github.com/jupyterhub/jupyterhub-deploy-docker

https://github.com/bgruening/docker-jupyter-notebook/blob/master/Dockerfile

Books
-----
_Docker in Action_ (Jeff Nickoloff, ISBN 9781633430235, also as e-book)

_Docker in Practice_ (Ian Miell and Aidan Hobson Sayers, ISBN 9781617292729, also as e-book]
