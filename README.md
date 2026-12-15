# real_time_chat_project

## Environment setup

Set these environment variables before running the app (see `.env.example`):

- `DJANGO_SECRET_KEY` — generate a fresh secret, for example with
  `python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"`.
  Never commit a real secret. The previously committed secret remains in Git
  history and must be treated as compromised and rotated.
- `DJANGO_DEBUG` — `True` for local development only, otherwise `False`.
- `DJANGO_ALLOWED_HOSTS` — comma-separated hosts, for example `127.0.0.1,localhost`.

A fresh `db.sqlite3` is created by `python manage.py migrate`; the database
file is no longer tracked. Run tests with `python manage.py test` after
setting a local-only `DJANGO_SECRET_KEY`. The default channel layer is
in-memory, so Redis is required for multi-process production use.


A robust, production-oriented real-time chat application built with Django and Django Channels.

Features
- Real-time messaging using WebSockets (Django Channels)
- Asynchronous ASGI-compatible architecture
- Simple authentication and room-based chat
- Test suite and basic project structure for maintainability

Tech stack
- Python 3.10+
- Django
- Django Channels
- ASGI server (Daphne / Uvicorn)
- Redis (recommended for production channel layer)

Quick start (development)
1. Create and activate a virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Run migrations and create a superuser if needed:

```bash
python manage.py migrate
python manage.py createsuperuser
```

4. Start the development server (ASGI):

```bash
python manage.py runserver
# or using Daphne for a true ASGI server
daphne -b 0.0.0.0 -p 8000 config.asgi:application
```

Running tests

Run the full test suite with:

```bash
python manage.py test
```

Environment and production notes
- Use Redis as the Channels layer in production. Configure `CHANNEL_LAYERS` in `config/settings.py`.
- Set `DEBUG = False`, configure `ALLOWED_HOSTS`, and set a secure `SECRET_KEY` for production.
- Use `collectstatic` and serve static files with a proper web server or CDN:

```bash
python manage.py collectstatic
```

Deployment
- Use an ASGI server (Daphne or Uvicorn) behind a robust reverse proxy (NGINX).
- Configure HTTPS, monitoring, and a process supervisor (systemd, supervisor, or container orchestration).

Contributing
- Open issues and PRs are welcome. Follow existing code style and include tests for new features or fixes.

License
- See `LICENSE` (if present) or add a license to this repository.

Contact
- For questions about this codebase, open an issue or contact the repository owner.

--
Generated and curated by the project maintainers to provide a clear developer onboarding experience.
