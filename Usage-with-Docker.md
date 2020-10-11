# Install Docker
To be able to use Docker in your system, you need to have installed Docker-engine. 

# Running Annif in Docker container on digitalocean server
This example uses digitalocean one click app details can be found [DigitalOcean Marketplace 1-Click App](https://marketplace.digitalocean.com/apps/docker)

Login into your control panel / create droplet / marketplace find Docker Version 19.03.12OS Ubuntu 20.04
![](https://res.infoq.com/news/2019/03/digitalocean-partner-marketplace/en/resources/1Marketplace%20Apps-1552130755200.png)

"Installation" is very easy: The following command will download the Docker image for Annif from quay.io registry (if the image does not yet exist locally) and start the Bash shell in a container:

docker run -it quay.io/natlibfi/annif bash

In the shell it is possible to run Annif Commands see [Running Annif in Docker container national library wiki ](https://github.com/NatLibFi/Annif/wiki/Usage-with-Docker#running-annif-in-docker-container)

However, the Annif image itself does not contain any vocabulary or training data. A directory containing these can be bind mounted from the host file system to the container using the syntax 
docker run -v /absolute_path/on/host:/path/in/container 

With the bind-mount and user-setting options the command to run bash in a container with Annif looks like this:

docker run \
    -v ~/annif-projects:/annif-projects \
    -u $(id -u):$(id -g) \
    -it quay.io/natlibfi/annif bash

Here the annif-projects/ directory is assumed to exist in home directory on host (and it is mounted with the same name on the root of the container filesystem). From here on the post-installation steps for using Annif in Getting Started can be followed.

# Next a VM with ubuntu desktop in digital ocean
followed the following instructions [How can i create a VM with ubuntu desktop in digital ocean?](https://www.digitalocean.com/community/questions/how-can-i-create-a-vm-with-ubuntu-desktop-in-digital-ocean) this was very helpful then I could use the desktop tools. 

See also tutorial on [2.1. VirtualBox install ](https://www.youtube.com/watch?v=l1rtJ6AO0P0&list=PLa9kvrI3VLf5K-bjvVDaIWMi5CACGjPUM&index=2) 
which demonstrates using the desktop to create files using the editor. 
![](https://github.com/NatLibFi/Annif-tutorial/raw/master/img/annif-install-docker-slides-1.png)

## Remote desktop to login to server to create projects.cfg
Windows 10, used remote desktop connection and completed filled in ip and password.

Specifically, the template configuration file projects.cfg.dist can be placed to ~/annif-projects/ in the host system with the name projects.cfg along the vocabulary and training data (e.g. Annif-corpora).

Note that any data should not be stored in other locations in the container but in the mounted directory, as after the container has stopped, it is not convenient to gain access to the data again.

If the web UI started by annif run is used from within the container, also the option --network="host" needs to be included in the docker run command.

# Verify that you can run Annif

Once you have installed Annif and have opened a command line terminal window, check that Annif runs using the command:

annif
If you get a usage message, congratulations - you're up and running!