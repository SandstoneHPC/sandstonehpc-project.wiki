## Overview
Sandstone HPC can be deployed on a multi-user system using JupyterHub as a server spawner. In addition to a working JupyterHub installation, you will need to install and configure:
* [sandstone-jupyterhub-login](https://github.com/SandstoneHPC/sandstone-jupyterhub-login) _A login handler for authenticating Sandstone servers against the hub API._
* [sandstone-spawner](https://github.com/SandstoneHPC/sandstone-spawner) _A custom JupyterHub spawner for starting Sandstone servers._