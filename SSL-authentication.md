This page describes how to secure Jupyterhub with SSL authentication.

1. Generate a key and a certificate
   ```
   sudo mkdir /etc/jupyterhub/ssl
   sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/jupyterhub/ssl/jupyterhub.key -out    /etc/jupyterhub/ssl/jupyterhub.crt
   ```

2. Start Jupyterhub with SSL authentication
   ```
   jupyterhub --ssl-key /etc/jupyterhub/ssl/jupyterhub.key --ssl-cert /etc/jupyterhub/ssl/jupyterhub.crt
   ```

3. Spawn a Jupyter notebook in a browser as ```https://jupyterhub_ip:port```

Source pages
------------
https://zonca.github.io/2016/04/jupyterhub-sdsc-cloud.html