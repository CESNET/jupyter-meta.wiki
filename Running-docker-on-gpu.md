Using *Singularity*, to which docker images can be converted
=================================================================

Basic usecases
--------------------------

Some basic usecases covering the singularity usage are bellow. Please note, that mentioning all nuances (especially usage of various versions of MPI or running parallel job on different infiniband HW) is beyond scope of this section.

Interactive session
--------------------

```
[user@machine \~]$ singularity shell docker.img
Singularity: Invoking an interactive shell within container...
(SINGULARITY_JESSIE)user@machine:~$
```

Running command
-----------------

```
[user@machine ~]$ singularity exec docker.img bash -c "docker --version"
Docker version 19.03.6, build 369ce74a3c
```

PBS Pro: singularity interactive session
---------------------------------------------------
```
qsub -I -l select=1:ngpus=1 -l walltime=24:00:00 -- /usr/bin/singularity shell docker.img
```


PBS Pro: running script inside singularity container
------------------------------------------------------
```
qsub -l select=1:ngpus=1 -l walltime=24:00:00 -- /usr/bin/singularity exec -B /path/to/script:/home/username/script.sh docker.img bash -c "/home/username/script.sh"
```

The ```-B /path/to/script:/home/username/script.sh``` option will bind the host directory (```/path/to/script```) to container directory (in this example ```/home/username```). Without this option, the container will automatically bind to itself host directories on computational node where the job is run and the script may not be found. 

Using VNC for interactive graphic sessions
-------------------------------------------
Complex manual at https://wiki.metacentrum.cz/wiki/Remote_desktop

**Tunneling through ssh**

```
ssh user@skirit.ics.muni.cz
user@skirit:~$  qsub -I -l select=1:ngpus=1:ncpus=1:mem=4gb:scratch_local=10gb -l walltime=0:15:00
qsub: waiting for job 1084695.meta-pbs.metacentrum.cz to start
qsub: job 1084695.meta-pbs.metacentrum.cz ready
(STRETCH)user@nympha12:~$ module add gui
(STRETCH)user@nympha12:~$ gui start --ssh
Your VNC session has been started.
The connection details are as follows:
  Remote Host : localhost
  Port        : 11700
  Use SSH tun.: yes
  SSH Server  : nympha12.meta.zcu.cz
  SSH User    : user
  VNC Password: dh4RTpgS
  Display     : :20
```

To access the session through VNC client, you'll need the port (here 11700), SSH server name (here nympha12.meta.zcu.cz), username and VNC password (here dh4RTpgS).
