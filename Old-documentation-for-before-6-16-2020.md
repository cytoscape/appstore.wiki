# Development (Pre 6-16-20)

This section contains the old **Development** wiki page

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

## How requests are handled

```
         ||             |                               |                    |                    |            ||
Request=>|| ==Apache==> | == sites-enabled/appstore ==> | == django.wsgi ==> | == settings.py ==> | == urls.py ||
         ||             |                               |                    |                    |            ||
```

 1. An HTTP request is made to the Apache server.
 1. Apache looks in ```/etc/apache2/sites-enabled``` to see how to handle the request. The ```appstore``` configuration file is set to handle requests made to ```http://apps.cytoscape.org```.
 1. ```appstore``` tells Apache to use mod_wsgi. mod_wsgi runs a Python interpreter within Apache. ```appstore``` tells mod_wsgi to start Python with ```/var/www/CyAppStore/django.wsgi```.
 1. ```django.wsgi``` starts the Django library. It also tells Django the location of ```settings.py```, which Django needs to start the site.
 1. ```settings.py``` contains the location of ```urls.py``` (defined in the ```ROOT_URLCONF``` variable), which is a list of URLs (in the form of regular expressions) and the Python functions that handle them.
 1. ```urls.py``` in the top directory of the App Store merely imports additional URLs from each Django app. It dispatches the request to the appropriate function that is designated to handle requests for a given URL. Functions are defined in the ```views.py``` file in each Django app.
 1. The handler function returns with a processed HTML page.

## Adding fields to the Resource Well
The Resource Well is located in the lower right of each app page and contains a set of icon-link entries. Here is how you would add a new one:

1. Create new field corresponding to the new feature, in the app model and update the database through django-migrations.
2. In the `app_page.html` template, create a new section for badge, with source added for the png file in `static/app` folder and tooltip indicating purpose of the badge. Also link the badge with necessary links.
3. Add the link to the new resource in the `Resources` Section and add proper icon (we used awesome font icon) for the same.
4. In order to enable the new field to be edited and saved in the database, create new edit fields in the javascript file corresponding to the app_page_edit( `static/apps/js/`) . 
5. Also create corresponding make field save action in `SaveActionsToAjax` variable.
6. Add the new field in `app_page_edit.html` in the resources section along with its new icon.

## Debugging

1. __/etc/apache2/sites-enabled/appstore__

  This file tells Apache and mod_wsgi where to find the site. The most important line is this:
  
    ```
WSGIScriptAlias / /var/www/CyAppStore/django.wsgi
```

    This tells Apache and mod_wsgi where to locate the site code. Make sure the path to ```django.wsgi``` is correct.

1. __/var/www/CyAppStore/django.wsgi__

    This file invokes Django's WSGI handler. It needs to correctly reference ```settings.py``` to start the site. Make sure these two lines are correct:
  
    ```
SITE_PARENT_DIR = '/var/www'
SITE_DIR = filejoin(SITE_PARENT_DIR, 'CyAppStore')
```

    To check if these variables are being defined correctly, you can launch a separate Python interpreter and enter these lines:

    ```
from os.path import join as filejoin
SITE_PARENT_DIR = '/var/www'
SITE_DIR = filejoin(SITE_PARENT_DIR, 'CyAppStore')
```

    Then check if the variables ```SITE_PARENT_DIR``` and ```SITE_DIR``` are correct.

1. __/var/www/CyAppStore/settings.py__

    This file is pretty complicated. But if you've checked everything at this point, here's some ways to pinpoint problems in ```settings.py```.
    a. If you're getting an HTTP 500 error, you can get the stack trace by turning on debug mode then reloading the page. Note that debug mode exposes sensitive information about the site to the public. Make sure to keep debug mode off as much as possible. Change to following line to ```True```:

    ```
DEBUG = False
```

    a. You can poke at the code by running a Python shell. Enter this command at the shell prompt in the same directory as ```settings.py```:

    ```
python manage.py shell
```

    You can check to see if the site's code is working correctly without having debug mode on. For example, to see if the list of all apps is working,  enter this into the Python interpreter:

    ```
from apps.models import App
App.objects.all()
```

   a. The SQL database settings are specified by the ```DATABASES``` variable:
   
    ```
DATABASES = {
        'default': deploy_database
}
```

   Make sure that ```'default'``` is pointing to te correct dictionary:

    ```
deploy_database = {
        'ENGINE':   'django.db.backends.mysql',
        'NAME':     ...
        'USER':     ...,
        'PASSWORD': ...
}
```

   a. If you're getting database errors, enter this command at the shell prompt in the same directory as ```settings.py```:

    ```
python manage.py dbshell
```
   If you're able to get a SQL prompt, that means Django can connect to the SQL database.

   a. If you make changes to a Python file but you're not seeing the changes taking effect, you may have to delete all the ```.pyc``` files. To do so, type this:
   
    ```
make svnclean
```

## Tips

 * You can reindex the text search engine with this command:
 ```
python3 manage.py rebuild_index
```

 * If you edit any Python files and need it to be refreshed by Apache, you will need to remove all pyc files:
 ```
make nopyc
```
## Debug
```
 * Once the website is deployed in production, turn off the debug option in `settings.py` by setting `DEBUG = false` 
```

# Setup Guide (Pre 6-16-2020)

This section contains the old **Setup Guide** wiki page


## Software Dependencies

The App Store requires the following software packages. If you're on a Mac, this can be installed with [Homebrew](http://mxcl.github.io/homebrew/). If you're on Linux, use your distribution's package manager.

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

To get a more detailed description of steps involved in Software Dependencies setup, click [here](https://docs.google.com/document/d/1cePnQPR7ogJ6syoki-ZLZxjeC8ldf6ExzLZ8l4YRcRU/edit).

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

[Click here for more information](Haystack)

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

## Notes from latest setup of staging instance on AWS:
 1. Install pip3: `sudo apt-get install python3-pip`
 1. Install apache2 using command: `sudo apt install apache2`
 1. Clone the repository into /var/www/CyAppStore/ with: `git clone https://github.com/cytoscape/appstore.git`
 1. Update firewall rules for apache2 using command: `sudo ufw allow 'Apache'`
 1. Grab latest backups of sql database and media directory. Note: media.tgz will be >10G and should be uncompressed in /var/www/CyAppStore with the command: `tar zxvf media.tgz` 
