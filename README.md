# Kasikas

Kasikas is a Django web application for showcasing independent and Visayan cinema, streaming films, booking screening tickets, and managing creator submissions.

## Tech Stack

- **Backend:** Django 6.1.3 (`config/`, `accounts/`)
- **Database:** PostgreSQL (Supabase) with automatic SQLite fallback (`db.sqlite3`)
- **Configuration:** `python-dotenv`
- **PostgreSQL Driver:** `psycopg[binary]`

## Features

- **Public & Viewer:**
  - Browse films by category (Short Film, Student Thesis, Documentary, Feature) at `/browse/`
  - View film details, director notes, cast/crew, and screening schedules at `/films/<id>/`
  - Watch published films at `/films/<id>/watch/`
  - Book screening tickets at `/films/<id>/book/` and view booked tickets at `/my-tickets/`
  - User registration, login, and profile management (`/register/`, `/login/`, `/profile/`)
- **Indie Creator:**
  - Creator dashboard at `/creator/` to submit, edit (`/creator/films/<id>/edit/`), and toggle publish/draft status (`/creator/films/<id>/toggle-status/`)
- **Platform Admin:**
  - Platform admin dashboard at `/platform-admin/` and login at `/admin-login/`
  - Standard Django admin at `/admin/`

## Setup and Installation

1. **Create and activate a virtual environment:**

   ```bash
   python -m venv .venv
   # Windows
   .venv\Scripts\activate
   # macOS / Linux
   source .venv/bin/activate
   ```

2. **Install dependencies:**

   ```bash
   pip install -r requirements.txt
   ```

3. **Configure environment variables:**

   Copy `.env.example` to `.env` and set your Supabase PostgreSQL credentials:

   ```env
   DB_HOST=db.ucrdhnnxlkbuxrnzdsbd.supabase.co
   DB_PORT=5432
   DB_NAME=postgres
   DB_USER=postgres
   DB_PASSWORD=your_password_here
   ```

   If `DB_PASSWORD` is left blank or `.env` is omitted, Django automatically falls back to local SQLite (`db.sqlite3`).

4. **Run migrations and seed sample data:**

   ```bash
   python manage.py migrate
   python manage.py seed_films
   ```

5. **Start the development server:**

   ```bash
   python manage.py runserver
   ```

   Open `http://127.0.0.1:8000/` in your browser.

## Supabase Verification

To verify the Supabase PostgreSQL connection and check/sync database state:

```bash
python manage.py sync_supabase
```

## Project Structure

```text
kasikas/
├── accounts/                  # App models, views, URLs, and management commands
│   └── management/commands/   # seed_films.py, sync_supabase.py
├── config/                    # Django project settings and root URL routing
├── static/                    # Static assets
├── templates/                 # HTML templates
├── .env.example               # Environment variable template
├── manage.py                  # Django CLI entry point
└── requirements.txt           # Python dependencies
```
