# Script structure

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