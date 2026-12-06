SPICE GARDEN HTML PAGES

Files included
- home.html
- menu.html
- admin_page.html
- contact.html

Each page is self-contained with its own CSS. The contact page keeps Django template tags ({% csrf_token %} and {% if success %}) and should be placed in your Django templates folder. The links use the routes from your example; update them if your Django URL patterns use different paths.

The page photos load from Unsplash and require an internet connection.
