# Django + React Notes App

This repository contains a basic notes application with a Django REST API backend and a React (Vite) frontend. Authentication uses JSON Web Tokens (JWT). The README covers setup, running the project on Windows (cmd.exe), available API endpoints, and common troubleshooting steps.

## Project structure

- `backend/` — Django project and API (Django REST Framework, Simple JWT)
- `frontend/` — React application built with Vite
- `env/` — Python virtual environment


1. Backend setup

```cmd
cd backend
python -m venv env
env\Scripts\activate
pip install -r requirements.txt
python manage.py makemigrations
python manage.py migrate

```

Run the backend server:

```cmd
python manage.py runserver
```

2. Frontend setup 


npm install
npm run dev
```

The frontend uses an environment variable `VITE_API_URL` in `frontend/.env`. Example:

```
VITE_API_URL="http://localhost:8000"
```

Vite dev server typically runs on port 5173.

## Important API endpoints

- POST `/api/user/register/` — Create a new user (AllowAny)
- POST `/api/token/` — Obtain JWT access and refresh tokens (provide trailing slash `/api/token/`)
- GET/POST `/api/notes/` — List and create notes (Authenticated)
- DELETE `/api/notes/delete/<id>/` — Delete a note (Authenticated)

## Authentication

The backend uses `rest_framework_simplejwt`. After a successful login (`/api/token/`) you will get `access` and `refresh` tokens. Store the access token and send it in the `Authorization: Bearer <token>` header on subsequent requests. The frontend `api.js` helper already reads/stores tokens in `localStorage` and attaches the header.

## Common issues & troubleshooting

- 500 error on POST to `/api/token`: Often caused by missing trailing slash. Make sure frontend calls `/api/token/`.
- CORS errors: Confirm `corsheaders` is installed and configured in `backend/backend/settings.py`. Middleware order matters — `corsheaders.middleware.CorsMiddleware` should appear before `django.middleware.common.CommonMiddleware`. For development, `CORS_ALLOW_ALL_ORIGINS = True` can be enabled.
- 404 on delete endpoint: Ensure the frontend calls the correct path `/api/notes/delete/<id>/` which matches `backend/api/urls.py`.
- If you accidentally committed sensitive files (`env/`, `.env`, `db.sqlite3`), add them to `.gitignore` and remove them from the index with `git rm --cached <file>` then commit.

