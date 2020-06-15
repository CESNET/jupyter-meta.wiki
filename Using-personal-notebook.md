How to use personal docker image by its user
=================================================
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

Limits for each user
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

