# Overview
Sandstone HPC can be deployed on a multi-user system using JupyterHub as a server spawner. In addition to a working JupyterHub installation, you will need to install and configure:
* [sandstone-jupyterhub-login](https://github.com/SandstoneHPC/sandstone-jupyterhub-login) _A login handler for authenticating Sandstone servers against the hub API._
* [sandstone-spawner](https://github.com/SandstoneHPC/sandstone-spawner) _A custom JupyterHub spawner for starting Sandstone servers._

## sandstone-jupyterhub-login

#### Installing
Clone [sandstone-jupyterhub-login](https://github.com/SandstoneHPC/sandstone-jupyterhub-login), and then install the Python module to your Sandstone IDE environment
```
python setup.py install
```

Then modify your Sandstone IDE configuration to use the Sandstone JupyterHub Login and Logout handlers, and to pull the URL prefix from the environment.
```python
import os

LOGIN_HANDLER = 'sandstone_jupyterhub_login.handlers.JupyterHubLoginHandler'
LOGOUT_HANDLER = 'sandstone_jupyterhub_login.handlers.JupyterHubLogoutHandler'

URL_PREFIX = os.environ.get('SANDSTONE_PREFIX', '')
```

JupyterHub can now invoke Sandstone IDE by running
```
<sandstone-python-path>/bin/sandstone-jupyterhub
```

#### Using self-signed certificates
If you have deployed JupyterHub over SSL using a self-signed certificate, then you must deconfigure verification in the login handler:
```python
VERIFY_JH_CERT = False
```