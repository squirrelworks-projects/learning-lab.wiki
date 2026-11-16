# API

A small JSON API in plain PHP 8.1+ with PDO, no framework and no Composer. Every route and PHP file must be documented on this page (the coverage check enforces it).

- Base URL: `api/` next to `play.html`, e.g. `https://example.dk/api/assignments`. The browser code works the base out from its own URL ([`shared/js/core/api.js`](Modules#api)), so the site can also live in a sub-folder.
- Requests and responses are JSON (`Content-Type: application/json`), except the media upload (multipart).
- Errors always look like `{ "error": { "code": "…", "message": "…", "details": { … } } }`. The `message` is written for the teacher and is safe to show.

## Error codes

| HTTP | `code` | When |
|---|---|---|
| 400 | `invalid` | A field is wrong. `details.field` names it. |
| 401 | `unauthenticated` | Not logged in |
| 401 | `invalid_login` | Wrong email or password |
| 403 | `csrf` | Missing or wrong `X-CSRF-Token` |
| 403 | `forbidden` | Admin-only route |
| 404 | `not_found` | Unknown route or record; also unpublished items on public routes |
| 405 | `method_not_allowed` | |
| 409 | `conflict` | Someone else saved first. `details`: `{ version, updatedBy, updatedAt }` |
| 409 | `in_use` | Deleting something that is used. `details.courses` or `details.assignments` |
| 409 | `already_set_up` | `POST /setup` when users exist |
| 413 | `too_large` | Upload too large |
| 415 | `unsupported_media_type` | Body not sent as JSON |
| 429 | `locked` | Too many failed logins |
| 500 | `server_error`, `not_configured` | |

## Security

- **Sessions** only for teachers: the cookie (`session_name` in the config) is created at login, `HttpOnly`, `SameSite=Lax`, `Secure` on https. Public routes never start a session for visitors without the cookie, so **students get no cookies**.
- **CSRF:** every non-GET teacher request must send the token from `GET /auth/me` or `POST /auth/login` in the `X-CSRF-Token` header. `api.js` does this.
- **Passwords:** `password_hash()` / `password_verify()`, at least 10 characters. Unknown emails are checked against a dummy hash, so response times don't reveal which emails exist.
- **Lockout:** after `login_max_failures` failed logins an account is locked for `login_lock_minutes`. An admin resetting the password unlocks it.
- **SQL:** prepared statements only (`PDO::ATTR_EMULATE_PREPARES = false`).
- **Uploads:** checked with `finfo` and `getimagesize`, saved under a random name, and `media/.htaccess` stops anything there from running.
- **Headers:** every response has `X-Content-Type-Options: nosniff` and `Cache-Control: no-store`.

---

## Files

### Bootstrap and config
- `api/index.php` – front controller. Loads the bootstrap and config, connects to the database, registers the routes and dispatches.
- `api/routes.php` – every route in one list. **Add new routes here and document them below.**
- `api/config.sample.php` – template for the config file. See [Deployment](Deployment#config).
- `api/src/bootstrap.php` – `ROOT_DIR` (the site root), `loadConfig()` (finds the config, see [Deployment](Deployment#config)), `defaultConfig()`, the autoloader for `LearningLab\…` classes (`api/src/<Namespace>/<Class>.php`), and the handlers that turn uncaught errors into JSON (`HttpError` → its status; anything else → 500, with the message only when `debug` is true).
- `api/src/Config.php` – `Config::get('key')` reads the loaded config.

### HTTP
- `api/src/Http/Request.php` – the request: `method`, `path` (relative to `/api`), `query`, `body()` (decoded JSON object, 400/415 otherwise), `input($key)`, `header($name)`, `intParam($name)` (404 if not a number).
- `api/src/Http/Response.php` – `json($data, $status)`, `noContent()`, `error(...)`. Sets the security headers.
- `api/src/Http/HttpError.php` – exception with `status`, `errorCode`, `message`, `details`. Helpers `notFound()`, `badRequest()`.
- `api/src/Http/Router.php` – `add($method, $pattern, $handler)`. `{name}` matches one path segment and ends up in `$request->params`.

### Core
- `api/src/Db.php` – one PDO connection: `all()`, `one()`, `run()` (affected rows), `lastId()`, `transaction(fn)`.
- `api/src/Auth.php` – sessions, login and lockout, `require($request, admin: bool)` (use in every teacher route: checks the login and, for non-GET, the CSRF token), `csrfToken()`, `validatePassword()`.
- `api/src/Validate.php` – `text()`, `oneOf()`, `int()`, `email()`, `config()` (must be a JSON object ≤ 2 MB). Each throws 400 with `details.field`. Also `DIFFICULTIES` and `STATUSES`.
- `api/src/Ids.php` – `create($table)` makes an unused random public id; `isValid($id)`.
- `api/src/Modules.php` – the module registry: every `/modules/<key>/manifest.json` whose `key` matches its folder. `all()`, `exists($key)`.

### Controllers
- `api/src/Controllers/AuthController.php` – login, logout, current user, own profile, first-time setup
- `api/src/Controllers/UserController.php` – teacher accounts
- `api/src/Controllers/AssignmentController.php` – assignments
- `api/src/Controllers/CourseController.php` – courses
- `api/src/Controllers/MediaController.php` – image uploads
- `api/src/Controllers/ModuleController.php` – installed modules
- `api/src/Controllers/PublicController.php` – everything the player reads; no login
- `api/src/Controllers/Format.php` – `date()` (DB → ISO 8601 UTC) and `person()` (`{ id, name }` from a joined user)

---

## Public routes (player, no login)

### `GET /public/assignments/{publicId}`
Only `published` assignments, except for a logged-in teacher (preview). 404 otherwise.
```json
{ "assignment": { "publicId": "k3f9xq2mzt", "module": "match-word", "title": "…", "description": "",
  "difficulty": "yellow", "status": "published", "schemaVersion": 1, "config": { … } } }
```

### `GET /public/courses/{publicId}`
Only `published` courses (or preview). The items only include published assignments (preview: all except archived), without their config.
```json
{ "course": { "publicId": "…", "title": "…", "description": "", "status": "published",
  "items": [ { "publicId": "…", "title": "…", "module": "match-word", "difficulty": "green", "status": "published" } ] } }
```

### `POST /public/attempts`
Body `{ "assignment": "<publicId>", "course": "<publicId or empty>" }` → `204`. Adds 1 to today's row in `attempt_stats`. Only counts published assignments; the course is only recorded if it is published and contains the assignment. Stores nothing about the student.

## Login

### `GET /auth/me`
Logged in: `{ user, csrf }`. Not logged in: `{ user: null, setupNeeded }` (`setupNeeded` is true while there are no users).

### `POST /auth/login`
Body `{ email, password }` → `{ user, csrf }`. Errors: `invalid_login`, `locked`.

### `POST /auth/logout`
→ `204`.

### `PUT /auth/me`
Your own profile. Body `{ name, email, currentPassword?, newPassword? }` → `{ user }`. The password only changes when `newPassword` is set, and then `currentPassword` must be right.

### `POST /setup`
Creates the first administrator and logs them in. Body `{ name, email, password }` → `201 { user, csrf }`. Only works while the `users` table is empty (`409 already_set_up` afterwards).

## Teacher routes (login required)

A `user` object: `{ id, name, role, active }`, plus `email`, `createdAt`, `lastLoginAt` for admins and for yourself.

### `GET /modules`
`{ modules: [ { key, name, description, schemaVersion } ] }`

### `GET /assignments`
Query (all optional): `module`, `difficulty`, `status` (`draft`, `published`, `archived`, `all`; default: everything except archived), `author` (`me` or a user id), `q` (title contains). Newest edits first, max 500.
`{ assignments: [ Assignment ] }` where Assignment is
`{ id, publicId, module, title, description, difficulty, status, schemaVersion, version, author, updatedBy, createdAt, updatedAt, attempts }` (`author`/`updatedBy` are `{ id, name }`, `attempts` is the total).

### `POST /assignments`
Body `{ module, title, description?, difficulty, status?, schemaVersion, config }` → `201 { assignment }` (with `config` and `usedIn`). The admin gets `config` from the module's `createConfig()`.

### `GET /assignments/{id}`
`{ assignment }` with `config` and `usedIn: [ { id, title } ]` (the courses it is in).

### `PUT /assignments/{id}`
Body `{ title, description, difficulty, status, schemaVersion, config, version }` → `{ assignment }`. `version` must be the one you loaded, otherwise `409 conflict`.

### `DELETE /assignments/{id}`
→ `204`, or `409 in_use` with `details.courses` when a course uses it.

### `POST /assignments/{id}/duplicate`
A draft copy authored by you: `201 { assignment }`.

### `GET /courses`
Query: `status`, `author`, `q` (as for assignments). `{ courses: [ { id, publicId, title, description, status, version, author, updatedBy, createdAt, updatedAt, itemCount, attempts } ] }`

### `POST /courses`
Body `{ title, description?, status?, items?: [assignmentId, …] }` → `201 { course }`.

### `GET /courses/{id}`
`{ course }` with `items: [ { position, attempts, assignment: { id, publicId, title, module, difficulty, status } } ]`. `attempts` here are the attempts made from this course.

### `PUT /courses/{id}`
Body `{ title, description, status, items: [assignmentId, …], version }` → `{ course }`. `items` replaces the whole list, in order.

### `DELETE /courses/{id}`
→ `204`. The assignments are kept.

### `GET /media`
`{ media: [ { id, publicId, src, name, mime, size, width, height, uploadedBy, createdAt } ] }`, newest first. `src` is e.g. `media/k3f9xq2mzt.png`.

### `POST /media`
`multipart/form-data` with one file in the field `file` → `201 { media }`. PNG, JPEG, GIF or WebP, max `upload_max_bytes` (default 5 MB).

### `DELETE /media/{id}`
→ `204`, or `409 in_use` with `details.assignments` when an assignment's config uses the image.

## Users

### `GET /users`
All teachers (all logged-in users may list names, for the author filter). Admins also get `email`, `createdAt`, `lastLoginAt`.

### `POST /users`
Admin only. Body `{ email, name, role, password }` → `201 { user }`.

### `PUT /users/{id}`
Admin only. Body `{ email, name, role, active, password? }` → `{ user }`. A password resets the lockout. You can't remove your own admin role or deactivate yourself.

---

## Adding a route

1. Add a method to a controller in `api/src/Controllers/` (start it with `Auth::require($request)` unless it is public).
2. Register it in `api/routes.php`.
3. Document it on this page with its body and response. Run the coverage check.
