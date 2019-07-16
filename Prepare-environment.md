Get packages up-to-date
```
sudo apt update      && \
sudo apt upgrade     && \
sudo apt autoremove  && \
sudo apt purge       && \
sudo apt clean       && \
sudo rm -rf /var/lib/apt/lists/*
```

Install dependencies
```
sudo apt install python3-pip python3-dev
sudo -H pip3 install --upgrade pip
sudo -H pip3 install virtualenv
sudo apt-get install npm nodejs
sudo npm install -g configurable-http-proxy
```

Install Jupyterhub and Jupyter notebook
```
virtualenv jupyter_project
source jupyter_project/bin/activate
pip install jupyter
python3 -m pip install notebook
python3 -m pip install jupyterhub
```
