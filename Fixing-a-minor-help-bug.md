```jupyterhub -h``` is followed by an error
```
$ 'ERROR:asyncio:Task exception was never retrieved'
$ ...
```
Just noting that this happens even when installing JupyterHub in a fresh virtualenv (Python 3.6, 3.7). Other than this, JupyterHub seems to be working fine, but it is a bit disconcerting/noisy.

In file ```jupyter_project/lib/python3.6/site-packages/jupyterhub/app.py``` fix 2 parts:
1. Remove ```loop.add_callback(self.launch_instance_async, argv)```
   and instead add ```task = asyncio.ensure_future(self.launch_instance_async(argv))```
2. ```
finally:
+            if task.done():
+                # re-raise exceptions in launch_instance_async
+                task.result()
            loop.stop()
```
            loop.close()