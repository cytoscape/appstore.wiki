## Introduction
This is a site administrator's guide to deploy new Cytoscape App Store instance as a collection of [Docker](https://www.docker.com/) containers.

*Warning: This setup is likely stale, and is not supported.* Find the typical installation instructions [here](http://wiki.cytoscape.org/AppStore).

To stop and restart the Docker containers, skip to the [Maintenance](#maintenance) section below.

## Architecture

___Cytoscape App Store___ uses the following software stack:

* Apache 2 HTTP Server with [mod_wsgi](https://github.com/GrahamDumpleton/mod_wsgi)
* Django Python web framework
* MySQL
* GeoIP library

In this guide, you will learn how to deploy these software as a collection of containers __without writing lots of setting files!__.

### Containers
New App Store uses [Docker Compose](https://docs.docker.com/compose/) to define this multi-container application.  There are three containers for the App Store:

#### Container 1: Database for Django

* MySQL

This container uses official MySQL v5.6 image.  Database will be provided from the _data volume container_.

#### Container 2: Main Django App

* Django
* GeoIP
* Apache 2 with MOD_WSGI

The main application server.  Currently it uses Python 2.7.10 as the base image.

#### Container 3: Data Volume Container

* Data Container

This is only for data.  The following data will be provided from this image:

* /var/lib/mysql - MySQL database
* /var/www/CyAppStore/media - all JARs and images for the actual Cytoscape Apps

Initial data will be downloaded from Amazon S3.

## System Requirements

* Docker 1.8+
* Docker-Compose 1.4+
* Docker-Machine 0.4+ (Optional)

You can install all of these required software by using Docker Toolbox:

* [Docker Toolbox](https://www.docker.com/toolbox)

## Prepare Configuration Data Files

This repository contains all source code and setting files ___except___ some credentials.  If you are hosting the Cytoscape app content, you can get the files from consortium members. If you are setting up a new instance (without prior content), then you can use the templates provided in the /conf/ dir. These files are:

* /conf/apikeys.py
* /conf/dbs.py
* /conf/emails.py
* /conf/geoip.py
* /conf/mvn.py
* /conf/paths.py
* /maven-app-repo-settings.xml

And you also need to edit ```docker-compose.yml``` file to provide database user information.

## Step-by-step Guide to Run Docker Containers

### Common steps for all deployment targets
1. Install [Docker Toolbox](https://www.docker.com/toolbox) on your machine
1. Clone this repository and ```cd appstore```
1. Get all credentials from admins (Alex, Kei, or Barry)
1. Copy those files into the following locations:

    * /credentials - all _conf_ files
    * /maven-app-repo-settings.xml

1. Edit __docker_compose.yml__ using information in __credentials/dbs.py__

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
1. Write down your Docker host IP address and register it to Google API.  This is required because App store uses Google OAuth2 for user authentication. Ask Alex for more details.  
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
mysql -u root --password=DB_PASSWORD cyappstore < dump-latest.sql
```

1. Create initial index

    ```
docker exec -it appstore_appstore_1 make index
```

Now the App Store is ready.  Type the IP address of your Docker host on your browser to start using new App Store.


## Go Inside the Containers
If you need to check the status of the containers from inside, you can ssh to those:

1. SSH to the Docker host (e.g. apps-dev.cytoscape.org)
2. Execute Bash shell in the container: 
    * MySQL Server: ```docker exec -it appstore_mysql_1 /bin/bash```
    * Django Server: ```docker exec -it appstore_appstore_1 /bin/bash```

Do this only when it is necessary.  Usually, you don't have to go inside the containers after startup.

## Get Data from the Data Volume

 
## Automatic Backup and Re-Indexing

### Backup
Since new App Store is running on Docker containers, backup means copying data from the container to local file system and store it in safe place.  Here is how:

#### MySQL Database
You can run the following command to dump entire MySQL database into local file.

```
docker exec -t appstore_mysql_1 mysqldump -u root --password=PW cyappstore > appstore_backup.sql
```

Simply move __appstore_backup.sql__ file to other file server as a database backup.

#### Media Files
All of the data files, including app JAR files, screenshots, etc, are stored in ```/var/www/CyAppStore/media``` directory.  As of September 23 2015, the directory size is about 5GB.  Run the following command to create a compressed archive of the directory:

1. Make a backup directory on the Docker host
    ```
cd /data
mkdir backup
```

1. Create tar ball from the Data Volume Container
    ```
docker run --volumes-from appstore_data_1 -v /data/backup:/backup ubuntu tar cvf /backup/appstore_media.tar /var/www/CyAppStore/media
```

This command creates a tar ball undeer ```/data/backup``` directory.  Simply move this file to a safe place.


### Indexing
When someone submit a new app, it will be stored in the server and the details will be saved in the MySQL database.  However, it will not appear in the search result because indexing is a manual process.  To solve this issue, admin should setup a cron job to re-index apps.

1. Go into cron hourly directory
    ```
cd /etc/cron.hourly
```
1. Create job as a shell script
    ```
sudo vi appstore_reindex.sh
```

   ```
#!/bin/bash
docker exec -it appstore_appstore_1 make index
```

# Maintenance

## Reboot the application

To reboot the Docker host machine, you need to stop all containers safely:

```
cd /data/appstore
docker-compose stop
```

Now reboot the Docker host machine.  After restart, you need to restart the containers:


``` 
cd /data/appstore
docker-compose up -d
```

### Check the status of the application
After restart, you can check the status of the app with the following command:

```
docker-compose ps
```

If everything is normal, you can see the status like this:

```
       Name                  Command          State          Ports
-------------------------------------------------------------------------
appstore_appstore_1   ./run.sh                Up       0.0.0.0:80->80/tcp
appstore_data_1       true                    Exit 0
appstore_mysql_1      /entrypoint.sh mysqld   Up       3306/tcp
```
If you find appstore container's status is "Exit", you can type the following to try again:

```
docker-compose stop
docker-compose up -d
```

## Disaster Recovery

Current Cytoscape App Store instance running at UCSD Ideker Lab has backups of:

* MySQL Database - all details and metadata of the Apps
* _media_ directory - Actual files for the apps, such as screenshots, Jar file, etc.

Both of the data files are stored in external backup server as gzipped tarballs. As long as these files are safe, we can rebuild the whole new app store instance by following these steps.

### Rebuild new instance from backup files
(TBD)

### Data Volumes
Although all applications (Django and MySQL) are running as Docker containers, the following data files are saved in _data volumes_

### Log Files

  