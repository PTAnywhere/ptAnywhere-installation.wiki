This page describes how to use the Ansible provisioning script.

Have you already parametrized it and do you want to run it? Please check [this page](https://github.com/PTAnywhere/ptAnywhere-installation/wiki/Requirements) first.

# Configuration

Edit the __inventory file__ called _machine_ to specify your machine(s) details.
The machines can belong to three different groups:
 * _web_ is the group which contains the machines which will serve the [PTAnywhere API](https://github.com/PTAnywhere/ptAnywhere-api) (and optionally the [HTML widgets](https://github.com/PTAnywhere/ptAnywhere-widgets) which use it).
 * _scheduling_ is the group which contains the machines where the session information will be stored.
 * _pt\_backend_ groups the machines which provide PT instances through their internal [HTTP API](https://github.com/PTAnywhere/pt-instances-management).
 * ([learninglocker-centos7](https://github.com/gomezgoiri/learninglocker-centos7)'s installation script can be found in its own repository)
 * (_pt\_configuration_ is used for the machine where the base PT installation is prepared. Therefore, it can be destroyed afterwards)

![PTAnywhere installation diagram with Ansible groups](https://raw.githubusercontent.com/wiki/PTAnywhere/ptAnywhere-installation/typical_installation_ansible.png)

Copy _vars.secret.yml.edit_ file to  __vars.secret.yml__ and edit it following the instructions detailed in the file.

You might also want to customize the values of the following __variables__:
 * _Proxies_ can be set in a new role and assign machines to that group in the inventory file. To see a working example, check _group\_vars/kmi\_proxied_ and _group\_vars/kmi\_dmz_ and the _kmi-staging_ inventory file.
 * _remote\_group_ in _group\_vars/local_. By default, it has the same name as the remote user. It can be overridden by setting a _custom\_remote\_group_ variable in the inventory file. To see an example, check the _kmi-staging_ file.
 * _installation\_file_ in _group\_vars/pt\_installation_. This is the compressed folder of the base _Packet Tracer_ installation. For more information, check [this page](https://github.com/PTAnywhere/ptAnywhere-installation/wiki/Preparing-the-PT-installation).

# Typical usage

Go to this project's root directory and simply type:

    ansible-playbook -vvvv -u [remote-user] -i machine --ask-become-pass main.yml

You can also use any of the other _entry points_ described in the next section.
For example, to install only the web server run:

    ansible-playbook (...) webservers.yml


# Other entry points

The Ansible script has the following __entry points__:
 * _main.yml_ installs of all the components of _PTAnywhere_. In other words, it includes the following _subentry points_:
  * _webservers.yml_ installs and configures a [Tomcat 7](http://tomcat.apache.org/) server.
  * _schedulers.yml_ installs and configures a [Redis](http://redis.io/) server.
  * _ptinstances.yml_ installs and configures [Docker](https://www.docker.com), the Docker container with _Packet Tracer_ and the [internal HTTP API](https://github.com/PTAnywhere/pt-instances-management) which manages these containers in Docker.
 * _pt\_only.yml_ installs _Packet Tracer_ and configures a graphic access to it through VNC. For more information please check [the Preparing the PT installation section](Preparing-the-PT-installation).
  * _pt\_only\_backup.yml_ fetches the configuration files from the previous installation.


# Structure of the Ansible script

If you are planning to edit the script (or the [inventory file](http://docs.ansible.com/ansible/intro_inventory.html)), you should now that it is divided in the following __roles__:
 * _tomcat7_ installs and configures [Tomcat 7](https://tomcat.apache.org/index.html).
 * _redis_ installs and configures [Redis](http://redis.io/).
 * _docker_ installs and configures [Docker](https://www.docker.com/).
 * _packetTracer\_docker_ creates a _Docker_ image with _PT_, the [Xcfe Desktop](http://www.xfce.org/) and [VNC](http://www.tightvnc.com/) access.
 * _packetTracer\_docker\_xvfb_ creates a _Docker_ image with _PT_, [Xvfb](https://en.wikipedia.org/wiki/Xvfb) and [VNC](http://www.karlrunge.com/x11vnc/) access. Optionally, it can also install the _Xcfe Desktop_.
 * _pt\_instance\_manager_ creates a Docker container with a _Packet Tracer_ installation inside and installs the [HTTP API](https://github.com/PTAnywhere/pt-instances-management) to manage it.
 * _pt\_configurator_ configures a standalone _Packet Tracer_ installation (with VNC access).
 * _pt\_configurator\_backup_ fetches the PT configuration files.
 * _proxy_ configures the HTTP, HTTPS and FTP proxies in the environment.