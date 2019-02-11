# App Store Code Structure

## Terminology

 * __Django app__: Django organizes websites into separate modules called apps. Each app has its own directory at the top level typically containing files like ```__init__.py```, ```model.py```, and ```views.py```.
 * __templates__: HTML files with placeholders, which Django processes by filling in Python code.
 * __static files__: general website files (images, Java Script, CSS) that are served as is without any processing from Django.
 * __media files__: general website files referenced by the database; they are served as is without any processing from Django.
 * __mod_wsgi__: Apache module that interfaces with Python.

## Explanation of important files

### Configuration Files

 * ```settings.py```: Django settings file for configuring things like the database, location of templates, static files, and so on.
 * ```urls.py```: the general URL layout of the entire site. Each URL entry in this file delegates URL paths to each Django app.
 * ```django.wsgi```: the configuration file used when the App Store is deployed to an Apache server using mod_wsgi.

### Django Apps

 * ```apps```: navigation of Cytoscape apps and app pages
 * ```users```: user login/logout
 * ```search```: free text searching
 * ```backend```: JSON representation of 3.0 apps; used by the App Manager in Cytoscape 3.0+
 * ```help```: about, contact us, getting started pages
 * ```submit_app```: Cytoscape 3.0 app submission pages and jar verification
 * ```download```: for downloading releases and tracks download stats for apps

### Other Directories

 * ```templates```: Templates used throughout the App Store.
 * ```static```: Each subdirectory has static files for a Django app. The ```common``` subdirectory has static files that belong to the entire site. When deploying the site to Apache, Apache should directly serve these files instead of through Django.
 * ```util```: small utility functions used throughout the site's code
 * ```dbmigration```: scripts that directly update SQL tables after changes had been made to database models; only needed when needing to migrate old versions of SQL database backups
 * ```conf```: individual configuration files

### Backup System

 * ```jeff@pinscher.ucsf.edu```: Current account and server hosting the App Store.
 * ```/home/jeff/backup_cyappstore```: Dir containing backup script and latest backup SQL and TGZ. 
 * ```backupdb.sh```: Backup script run by cron job, daily at 12:03am. The script performs a sqldump of the "cyappstore" database, then ```tar cfz```, then ```scp``` both files to ```jeff@pointer.ucsf.edu:/home/jeff/backup_cyappstore/```, where the last 2 weeks' worth of SQL and TGZ files are maintained by the ```prune_cyappstore``` script.


# Deployment Guide

## Software Dependencies

The App Store requires the following software packages. If you're on a Mac, this can be installed with [[http://mxcl.github.io/homebrew/|Homebrew]]. If you're on Linux, use your distribution's package manager.

Note that the versions specified here are not mandatory. They only indicate the version with which I've tested the App Store.

 * Python 3.6
 * Haystack 2.2
 * Whoosh 2.7.4
 * libjpeg 8d (used by PIL)
 * libpng 1.5.14 (also used by PIL)

The following Python packages are also required. Each can be installed with `pip install`. If you don't have `pip`, type: `easy_install pip`.

 * Django 1.8.5
 * MySQL-Python (aka MySQLdb; can be installed with Debian/Ubuntu's package manager; Django uses this to connect to the MySQL database)
 * PIL 1.1.7 (can be installed with Debian/Ubuntu's package manager; needed to scale icon and screenshot image files)
   * PIL __must__ be built the JPEG support. At the end of PIL's installation, you'll see a printout titled `PIL 1.1.7 SETUP SUMMARY`. This must list JPEG as supported.
 * django-social-auth 0.7.23 (aka social_auth; allows users to log in with their Google accounts)
 * IPython -- optional (can be installed with Debian/Ubuntu's package manager; very useful for debugging)


## Testing App Store Software Dependencies

Run the `test_dependencies.py` script like so:

```
python external_scripts/test_dependencies.py
```

Test the GeoIP library:

```
python manage.py test_geoip
```

___Note___: this script can only be run __after__ the Django project has been configured.

## Haystack

### How it works
Haystack is a search API for django-based websites, which allow users to use different search backend as per their choice. Appstore uses haystack as its search engine with whoosh (purely python based) backend. 
- Haystack is installed like any other django app, in the `settings.py` of the main django project folder.
- `HAYSTACK_CONNECTIONS` need to be specified in `settings.py` of the same django main folder. This directs the haytack to use a particular backend search engine.
- A `PATH` paramater also needs to be specified in the same script to direct where the index file created by haystack will be stored for later access while search.
- A url for search via haystack has to be added in `urls.py` of the main project.
 ```(r'^search/', include('haystack.urls')),```
- A python script is created to create the index of desired fields from the model of desired django app in the project.
- Command `python3 manage.py rebuild_index` from the base of the project creates the index in folder `whoosh_index` in the base directory.
- Indexes are saved in the search database in as per the template created in `templates/search/apps/app_text.txt`.
- Click [here](http://django-haystack.readthedocs.io/en/v2.4.1/tutorial.html#configuration) for the official documentation.

## Migration

If you want to move the App Store to another machine, here is what to do:

 1. Install the needed libraries on the new machine by following the instructions in the *App Store Software Dependencies* section above.

 1. Check out the App Store GitHub repository to the new machine: [[http://github.com/cytoscape/appstore]]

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
