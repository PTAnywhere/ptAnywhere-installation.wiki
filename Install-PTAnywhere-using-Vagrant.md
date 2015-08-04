The Ansible playbook can be used to install _PTAnywhere_ in Linux machines with SSH access.

However, this project also provides a script to create one or multiple local virtual machine/s where we can install it (together with a [web server](http://tomcat.apache.org/) and a [Redis server](http://redis.io/)).

The script uses [VirtualBox](https://www.virtualbox.org/), but you can modify it to use other [VM provider](http://docs.vagrantup.com/v2/providers/index.html).


# Structure of the Vagrant script

The base configuration file can be found in _vagrant/one\_machine.rb_.
This file defines a unique machine called _ptanywhere_.
This machine is able to:
<ol type="a">
  <li>serve the <a href="https://github.com/PTAnywhere/ptAnywhere">PTAnywhere</a> application and</li>
  <li><a href="https://github.com/gomezgoiri/pt-instances-management">manage PT instances</a> using Docker.</li>
</ol>


# Usage

To create this VM:
 1. Install [Vagrant](https://www.vagrantup.com/) in the host.
 2. Go to this project's root directory and type ```vagrant up```. <br />
    This command creates the machines defined in the configuration file and an Ansible inventory file equivalent to the _machine_ file (see _.vagrant/provisioners/ansible/inventory_).
 3. The script will fail at the Docker container creation.
    The easiest way to solve this is by running the provisioning script again using: ```vagrant provision``` 

Once you have completed these steps, you will be able to:
 * Deploy [PTAnywhere](https://github.com/PTAnywhere/ptAnywhere) on port 8080.
 * Access and manage new instances using the web application on port 80.


# Other installations

You can find additional configuration files for creating different installations in the _vagrant_ directory:

 * _vagrant/two\_machines.rb_: this file defines a web server called _websvr_ where the [PTAnywhere](https://github.com/PTAnywhere/ptAnywhere) app should be deployed and a support machine called _node1_ which will have an [HTTP API to manage PT instances](https://github.com/gomezgoiri/pt-instances-management) using Docker.
   To create more support machines edit the configuration file on _NOTE 1_.
 * _vagrant/only\_packetTracer.rb_: this is a special configuration which creates a VM with PacketTracer installed and VNC enabled to graphically access to the machine.
   For more information please check [the Preparing the PT installation section](Preparing-the-PT-installation).


To create any of these installations run:

    MACHINES='./vagrant/[filename].rb' vagrant up