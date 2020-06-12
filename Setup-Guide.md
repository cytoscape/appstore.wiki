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