SPICE GARDEN DJANGO PAGE PATCH

This ZIP keeps your existing project/app folder names and page filenames. Extract it into:
D:\FWD\restweb\maharani
Allow it to merge/overwrite the matching files.

It includes:
- maharani/urls.py: routes for home, menu, administration, and contact
- restapp/views.py: views that render each page
- restapp/templates/restapp/: home.html, menu.html, admin_page.html, contact.html
- SETTINGS-CHANGE.txt: one setting needed for Django to discover the app templates

After copying, add "restapp.apps.RestappConfig" to INSTALLED_APPS in maharani/settings.py. APP_DIRS is already True in your project.

Then run from D:\FWD\restweb\maharani:
    py manage.py check
    py manage.py runserver

Open these pages:
    http://127.0.0.1:8000/
    http://127.0.0.1:8000/menu/
    http://127.0.0.1:8000/administration/
    http://127.0.0.1:8000/contact/

The contact page is a demo: it validates required fields and displays a note, but does not save or email messages.
