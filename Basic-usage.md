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

Source pages
------------
https://jupyterhub.readthedocs.io/en/stable/

https://github.com/jupyterhub/jupyterhub/wiki/Installation-of-Jupyterhub-on-remote-server

https://nb4799.neu.edu/wordpress/?p=237

https://medium.com/hi-optimus/how-install-optimus-and-jupyterhub-on-digital-ocean-1f80b7d143a3

https://github.com/pupster90/io_Hub_Setup

https://zonca.github.io/2016/04/jupyterhub-sdsc-cloud.html

https://github.com/jupyterhub/jupyterhub/wiki/Run-jupyterhub-as-a-system-service

https://jupyterhub.readthedocs.io/en/0.7.2/getting-started.html

Tutorial videos
---------------
https://www.youtube.com/watch?v=gSVvxOchT8Y

https://www.youtube.com/watch?v=VnMSjR5IoS8

Books
-----