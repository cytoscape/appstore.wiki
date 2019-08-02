### Adding fields to the Resource Well
The Resource Well is located in the lower right of each app page and contains a set of icon-link entries. Here is how you would add a new one:

1. Create new field corresponding to the new feature, in the app model and update the database through django-migrations.
2. In the `app_page.html` template, create a new section for badge, with source added for the png file in `static/app` folder and tooltip indicating purpose of the badge. Also link the badge with necessary links.
3. Add the link to the new resource in the `Resources` Section and add proper icon (we used awesome font icon) for the same.
4. In order to enable the new field to be edited and saved in the database, create new edit fields in the javascript file corresponding to the app_page_edit( `static/apps/js/`) . 
5. Also create corresponding make field save action in `SaveActionsToAjax` variable.
6. Add the new field in `app_page_edit.html` in the resources section along with its new icon.
