This page describes the installation of Jupyterhub and Jupyter notebook (and all required dependencies) on a fresh Ubuntu image.

```
sudo apt update  && \
sudo apt upgrade &&
```
```
sudo apt install python3-pip python3-dev
sudo -H pip3 install --upgrade pip
mkdir jupyter
sudo -H pip3 install virtualenv
cd jupyter/
virtualenv jupyter_project
source jupyter_project/bin/activate
pip install jupyter
jupyter noteboofk
sudo apt-get install npm nodejs-legacy
sudo apt-get install npm nodejs
python3 -m pip install jupyterhub
npm install -g configurable-http-proxy
sudo npm install -g configurable-http-proxy
sudo python3 -m pip install notebook
pip install jupyterhub
```