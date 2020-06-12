## Software Dependencies

The App Store requires the following software packages:

 * Python 3.7
 * Django 2.2.12
 * Whoosh 2.7.4
 * python-geoip (not sure if these is needed anymore)
 * django-social-auth 0.7.28
 * social-auth-app-django 3.1.0
 * Pillow
 * gevent

**NOTE:** For exact requirements see `requirements.txt` file in this repo. Once python 3.7 is setup `pip install -r requirements.txt` will install all required packages




## Haystack

### How it works
Haystack is a search API for django-based websites, which allow users to use different search backend as per their choice. Appstore uses haystack as its search engine with whoosh (purely python based) backend. 
- Haystack is installed like any other django app, in the `settings.py` of the main django project folder.
- `HAYSTACK_CONNECTIONS` need to be specified in `settings.py` of the same django main folder. This directs the haytack to use a particular backend search engine.
- A `PATH` parameter also needs to be specified in the same script to direct where the index file created by haystack will be stored for later access while search.
- A url for search via haystack has to be added in `urls.py` of the main project.
 ```(r'^search/', include('haystack.urls')),```
- A python script is created to create the index of desired fields from the model of desired django app in the project.
- Command `python3 manage.py rebuild_index` from the base of the project creates the index in folder `whoosh_index` in the base directory.
- Indexes are saved in the search database in as per the template created in `templates/search/apps/app_text.txt`.
- Click [here](http://django-haystack.readthedocs.io/en/v2.8.1/tutorial.html#configuration) for the official documentation.

## Migration

If you want to move the App Store to another machine, here is what to do:

 1. Install [Miniconda](https://docs.conda.io/en/latest/miniconda.html) to `/opt/miniconda3` and set PATH so that python calls use that library

 1. Install mysqlclient via `conda install -y mysqlclient

 1. Check out the App Store GitHub repository to the new machine under `/var/www` directory: [[http://github.com/cytoscape/appstore]]
   
    ```Bash
    cd /var/www
    git clone http://github.com/cytoscape/appstore
    ```

 1. In the `conf` directory, make a copy of each `-template.py` file, removing the `-template.py` portion of the file name (e.g. `cp apikeys-template.py apikeys.py`). Open each template file and fill in the fields. Use the old machine's configuration if necessary. Do the same for `maven-app-repo-settings-template.xml` in the parent directory.

 1. In the `downloads/geolite` directory, type `make`. This will download the needed !GeoLite data files. (!GeoLite maps IP addresses to geographical locations.)

 1. Create the following daily cron jobs on the new machine:

    * Database backups described above in the subsection __Backup System__.
    * Free text search reindexing: the crob job should run `make index` in the App Store directory.

 1. Take a snapshot of the database using `mysqldump` then load it to the new machine's database:
    
    Run this on the old machine:

    ```
    mysqldump -u USER_NAME DB_NAME > CyAppStoreDbDump.sql
    ```

    Transfer CyAppStoreDbDump.sql from the old to new machine:


    Run this on the new machine:

    ```
    mysql -u USER_NAME DB_NAME < CyAppStoreDbDump.sql
    ```

 1. Create an entry in Apache's `sites-enabled` directory for the App Store. Use the old machine's entry if necessary.

 1. Restart Apache and run the test protocol that's described below.

## Notes from latest setup of staging instance on AWS:
 1. Install pip3: `sudo apt-get install python3-pip`
 1. Install apache2 using command: `sudo apt install apache2`
 1. Clone the repository into /var/www/CyAppStore/ with: `git clone https://github.com/cytoscape/appstore.git`
 1. Update firewall rules for apache2 using command: `sudo ufw allow 'Apache'`
 1. Grab latest backups of sql database and media directory. Note: media.tgz will be >10G and should be uncompressed in /var/www/CyAppStore with the command: `tar zxvf media.tgz` 