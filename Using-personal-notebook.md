How to use personal docker image by its user
--------------------------------------------
in config.yaml add

```
singleuser:
  image:
    name: <image> (example: elyra/nb2kg)
    tag: dev
  storage:
    dynamic:
      storageClass: nfs-dynamic
  extraEnv:
    KG_URL: <FQDN of Gateway Endpoint>
    KG_HTTP_USER: <user>
    KERNEL_USERNAME: jovyan
    KG_REQUEST_TIMEOUT: 60

```

How to add personal source files into user's notebook image
-----------------------------------------------------------
Copy files into container and your home folder as ```$ kubectl cp <file-spec-src> <file-spec-dest>```

Template

```kubectl cp /path/to/file my-pod:/path/to/file```

Example

```kubectl cp /home/user/mynotebook.ipynb jupyterhubdockercppkrb-69d59cdf5b-j2zhb:/home/user/mynotebook.ipynb```


Entering jupyterhub pod

``` kubectl exec -t -i jupyterhubdockercppkrb-69d59cdf5b-j2zhb bash ```


Setting compute limits for each user
------------------------------------
in config.yaml add

```
singleuser:
  cpu:
    limit: 1
    guarantee: 0.05
  memory:
    limit: 2G
    guarantee: 512M
  storage:
    type: none
```

