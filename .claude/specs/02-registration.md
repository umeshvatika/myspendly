# Spec: Registration

## Overview
Make the existing registration form functional. `register.html` already POSTs name, email and password to `/register`, but the route only accepts GET, so submitting returns 405. This step adds the POST handler. It validates the input, hashes the password and inserts a new row into the `users` table created in Step 1. On success it redirects to the login page. Logging in and sessions are Step 3, so registration does not sign the user in.

## Depends on
- Step 1 — Database Setup (`users` table, `get_db()`).

## Routes
- `GET /register` — render the registration form (existing, unchanged) — public
- `POST /register` — validate the form, create the user, redirect to `/login` on success; re-render the form with an error on failure — public

## Database changes
No database changes. The `users` table already has `name`, `email` (UNIQUE), `password_hash` and `created_at`. The UNIQUE constraint on `email` is the final guard against duplicates.

## Templates
- **Create:** none
- **Modify:** `templates/register.html`
  - Re-fill the `name` and `email` inputs with the submitted values when the form is re-rendered with an error. Use `value="{{ name or '' }}"` and `value="{{ email or '' }}"`. Never re-fill the password.
  - Add `minlength="8"` to the password input to match its "Min. 8 characters" placeholder.

## Files to change
- `app.py` — import `request`, `redirect`, `url_for`, `sqlite3` and `generate_password_hash`; change `/register` to accept GET and POST and add the handler.
- `templates/register.html` — as described above.

## Files to create
None.

## New dependencies
No new dependencies. `werkzeug.security` and `sqlite3` are already available.

## Rules for implementation
- No SQLAlchemy or ORMs
- Parameterised queries only; never build SQL with string formatting
- Passwords hashed with werkzeug (`generate_password_hash`); never store or log the plain password
- Use CSS variables — never hardcode hex values
- All templates extend `base.html`
- Use `get_db()` from `database/db.py` and close the connection when done
- Validation, in this order, each failure re-rendering `register.html` with an `error` message and status 400:
  - `name`, `email` and `password` are all present after `.strip()` (do not strip the password)
  - the email contains `@` with text on both sides and a dot in the domain
  - the password is at least 8 characters
  - the email is not already registered
- Normalise the email with `.strip().lower()` before checking and storing, so `A@x.com` and `a@x.com` count as the same account
- Catch `sqlite3.IntegrityError` on insert and treat it as a duplicate email, so a race between two requests cannot cause a 500
- Show the same generic wording for a duplicate email: "An account with this email already exists."
- On success, redirect to `url_for("login")` (HTTP 302). Do not add sessions, `secret_key`, or auto-login; that belongs to Step 3.
- Do not change `/login`, the placeholder routes or any CSS. The existing `.auth-error` style already renders `error`.

## Definition of done
- [ ] `GET /register` still returns 200 and shows the form
- [ ] Submitting a valid name, email and password of 8+ characters redirects to `/login`
- [ ] The new user is in the `users` table, and `password_hash` is a werkzeug hash, not the plain password
- [ ] Registering the same email again re-renders the form with "An account with this email already exists."
- [ ] Registering `DEMO@Spendly.com` is rejected as a duplicate of the seeded `demo@spendly.com`
- [ ] A password shorter than 8 characters shows an error and creates no user
- [ ] A missing or blank name, a blank email, or an email like `abc` shows an error and creates no user
- [ ] After a failed submit the name and email fields keep their values and the password field is empty
- [ ] Failed submits return status 400, and the page shows the message in the `.auth-error` box
- [ ] The app starts without errors and `/`, `/login` and `/terms` still return 200
