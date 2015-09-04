## Introduction
This is a system administrator's guide to deploy new App Store instance as a collection of Docker containers.

## System Requirements

* Docker 1.8+
* Docker-Compose 1.4+
* Docker-Machine 0.4+

You can install all of these requirements by using Docker Toolbox:

* [Docker Tookbox](https://www.docker.com/toolbox)

## Prepare Configuration Data Files
This repository contains all source code and setting files ___except___ some credentials.  You must get the files from consortium members.  They are:

* /conf/apikeys.py
* /conf/dbs.py
* /conf/emails.py
* /conf/geoip.py
* /conf/mvn.py
* /conf/paths.py
* /maven-app-repo-settings.xml


## Prepare Deployment Target

## Building

```
git clone git@github.com:cytoscape/appstore.git
cd appstore
docker-compose build
```
## Deployment

### Local

### AWS

### GCP