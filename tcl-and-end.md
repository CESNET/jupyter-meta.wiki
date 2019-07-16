EasyBuild requires 2 packages to work, TCL and Environment modules. TCL apperently has to be 8.5, newer 8.6 can potentially causes conflicts (haven't tested  though).

Intallation
=============
Complete manual on http://easybuild.readthedocs.io/en/latest/Installing-environment-modules-without-root-permissions.html#installing-env-mod-c

TCL
-----
* Unpack  SC-GPU1/EasyBuild/TCL/ tcl8.5.15-src.tar.gz (```tar xfvz tcl8.5.15-src.tar.gz```) (or download as  ```wget https://sourceforge.net/projects/tcl/files/Tcl/8.5.15/tcl8.5.15-src.tar.gz```)
* Default installation

```
cd tcl8.5.15/unix
./configure
make -j
sudo make install
```  

Environment modules 
--------
* Unpack  SC-GPU1/EasyBuild/EnvironmentModules/modules-3.2.10.tar.gz (```tar xfvz modules-3.2.10.tar.gz```) (or download as ```wget https://sourceforge.net/projects/modules/files/Modules/modules-3.2.10/modules-3.2.10.tar.gz```)
* Installation into  ```/opt/modules ``` 
* Note by Vojta: had to add ``` --with-tcl-ver=8.5  --with-tclx-ver=8.5 ```  , otherwise the configure script crashed with ``` error: Must specify version (X.Y) if using this option```
 
```
./configure --prefix=/opt/modules --with-tcl=/usr/local/lib --with-tcl-ver=8.5  --with-tclx-ver=8.5 
make -j
sudo make install
```

/etc/bash.bashrc
------
Add these lines to ```/etc/bash.bashrc``` if installing for all users, or ```.bashrc``` in your home directory, if installing only locally for yourself
```
export PATH=/opt/modules/Modules/3.2.10/bin:$PATH
export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH
source /opt/modules/Modules/3.2.10/init/bash
```

