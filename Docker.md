This page contains all information and data received during the Docker training.

Docker installation
-------------------
```
https://ondrej-sika.cz/docker/instalace/
```

For Ubuntu the Community edition (CE) is enough, no need to go Enterprise (EE)
```
https://docs.docker.com/install/linux/docker-ce/ubuntu/
```

Get dependencies
```
sudo apt-get remove docker docker-engine docker.io containerd runc
sudo apt-get update
sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common
```

Add Docker’s official GPG key
```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```

Set up the stable repository
```
sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"
```

Install Docker Engine - Community
```
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io
```

Verify
```
sudo docker run hello-world
```

**Alternative installation from .deb package**: Go to https://download.docker.com/linux/ubuntu/dists/, choose your Ubuntu version, browse to `pool/stable/`, choose amd64 and download the `.deb` file. Install Docker Engine
```
sudo dpkg -i /path/to/package.deb
```