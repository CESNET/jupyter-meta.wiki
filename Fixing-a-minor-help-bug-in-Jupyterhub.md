```jupyterhub -h``` is followed by an error
```
$ 'ERROR:asyncio:Task exception was never retrieved'
$ ...
```
Just noting that this happens even when installing JupyterHub in a fresh virtualenv (Python 3.6, 3.7). Other than this, JupyterHub seems to be working fine, but it is a bit disconcerting/noisy.

To fix this, update 2 parts of code in ```jupyter_project/lib/python3.6/site-packages/jupyterhub/app.py``` (or use a diff patch file TODO)
1. Remove 

   ```diff
   - loop.add_callback(self.launch_instance_async, argv)
   ```
   
   and instead add 

   ```diff
   + task = asyncio.ensure_future(self.launch_instance_async(argv))
   ```

2. Add if condition
   ```diff
   finally:
   +  if task.done():
   +     # re-raise exceptions in launch_instance_async
   +     task.result()
     loop.stop()
     loop.close()
   ```

