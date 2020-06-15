## How it works
The Cytoscape App Store uses [Haystack](https://django-haystack.readthedocs.io/en/master/) to provide indexed search functionality.

The index is updated daily via `/etc/cron.daily/cyappstore-reindex`, which runs `manage.py update_index`

## What can go wrong

- In case of missing fields in search (some category not being shown in the result) check the `search_indexes.py` in the django app folder of which the database fields are being used.
- Ensure that the search fields are well defined in the above file.
- In Templates folder inside `search/app_name/` make sure a template is defined for saving the search database indices.
- Ensure that `search_indexes.py` file has at least one `text` field.
- Rebuild index with `/opt/miniconda3/bin/python manage.py rebuild_index`

For more troubleshooting click [here](https://django-haystack.readthedocs.io/en/v2.8.1/toc.html)