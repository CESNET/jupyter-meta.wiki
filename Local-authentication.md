This page describes how to start Jupyterhub and how to log in and spawn Jupyter notebooks using basic local system authentication.

1. The username that is prefered in the ```ubuntu-bionic-x86_64``` image is ```ubuntu```, but if the user does not have an account there, add them as

   ```adduser username ```

2. Edit ports and whitelist users in ```jupyterhub_config.py```
   
   ```
   c.JupyterHub.hub_port = 10101
   c.JupyterHub.port = 20202

   c.Authenticator.admin_users = {'ubuntu', 'root'}
   c.Authenticator.whitelist = {'ubuntu', 'root'} #admin users are automatically whitelisted, here just for completeness

   ```
3. Start ```jupyterhub``` in terminal (don't forget to ```source``` the environment)

4. Spawn Jupyter notebook in a browser by opening ```jupyterhub_ip:port```

   ```127.0.0.1:20202```

   and log in using your Ubuntu credentials. The spawn process may take up to a minute.

   **Note:** User ```ubuntu``` has an unknown password, so set the password yourself with the following commands
    ```                 
    sudo su
    passwd ubuntu
    [...set your prefered password...]
    sudo su ubuntu
    ```         

**Note:** You can use a dummy authenticator for testing by adding following code into ```jupyterhub_config.py```
```
c.JupyterHub.authenticator_class = 'jupyterhub.auth.DummyAuthenticator'
c.DummyAuthenticator.password = 'some_password'
```
https://github.com/jupyterhub/dummyauthenticator