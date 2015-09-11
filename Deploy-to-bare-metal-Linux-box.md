## Introduction
This is a quick start guide to deploy App Store to bare-metal Linux box (or standard Linux VM).

## Quick Start Guide for Ubuntu 14.04
Docker downloads several large images from hub.  Make sure the machine has enough disk space.  I recommend to use a machine with at least 40GB of free space. 

### Install latest version of Docker Engine
1. login to the server
1. ```sudo apt-get update```
1. ```sudo apt-get install wget git```
1. Follow [this guide](https://docs.docker.com/installation/ubuntulinux/)
1. Test installation: ```sudo docker run hello-world```

### Install Docker Compose
* Follow [this guide](https://docs.docker.com/compose/install/)

### Clone repository

* ```git clone https://github.com/cytoscape/appstore.wiki.git```

### Get credentials

* Ask admin about this file.
* ```scp YOURID@YOURSERVER://path/to/credential/credentials.zip APP_STORE_HOME/```
* ```unzip credentials.zip```
* ```cp credentials/docker-compose.yml ./```

### Build images

* ```docker-compose build```
