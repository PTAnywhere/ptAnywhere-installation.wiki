# Structure of the Ansible script

The Ansible script has the following __entry points__:
 * main.yml. It installs of all the components of _PTAnywhere_. In other words, it includes the following _subentry points_:
  * webservers.yml. It installs and configures a [Tomcat 7](http://tomcat.apache.org/) server.
  * schedulers.yml. It installs and configures a [Redis](http://redis.io/) server.
  * ptinstances.yml. It installs and configures [Docker](https://www.docker.com), the Docker container with _Packet Tracer_ and the [internal HTTP API](https://github.com/PTAnywhere/pt-instances-management) which manages these containers in Docker.
 * pt_only.yml. It installs _Packet Tracer_ and configures a graphic access to it through VNC. For more information please check [the Preparing the PT installation section](Preparing-the-PT-installation).
  * pt_only_backup.yml. It fetches the configuration files from the previous installation.

The Ansible script is structured in the following _roles_:
[Entry points]
[Roles description]


# Typical usage

Edit the inventory file called __machine__ to specify your machine(s) details.

Go to this project's root directory and simply type:

    ansible-playbook -vvvv -u [remote-user] -l 'local' -i machine --private-key [private-key-location] ptinstances.yml

If everything goes smoothly, you will be able to connect to the port 5901 with a VNC client and see the PacketTracer instance running.

If you also want to install the web application server and its dependencies try:

    ansible-playbook -vvvv -u [remote-user] -l 'local' -i machine --private-key [private-key-location] main.yml


# Important installation variables

Describe how to pass different elements.