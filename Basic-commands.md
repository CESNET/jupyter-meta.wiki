This is a set of basic Jupyter commands that are needed in order to set it up properly.

Always load the environment before working with Jupyter
```

```

Generate default config file
```
jupyterhub --generate-config -f /etc/jupyterhub/jupyterhub_config.py
```

Spawn the server on 10.0.1.2:443 with https
```
jupyterhub --ip 10.0.1.2 --port 443 --ssl-key my_ssl.key --ssl-cert my_ssl.cert
```