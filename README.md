# Registration (Django)

Small Django app for demonstrating a registration flow and basic pages.

## Features
- Django 5 app with simple templates and static CSS
- Uses SQLite (`db.sqlite3`) by default

## Prerequisites
- Python 3.8+ (tested on 3.13)
- Git (optional)

## Quick start (Windows)

1. Create and activate a virtual environment

```powershell
python -m venv venv
venv\Scripts\Activate.ps1  # PowerShell
```

2. Install dependencies

```powershell
pip install -r requirements.txt
```

3. Apply migrations

```powershell
python manage.py migrate
```

4. Run the development server

```powershell
python manage.py runserver
```

Open http://127.0.0.1:8000/ in your browser.

## Project layout

- `manage.py` — Django CLI entrypoint
- `registration/` — Django project settings and WSGI/ASGI
- `app1/` — main app (models, views, templates usage)
- `templates/` — HTML templates used by the app
- `static/` — static assets (e.g., `style.css`)
- `db.sqlite3` — default SQLite database file

## Tests

Run tests with:

```powershell
python manage.py test
```

## Notes
- If you see "Couldn't import Django", ensure your virtual environment is activated and dependencies are installed.
- To change the host/port use: `python manage.py runserver 0.0.0.0:8000`

## Contributing
Feel free to open issues or submit pull requests.
