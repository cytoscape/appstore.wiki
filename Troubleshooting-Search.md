## How it works
Haystack is a search API for django-based websites, which allow users to use different search backend as per their choice. Appstore uses haystack as its search engine with whoosh (purely python based) backend. 
- Haystack is installed like any other django app, in the `settings.py` of the main django project folder.
- `HAYSTACK_CONNECTIONS` need to be specified in `settings.py` of the same django main folder. This directs the haytack to use a particular backend search engine.
- A `PATH` paramater also needs to be specified in the same script to direct where the index file created by haystack will be stored for later access while search.

### Working
- A python script is created to create the index of desired fields from the model of desired django app in the project.
-

## What can go wrong