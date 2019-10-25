Server IP
```
147.251.124.148
```

Jupyterhub wirh Python3 notebooks
```
147.251.124.148:8080
```

Connection via ssh
```
ssh -i .ssh/jupyter-key ubuntu@147.251.124.148
```

jupyter-key
```
-----BEGIN RSA PRIVATE KEY-----
MIIEogIBAAKCAQEAlljYq8rpgHykr4BdI8z8cnQCDenuCZl0cWtsYyeukVl0NlJy
iMFYNsNr5HtLrtKgKnIWgGtREfL+mEix5EGzsK6NLsKs/swHMYyatT00Cya5+GoR
Oh6px3Ly8wz1NcAqDcUp5k90qPAq7Ve6It9cdxZ9hKV1MJKyRBEFrsVbgcznDdNN
Q2aNfm0QC5DN1mvJrE9dvZSl7mudQCIAsKvsiQeRCWNz0hTpaMFQrdnO0Tw5DW28
xVKODV0kW7SmubAEjIIv3FIC0fHYZVXDPmaNzLgxheO8t2rgbOtkEmhpESuJ9BDu
SidFT+pLTmEntZ6PIm8f/RSCsQUXw59VLYp1JQIDAQABAoIBAEJqdzTUy3fmF/4r
b3m8ORz6YFnzKCN3dbgQ422d/wDYinzgyRXei3CNvaDOUq2k//ogMg6C2epa9Nsi
6erSl2WKhnXMrA1W5iqeWU2M/uuaLPcvK/MHzqp7/hUeeUhIXot8uLi0Cu4CQoRc
h66WC0vUVJh/WxidBUEKX/9H0dexll4ZmO68w4j0P97hos58B5gKGazpKfL8NM7G
Yj+bMG9EFlrcwvq9NN3jpE48lXdkW5oKhkpMQVWoH1iFBoocUUuuGw36J8A44FAH
gE2jqOxNUwizievnRjG1ZRiVTrBA/4tQT9KH8eW7RfOCidaocDeKe7yBb8ygK/5g
KPIDKxUCgYEAxXgoCSYWUmVzC4Ysko7yogL/Ps19/NKdY7hfdYXBdul8WRfXo4iD
GS/FcPZcaM/oSUbh/yxOsPuLpKavoTOrViuhdVVLocs9pCcbvnJqMaVo7A4iiVLx
+xHziax497r9KavYu1OV3UAVXEFCbfxqfdJ6xVDrmDXy4S3qWQDJzS8CgYEAwukU
tD5elHHoZ6dKD3jlRZV5GYIo3ltkC6WH8alVZo90Y/ZLJk2VGzTVDbCsWJdekwFN
p4B2oktKbeI8rQj+vELfIWaSLESxflgjCvw/pYm7z3bLbRGAR1AhgM5PFwXgR9s1
yu6lq3ZiydXArFxT7+xRzvOq9dWBAS4P9oXd1esCgYADfHSQfMimGb5nNK4yxC1K
aO0iqbQQs5MtwIKG656Xv9V/KSmYbH+MAUjmDqNhAlKigIra22hkPXygooS1PtlG
gyytipz0NUdYT4xw10pCqB3rFPDNJda5zP5UruPP09BGXQ9Nd1NM/aWi5FAM6wji
QcYDF8OhA0rPaOUbPyVQ5wKBgHYvlRFSPFFw3IZ1pu/I0+UkpKC2Dwf9jKWPQuZj
Ulh1JhMzFhBsvLwZhhLeDTNO3dbv1GF8APOaCdClfTtDGAuZ1OjQ5FOZd7LvyJfx
qro60ToUg3doREt5qEcNUmHYe022+2BI4wYcK/zM8x7QgUkbF+QQVproUmgfwSgv
tfrvAoGAKrayz/3Nn3A/TKw6f3iI9tcTJxMXzVyDW7ql558mHhn93ZFLQfKS+zYB
f1zixT2aqU6K9UsAfC4fYrtPM8RksFYYCmEGd1wvvvVLhaCNLLsPzEOrIh6MK2K8
kKhZEsScKlvynpCCN4WUw/giSBf/o+6xnM6QcTLXVFtSwoMrjxs=
-----END RSA PRIVATE KEY-----
```

Kerberos docker changes
```
RUN apt-get -y update && apt-get -y install libpam-krb5
RUN wget https://metavo.metacentrum.cz/krb5.conf && \
    cp krb5.conf /etc/krb5.conf

COPY kerberos2.class kerberos2.class

CMD ["jupyterhub", "--generate-config"]
RUN cat kerberos2.class >> jupyterhub_config.py
```

kerberos2.class
```
c.PAMAuthenticator.open_sessions = False

from jupyterhub.auth import PAMAuthenticator
import pamela
from tornado import gen

class KerberosPAMAuthenticator(PAMAuthenticator):
    @gen.coroutine
    def authenticate(self, handler, data):
        """Authenticate with PAM, and return the username if login is successful.

        Return None otherwise.

        Establish credentials when authenticating instead of reinitializing them
        so that a Kerberos cred cache has the proper UID in it.
        """
        username = data['username']
        try:
            pamela.authenticate(username, data['password'], service=self.service, resetcred=pamela.PAM_E$
        except pamela.PAMError as e:
            if handler is not None:
                self.log.warning("PAMkrb Authentication failed (%s@%s): %s", username, handler.request.r$
            else:
                self.log.warning("PAMkrb Authentication failed: %s", e)
        else:
            return username

c.JupyterHub.authenticator_class = KerberosPAMAuthenticator
```

```
chmod 600 jupyter-key
```

Sources
-------------
https://github.com/minrk/pamela/blob/master/pamela.py