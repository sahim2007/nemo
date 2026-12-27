# Nemo

Campus lost-and-found web app built with Flask and SQLite.

## Features
- Browse lost and found items on the main feed with a returned-item counter.
- Search and filter items by keyword, type, and category.
- Submit reports via **I lost something** and **I found something** flows.
- View item details and manage entries using secret codes / admin settings.

## Setup (Local)
1. Create and activate a virtual environment (`.venv`) and install dependencies from `requirements.txt`.
2. Copy `.env.example` to `.env` and fill in the required settings.
3. Initialize the SQLite database with `python setup_db.py --sample`.
4. Start the app with `python run.py` and open the local URL shown in the terminal.

## Settings
Configured in `.env` (see `.env.example` for keys such as `SECRET_KEY`, `ADMIN_PIN`, `PORT`, and `HIDE_AFTER_DAYS`).

## Project Structure
- `run.py` — entry point that checks config/database and starts the Flask server.
- `setup_db.py` — creates the SQLite database and optional sample records.
- `app/` — Flask routes, database helpers, and HTML templates.
- `screenshots/` — UI screenshots captured during local testing.

## Screenshots
- **Home / Lost & Found feed:** ![Nemo home feed](home.png)
- **Report form:** ![Nemo report form](report.png)
- **Item detail view:** ![Nemo item detail](item-detail.png)
