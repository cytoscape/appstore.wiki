
* Download “pip3” for Python3 to facilitate easy installation of Python packages.
* 	Command to be used for the same : “sudo apt-get install python3-pip”
* Python3 location: /usr/bin/python3
* Install Django Version 1.8 using command: “pip3 install django==1.8”
* Django location: /home/jeff/.local/lib/python3.6/site-packages/django
* Cd into “/var/www/”
* Clone ‘wip’ branch of the repository using the command: “git clone -b wip --single-branch https://github.com/cytoscape/appstore/ CyAppStore”
* cd into CyAppStore and add logs dir: mkdir logs
* sudo chgrp -R www-data *
* sudo chgrp -R www-data .git*
* Install social-auth-app-django using pip3 install.
* Install zlib1g-dev using apt-get install. 
* Install Pillow using pip3 install Pillow.
* Install Xapian core and Xapian bindings as root following the instructions given on : https://xapian.org/docs/install.html after downloading Xapian -core and xapian -bindings from https://xapian.org/download (**Note**: Using Haystack instead. Documentation is not yet updated.)
* Setting up MySQL database server: install the required development packages for MySQL using “apt-get install python-dev libmysqlclient-dev”
* pip install MySQL-python (**Note**:MySQL-python does not support python3. we need to use python-mysqldb or mysqlclient instead)
* Install mod_wsgi for python 3  using command : sudo apt-get install python3-pip apache2 libapache2-mod-wsgi-py3
*  Added django.setup() in /var/www/CyAppStore/django.wsgi after declaring settings.
* Copy appstore.conf from another instance and update (if necessary):
* ServerName
* Django path for static/admin
* ...
# ** Connecting to MySQL**
* Copy conf/dbs-template.py to conf/dbs.py and update with correct password 
* Update necessary engine ,username , password and database name configs in conf/dbs.py
* Created a new database ‘testdb’ in mysql and created a user ‘testuser’ to access the database through django settings.
* Copied the database from live appstore sqldump file into the ‘testdb’.
* Migration error removed by implementing 'ALTER TABLE django_content_type DROP COLUMN name' in the database.

# ** For Geolite data download:**
* In the download/geolite directory, type make. This will download the needed !GeoLite data files. (!GeoLite maps IP addresses to geographical locations.)
* GeoIP installation. GCC error while pip3 installation removed using solution at: https://stackoverflow.com/questions/25963409/pip-geoip-installing-in-ubuntu-gcc-error
* Creating original configuration files in ‘conf’ folder:
* Copy  all the files with ‘-template.py’ end with their names after removing ‘-template’ part (dbs-template.py, apikeys-template.py, geoip-template.py, mvn-template.py, emails-template.py)
* Eg. ‘cp dbs-template.py dbs.py’
* cp maven-app-repo-settings-template.xml maven-app-repo-settings.xml in the CyAppStore home directory.
* Fill out all the fields in the copied files with the original website data (eg. keys,etc).

# ** Configuring Apache 2 **
* Set up virutal host for the appstore in the file `/etc/apache2/sites-available/000-default.conf`
