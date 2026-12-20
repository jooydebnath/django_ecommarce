# Django E-commerce (Demo)

An e-commerce store demo built with Django — project `ecommerce` with a `store` app for products/storefront pages, templates, and static assets.

## Tech

Python · Django (via Pipenv) · SQLite · HTML templates + static files

## Run locally

```bash
pipenv install
pipenv shell

python manage.py migrate
python manage.py runserver      # http://127.0.0.1:8000/
```

Optional: `python manage.py createsuperuser` for `/admin/`, and `python manage.py collectstatic` before deploying static files.

## Project structure

```
ecommerce/   Project settings and root URLs
store/       Store app (products/storefront)
static/      Static assets
db.sqlite3   Local SQLite database
manage.py    Django CLI entrypoint
```

## License

Personal project — all rights reserved.
