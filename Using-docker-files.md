This page shows how to work with Jupyter using Docker

Install docker
```
sudo snap install docker
```

The main docker file in ```Docker Hub``` database
```
https://hub.docker.com/r/jupyterhub/jupyterhub
```

The JupyterHub docker image can be started with the following command
```
docker run -d -p 8000:8000 --name jupyterhub jupyterhub/jupyterhub jupyterhub
```