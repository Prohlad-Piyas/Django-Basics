# Django Basics

A small Django starter project with a home page, an about page, and the built-in admin URL. It demonstrates how project settings, apps, URL routes, views, and templates work together.

## Run the project on Windows

Open PowerShell in this folder and run:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Open `http://127.0.0.1:8000/` for the home page, `http://127.0.0.1:8000/about/` for the about page, or `http://127.0.0.1:8000/admin/` for Django's admin login.

## How the code fits together

- `manage.py` starts Django management commands such as `runserver` and `migrate`.
- `django_basics/settings.py` configures the project, installed apps, middleware, templates, and SQLite development database.
- `django_basics/urls.py` connects the site URLs to the core app and Django admin.
- `core/urls.py` maps `/` and `/about/` to view functions.
- `core/views.py` prepares page data and asks Django to render a template.
- `core/templates/core/` contains the HTML pages. `base.html` is shared by the other templates.
- `requirements.txt` lists Django as the project dependency.

The home view passes a Python dictionary to its template as context. The template reads values with `{{ ... }}`, extends the shared page with `{% extends %}`, and creates links with `{% url ... %}`.

This is a local learning project. Before deploying a real site, replace the development secret key, turn off `DEBUG`, and configure allowed hosts and production settings.
