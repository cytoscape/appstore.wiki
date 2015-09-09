## Introduction
This is a system administrator's guide to deploy new App Store instance as a collection of Docker containers.

### Architecture

Cytoscape App Store uses following software stack:

* Apache 2 HTTP Server
* Django Python web framework
* MySQL
* GeoIP library

In this guide, you will learn how to deploy these software as a collection of containers.

#### Container 1
* MySQL

#### Container 2
* Django
* GeoIP
* Apache 2 with MOD_WSGI

#### Container 3

* Data Container

## System Requirements

* Docker 1.8+
* Docker-Compose 1.4+
* Docker-Machine 0.4+

You can install all of these required software by using Docker Toolbox:

* [Docker Toolbox](https://www.docker.com/toolbox)

## Prepare Configuration Data Files
This repository contains all source code and setting files ___except___ some credentials.  You must get the files from consortium members.  They are:

* /conf/apikeys.py
* /conf/dbs.py
* /conf/emails.py
* /conf/geoip.py
* /conf/mvn.py
* /conf/paths.py
* /maven-app-repo-settings.xml


## Step-by-step Guide to Run Docker Containers

### 1. Clone repository
To build the images with proper credentials, you need to clone this repository and edit some files.

```
git clone 
```

### Prepare Deployment Target

## Building

```
git clone git@github.com:cytoscape/appstore.git
cd appstore
docker-compose build
```
## Deployment

### Common steps for all deployment targets
1. Install [Docker Toolbox](https://www.docker.com/toolbox) on your machine
1. Clone this repository and ```cd appstore```
1. Get all credentials from admins (Alex, Kei, or Barry)

### Platform Dependent Instruction
This protocol uses _Docker Machine_ for all target platforms.  Please read [official document](https://docs.docker.com/machine/) to understand how Docker Machine works.

#### Local VM (Virtual Box, standard VM installed by Docker Toolbox)
1. Run the following command on your local machine:

    ```
docker-machine create -d virtualbox dev
eval "$(docker-machine env dev)"
```

1. Type ```docker info``` and make sure your Docker host is actually working.

#### Amazon Web Service (AWS)
1. Create EC2 instance using ___Docker Machine___.  Edit and use *aws_create.sh* script if necessary.
    * -i: instance name (e.g. _m3.large_)
    * -p: spot instance bid price
    You need to understand how the AWS works to edit this script.

#### Google Computing Platform
(TBD)

### Initialize the App Store
1. Run ```docker-compose build```  This builds new containers and fetch initial data into your Docker host.  This takes a while...
1. Run ```docker-compose -d up``` to start the containers in the background.
1. SSH to the container: 

    ```
docker exec -it appstore_mysql_1 /bin/bash
```

    where _appstore_mysql_1_ is the container name of MySQL DB.
1. Run the following commands to load database into the App Store:

    ```
cd /var/lib/mysql
mysql -u root --password=DB_PASSWORD cyappstore < dump.sql
```

1. Create initial index

    ```
docker exec -it appstore_appstore_1 /bin/bash
```

    then

    ```
cd /var/www/CyAppStore
make index
```

Now the App Store is ready.  Type the IP address of your Docker host on your browser to start using new App Store.