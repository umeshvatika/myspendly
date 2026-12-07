# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

Windows PowerShell, using the project venv:

```powershell
.\venv\Scripts\python.exe -m pip install -r requirements.txt
.\venv\Scripts\python.exe app.py                  # dev server, debug mode, http://127.0.0.1:5001
.\venv\Scripts\python.exe -m pytest               # all tests
.\venv\Scripts\python.exe -m pytest path\to\test_file.py::test_name   # single test
```

`pytest` and `pytest-flask` are installed, but no tests exist yet. No linter or build step is configured.

## Architecture

Spendly is a server-rendered Flask + Jinja2 expense tracker (currency is ₹), built as a step-by-step teaching scaffold. Much of it is intentionally unimplemented; fill in a stub only when the task calls for that step.

- `app.py` holds every route. The placeholder routes (logout, profile, expense add/edit/delete) return strings naming the course step that implements them.
- `database/db.py` is a comment-only stub (Step 1). Its intended contract: `get_db()` returns a SQLite connection with `row_factory` and foreign keys enabled, `init_db()` creates tables with `CREATE TABLE IF NOT EXISTS`, and `seed_db()` inserts sample data. The database file `expense_tracker.db` is gitignored.
- `login.html` and `register.html` already POST to `/login` and `/register` and render an `error` variable, but those routes only accept GET, so submitting currently returns 405.

## Frontend conventions

- Pages extend `templates/base.html`, which owns the navbar and footer. Link with `url_for`.
- Vanilla JavaScript only, no libraries or frameworks. Shared code goes in `static/js/main.js`; page-specific scripts go in `{% block scripts %}` (see the video modal in `landing.html`).
- All styles are in `static/css/style.css`, divided into commented sections. Use the `:root` custom properties for colors, fonts and radii. The `@media` rules sit in a "Responsive" section partway through the file, before the legal-page and modal styles.
- `.btn-primary`, `.btn-ghost` and `.hero-badge` are shared across pages. Scope hero-only changes (as `.hero-actions .btn-primary` does).
