I cannot provide an already configured _Packet Tracer_ installation for intellectual property reasons.
However, you can [get PT here](https://www.netacad.com/about-networking-academy/packet-tracer) and follow the following instructions to configure it.


# Create a base PT installation

To install PT on a Linux machine, you could [do it manually](https://www.youtube.com/watch?v=7A2rIcwl_co) or use the Ansible script in this project.

However, the easiest procedure is to create a VM which contains a PT installation (from now on the __installation VM__) using the following command:

    MACHINES='./vagrant/configuration.rb' vagrant up


__Before__ executing this command make sure that:

 * _vars.secret.yml_ exists and has a VNC password set by you.
 * _installation\_file_ inside the _group\_vars/pt\_backend_ file points to a _tar.gz_ file with the base PacketTracer installation. For example, the one you have downloaded from the official site.
  * _Warning_: Make sure that there is a folder called _installation_ containing the PT files in the root of the compressed _tar.gz_ file.
 * The folder _/tmp/backup_ exists. You could also change the folder to be synced in _vagrant/only\_packetTracer.rb_.


# Install PT

If you are not reusing a previous Packet Tracer installation folder (i.e., you are installing it for the first time), execute the following command and follow the instructions.

    /opt/pt $ bin/PacketTracer6


# Configure PT

Access the machine where PT is installed and run PT for the first time.
If you have created the _installation VM_ as suggested, simply start a VNC session on _vnc://192.168.35.2:5900_.

Once you have started PT, configure the following options:
 * Configure IPC
   * _Go to Extensions > IPC > Options..._
   * ~~Listen Port Number: 39000.~~ (you can now skip this step as the port number is specified later using the _--ipc-port_ parameter)
   * Allow Remote Applications: checked.
   * Always Listen On Start: checked.
 * ~~Configure Authentication~~ (you can skip this step as all the information is already defined by default in the configuration file)
   * _Go to Preferences > Publishers > Add..._ to add a trusted publisher so your _ExApp_ is opened automatically.
   * _Go to Extensions > IPC > Configure Apps..._
   * Select _PT Forge_ and in the _Settings_ label, mark it to start "On Demand".
   * Wait... what _PT Forge_ application are you talking about? [Click here](Allow-Java-library-talk-to-PT) for more information.
 * Save the options
   * Go to Options > Preferences > Administrative (tab) > Write Options To PT Installed Folder
   * Press the "Write" button.


# Back up the configuration files

If you are creating the base installation using the _installation VM_ as suggested, run the following command.
It will create a folder with the desired file in the _/tmp/backup_ directory.

    MACHINES='./vagrant/configuration.rb' BACKUP=true vagrant provision


Otherwise, manually create this file following steps:

 1. Create a backup folder (called _BACKUP\_PATH_ in the next steps).
 1. Copy the PT installation directory: ```cp -r {INSTALLATION_PATH}/* {BACKUP_PATH}/installation```
 1. Copy the user configuration directory: ```cp -r {HOME}/pt {BACKUP_PATH}/config```
  * Note that _pt_ corresponds with the name of the base folder of the PT installation (typically _/opt/pt_).
 1. Copy the  installation directory: ```cp -r {HOME}/.packettracer {BACKUP_PATH}/packettracer.conf```
   * Note that this is a hidden file in the home directory of the user who run PT.
 1. Compress the backup folder: ```cd {BACKUP_PATH}; tar -zcvf installation.tar.gz ./*```

__Note__: You could also only copy PT's installation and run it for the first time in each newly provisioned VM or container.
However, this will require your intervention for each machine (you will need to close an emerging dialog which appears the first time you run PT).
To ensure that PT starts automatically without human intervention (i.e., that no dialogs are shown in PT), we need to be sure to also copy the last two listed files.


# Tell Ansible where these files are

For this, you need to customize _group\_vars/pt\_backend_ and make sure that __installation\_file__ points to _installation.tar.gz_.