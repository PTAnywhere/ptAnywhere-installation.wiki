I cannot provide an already configured _Packet Tracer_ installation for intellectual property reasons.
However, you can [get PT here](https://www.netacad.com/about-networking-academy/packet-tracer) and follow the following instructions to configure it.


# Create a base PT installation

To install PT on a Linux machine, you could [do it manually](https://www.youtube.com/watch?v=7A2rIcwl_co) or use the Ansible script in this project.

However, the easiest procedure is to create a VM which contains a PT installation (from now on the __installation VM__) using the following command:

    MACHINES='./vagrant/only_packetTracer.rb' vagrant up


__Before__ executing this command make sure that:

 * _vars.secret.yml_ exists and has a VNC password set by you.
 * _installation\_file_ inside the _group\_vars/pt\_backend_ file points to a _tar.gz_ file with the base PacketTracer installation. For example, the one you have downloaded from the official site.
 * _pt\_configuration\_file_ inside the _group\_vars/pt\_backend_ file is set to _False_. Alternatively you can add the path to a previous PacketTracer configuration file.
 * The folder _/tmp/backup_ exists. You could also change the folder to be synced in _vagrant/only\_packetTracer.rb_.


# Configure PT

Access the machine where PT is installed and run PT for the first time.
If you have created the _installation VM_ as suggested, simply start a VNC session on _vnc://192.168.35.2:5901_.

Once you have started PT, configure the following options:
 * Configure IPC
   * Go to Extensions > IPC > Options...
   * Listen Port Number: 39000.
   * Always Listen On Start: checked.
 * Save the options
   * Go to Options > Preferences > Administrative (tab) > Write Options To PT Installed Folder
   * Press the "Write" button.


# Back up the configuration files

If you are creating the base installation using the _installation VM_ as suggested, run the following command.
It will create a folder with the desired files in the _/tmp/backup_ directory.

    MACHINES='./vagrant/only_packetTracer.rb' BACKUP=true vagrant provision


Otherwise, manually back up the following files:

 * PT installation directory: ```cd {INSTALLATION_PATH}; tar -zcvf installation.tar.gz ./*```
 * PT configuration file: ```cd; cp .packettracer packettracer.conf```
   * Note that this is a hidden file in the home directory of the user who run PT.

__Note__: You could also only copy PT's installation and run it for the first time in each newly provisioned VM or container.
However, this will require your intervention for each machine (you will need to close an emerging dialog which appears the first time you run PT).
To ensure that PT starts automatically without human intervention (i.e., that no dialogs are shown in PT), we need to be sure to also copy the last two listed files.


# Tell Ansible where these files are

For this, you need to customize _group\_vars/pt\_backend_ 

 * _installation\_file_ should point to _installation.tar.gz_.
 * _pt\_configuration\_file_ should point to _packettracer.conf_.