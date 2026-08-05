# Blog Application — Flask Full-Stack

A blog with user accounts, authentication and posts, built to learn the Flask stack end to end:
ORM, migrations, session management, form validation and templating.

![Python](https://img.shields.io/badge/Python-3670A0?style=flat-square&logo=python&logoColor=ffdd54)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white)

---

## What it does

- **User accounts** — registration, login, logout, session handling via Flask-Login
- **Password security** — hashes only, never plaintext (`werkzeug.security`)
- **Posts** — create, edit and list, with a one-to-many relationship between users and posts
- **Schema migrations** — Alembic through Flask-Migrate, so model changes are versioned rather
  than applied by hand
- **Forms** — Flask-WTF with CSRF protection and server-side validation
- **Error pages** — custom 404 and 500 templates

## Stack

| Layer | Choice |
|---|---|
| Framework | Flask |
| ORM | SQLAlchemy, with an explicit naming convention for constraints |
| Database | SQLite (`instance/users.db`) |
| Migrations | Flask-Migrate / Alembic, `render_as_batch=True` for SQLite ALTER support |
| Auth | Flask-Login + `werkzeug.security` password hashing |
| Forms | Flask-WTF |
| Frontend | Jinja2 templates + Bootstrap |

The constraint naming convention and `render_as_batch` are there for a specific reason: SQLite
cannot `ALTER` most constraints, so without them Alembic migrations break the moment you change
a column. That is the kind of thing this project existed to run into.

## Running it

```bash
git clone https://github.com/mart-dore/FlaskAPP
cd FlaskAPP
python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install flask flask-sqlalchemy flask-migrate flask-login flask-wtf
```

Initialise the database:

```bash
flask db upgrade
```

Run it:

```bash
flask run
```

Then open `http://127.0.0.1:5000/`.

> ⚠️ **Before deploying anywhere public.** `SECRET_KEY` is currently hardcoded to a placeholder
> in `app.py`. It signs session cookies and CSRF tokens — read it from an environment variable
> before this leaves your machine.

## Project structure

```
├── app.py                  # Routes, models, login manager
├── webforms.py             # Flask-WTF form definitions
├── migrations/             # Alembic migration history
├── templates/              # Jinja2 templates (base, navbar, posts, auth, errors)
├── static/                 # CSS, JS, images
└── instance/users.db       # SQLite database
```

## Status

Working, and deliberately incomplete — this is a learning project, not a product.
Post deletion and the comment system are not implemented.

## Next steps

- Move `SECRET_KEY` and configuration out of the source into environment variables
- Finish CRUD: post deletion, with ownership checks
- Comments on posts
- A `requirements.txt`, so the dependency list stops living in this README

## License

MIT — see [LICENSE](LICENSE).
