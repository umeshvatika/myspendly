# Spec: Login and Logout

## Overview
Make sign-in and sign-out work. `login.html` already POSTs an email and password to `/login`, but the route only accepts GET, so submitting returns 405. `/logout` is a placeholder that returns a string. This step adds the POST handler for `/login`. It checks the credentials against the `users` table and stores the user's id in a Flask session. It also makes `/logout` clear the session. The navbar then reflects whether the visitor is signed in. This is the first step that needs sessions, so it also introduces the app's `secret_key`. The profile page and expense features that need a signed-in user come in later steps.

## Depends on
- Step 1 — Database Setup (`users` table, `get_db()`).
- Step 2 — Registration (users can be created, and `/register` redirects to `/login`).

## Routes
- `GET /login` — render the sign-in form (existing). A signed-in user is redirected to `/profile` instead — public
- `POST /login` — validate the credentials, start a session and redirect to `/profile` on success; re-render the form with an error on failure — public
- `GET /logout` — clear the session and redirect to `/` — public (harmless if not signed in)
- `GET /register` and `POST /register` — unchanged, except that a signed-in user is redirected to `/profile` — public

`/profile` is still the Step 4 placeholder string. It is only the redirect target.

## Database changes
No database changes. Credentials are checked against the existing `users.email` and `users.password_hash` columns.

## Templates
- **Create:** none
- **Modify:**
  - `templates/base.html` — in the navbar, when `session.get("user_id")` is set, show a "Sign out" link to `url_for('logout')` instead of the "Sign in" and "Get started" links; otherwise keep the current links.
  - `templates/login.html` — re-fill the `email` input with the submitted value after a failed attempt (`value="{{ email or '' }}"`). Never re-fill the password.

## Files to change
- `app.py` — set `app.secret_key`; add `session` and `check_password_hash` imports; implement `POST /login` and `/logout`; add the signed-in redirect to `/login` and `/register`.
- `templates/base.html` — navbar as described above.
- `templates/login.html` — keep the email on error.

## Files to create
None.

## New dependencies
No new dependencies. Flask's built-in `session` and `werkzeug.security.check_password_hash` are enough.

## Rules for implementation
- No SQLAlchemy or ORMs
- Parameterised queries only; never build SQL with string formatting
- Passwords hashed with werkzeug: verify with `check_password_hash` and never compare or log plain passwords
- Use CSS variables — never hardcode hex values
- All templates extend `base.html`
- Use `get_db()` from `database/db.py` and close the connection when done
- `app.secret_key` is read from the `SECRET_KEY` environment variable, with a clearly-named development fallback string. The code must not rely on the fallback being secret, and `CLAUDE.md` or a comment should say to set `SECRET_KEY` outside development.
- Normalise the submitted email with `.strip().lower()` before the lookup, as registration does
- A failed login returns status 401 and re-renders `login.html` with the same message for an unknown email and a wrong password: "Invalid email or password." Do not reveal which one was wrong.
- A blank email or password shows the same "Invalid email or password." message and no lookup is needed.
- Call `session.clear()` before storing `session["user_id"]` on successful login, so no old session data carries over
- Store only `user_id` (an int) in the session; do not store the password hash or other user data
- Redirect targets are fixed (`/profile`, `/`). Do not read a `next` parameter, which would open an unvalidated redirect.
- Do not add CSRF tokens, "remember me", rate limiting or password reset; they are out of scope for this step
- Do not change the placeholder routes other than `/logout`, and do not change any CSS

## Definition of done
- [ ] The app starts without errors and `/`, `/terms` and `/privacy` still return 200
- [ ] Logging in with `demo@spendly.com` / `demo123` redirects to `/profile`
- [ ] Logging in with the email in different case or with surrounding spaces also works
- [ ] A new account created through `/register` can then sign in with its own password
- [ ] A wrong password and an unknown email both return 401 with the identical message "Invalid email or password."
- [ ] After a failed login the email field keeps its value and the password field is empty
- [ ] `/logout` redirects to `/` and the session is cleared, so the navbar shows "Sign in" and "Get started" again
- [ ] While signed in, the navbar shows "Sign out" and not "Sign in" or "Get started"
- [ ] While signed in, visiting `/login` or `/register` redirects to `/profile`
- [ ] The session cookie contains no password or hash, and `/logout` while signed out still redirects to `/` without error
