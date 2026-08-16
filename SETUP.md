# Django CRM — local setup

This repository contains [Django CRM](https://github.com/DjangoCRM/django-crm),
vendored from upstream commit `546b188`.

## Requirements

- **Python 3.12 or newer.** `requirements.txt` pins Django 6.0, which dropped
  support for Python 3.11 and below. This install was verified on Python 3.13.
- **MySQL client headers**, needed to build the pinned `mysqlclient` wheel.
  On Debian/Ubuntu:

  ```sh
  apt-get install -y pkg-config default-libmysqlclient-dev build-essential
  ```

  These are only required to *build* the package; the default database is SQLite.

## Install

```sh
python3.13 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python manage.py setupdata
```

`setupdata` runs the migrations, loads the initial fixtures (countries,
currencies, departments, industries — 557 objects), and creates a **superuser**
and a **sales manager** account. It prints the generated credentials once, so
save them at that point. The accounts live in `db.sqlite3`, which is
git-ignored, so each fresh clone generates its own.

## Run

```sh
.venv/bin/python manage.py runserver
```

| Site  | URL                              | Log in as     |
|-------|----------------------------------|---------------|
| CRM   | http://127.0.0.1:8000/en/123/       | sales manager |
| Admin | http://127.0.0.1:8000/en/456-admin/ | superuser     |

The bare host address (`http://127.0.0.1:8000/`) is not routed and will 404 by
design. The URL pattern is `<host>/<LANGUAGE_CODE>/<SECRET_CRM_PREFIX>`; change
`LANGUAGE_CODE`, `SECRET_CRM_PREFIX`, and `SECRET_ADMIN_PREFIX` in
`webcrm/settings.py`.

## Tests

```sh
.venv/bin/python manage.py test tests/ --noinput
```

342 tests, 4 skipped. On SQLite some tests occasionally fail with
`database table is locked` — this is SQLite's concurrency limit, not a code
fault, and it clears on re-run.

## Before real use

The checked-in `webcrm/settings.py` holds upstream development defaults. For
anything beyond local evaluation, change at minimum:

- `SECRET_KEY` — the committed value is public.
- `DEBUG = False`, and set `ALLOWED_HOSTS`.
- `DATABASES` — switch to MySQL or PostgreSQL; upstream warns SQLite is not
  suitable for regular CRM work.
- `EMAIL_HOST` / `EMAIL_HOST_USER` / `EMAIL_HOST_PASSWORD` and `ADMINS`, which
  are still `<specify host>` style placeholders.
- `SECRET_CRM_PREFIX` and `SECRET_ADMIN_PREFIX` — the defaults are public.

Full upstream guide: `docs/installation_and_configuration_guide.md`.
