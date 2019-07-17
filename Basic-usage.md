This is a set of basic Jupyter commands that are needed in order to set it up properly.

To display all command line options that are available for configuration
```
jupyterhub --help-all
```

Always load the environment before working with Jupyter
```
source jupyter_project/bin/activate
```

Generate default config file
```
jupyterhub --generate-config -f /etc/jupyterhub/jupyterhub_config.py
```

Spawn the server on 10.0.1.2:443 with https
```
jupyterhub --ip 10.0.1.2 --port 443 --ssl-key my_ssl.key --ssl-cert my_ssl.cert
```