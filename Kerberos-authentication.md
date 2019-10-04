Installation
```
sudo apt-get install libpam-krb5
```

Kerberos authentication file
```
wget https://metavo.metacentrum.cz/krb5.conf
```

Add this code to `jupyterhub_config.py`
```
class KDBAuthenticator(Authenticator):

    @gen.coroutine
    def authenticate(self, handler, data):

        user = data.get('username', 'None').lower()
        self.log.info('Authenticating: ' + user)
        pwrd = data['password']

        realm = 'META'
        kinit = '/opt/conda/bin/kinit'
        krbcc = '/srv/jupyterhub/krb5cc_%s' % (user,) # This path is on the sha$
        kuser = '%s@%s' % (user, realm)

        kinit_args = [kinit, kuser, '-c', krbcc]
        pecho_args = ['echo', '-n', pwrd]
        self.log.info('Running: ' + ' '.join(kinit_args))

        pecho = Popen(pecho_args, stdout=PIPE)
        kinit = Popen(kinit_args, stdin=pecho.stdout, stdout=PIPE, stderr=PIPE)

        self.log.info(kinit.communicate())
        ans = None
        if os.path.isfile(krbcc):
            os.chmod(krbcc, 0o666)        
            ans = user
        return ans  

```   