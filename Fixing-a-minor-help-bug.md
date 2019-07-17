```jupyterhub -h``` is followed by an error
```
$ 'ERROR:asyncio:Task exception was never retrieved'
...
```
Just noting that this happens even when installing JupyterHub in a fresh virtualenv (Python 3.6, 3.7). Other than this, JupyterHub seems to be working fine, but it is a bit disconcerting/noisy.