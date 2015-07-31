A _PTAnywhere_ installation looks like the following image shows.

![PTAnywhere installation diagram](https://raw.githubusercontent.com/wiki/PTAnywhere/ptAnywhere-installation/typical_installation.png)

There is a web server where the _PTAnywhere_ application is deployed.
The application uses a database to handle students' sessions.
It also relies on one or more _PT managers_ to handle Packet Tracer instances.
Each manager can handle several concurrent instances.
Optionally, the webapp can also record interaction details in a Learning Record Store (LRS).