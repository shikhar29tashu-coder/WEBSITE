# Secure WebApp

A Flask-based website with real user authentication, SQLite database storage, and deployment support.

## Features

- Signup and login flows with hashed passwords
- SQLite database for user records
- Protected dashboard and session-based auth
- JSON profile API at `/api/profile`
- Docker-ready deployment

## Local run

```bash
cd webapp
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
export FLASK_APP=app.py
export FLASK_ENV=development
flask run
```

Then open http://127.0.0.1:5000.

## Docker

```bash
cd webapp
docker build -t secure-webapp .
docker run -p 5000:5000 secure-webapp
```

## Deployment notes

- Set `FLASK_SECRET` in production
- The `Procfile` supports Heroku-style platforms
- For a managed container host, deploy using the provided `Dockerfile`
