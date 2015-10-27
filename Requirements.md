This project contains an [Ansible](http://www.ansible.com) script to provision machines with the different components of _PTAnywhere_.

# Control machine
You will run this script from the __control machine__, which must to have:

 * [Ansible installed](http://www.ansible.com). I have used the version 1.9.0.1.
 * A directory containing files to create the _Packet Tracer_ installation you want to replicate. Learn how to create and configure this files [here](Preparing-the-PT-installation).
 * SSH access to the machines to be provisioned. The control machine needs to access the machine (or machines) where the different components will be installed and to this end it needs to have SSH access.
   * [Generate public and private keys](https://help.ubuntu.com/community/SSH/OpenSSH/Keys) in the control machine.
   * Copy the public key to the provisioned machine(s).  `ssh-copy-id -i rsa-key.pub user@hostname.example.com`
   * Tell Ansible where the private key is located through the _--private-key_ parameter.

# Provisioned machines
The machines where the different _PTAnywhere_ components will be installed must:
 * Be [RHEL 7](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/7.0_Release_Notes/)  or any compatible Linux distribution (e.g., [CentOS 7](https://www.centos.org/)). PTAnywhere can be easily installed in any Linux distribution. However, our servers run _RHEL 7_ so the Ansible script is prepared and tested for this distribution. Feel free to contribute adapting the script to other distributions.
 * Grant SSH access to the control machine (described in the _Control machine_ section).
 * [TODO] Minimum requirements.

# PT configuration machine
The machine where the base Packet Tracer installation can be configured ([click here](Preparing-the-PT-installation) for more information) must:
 * Be _RHEL 7_ or any compatible Linux distribution (e.g., _CentOS 7_).

# Vagrant
If you decide to use the [Vagrant script](https://www.vagrantup.com/), you should know that I have used the version 1.7.2.