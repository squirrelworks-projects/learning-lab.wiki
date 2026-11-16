# Architecture

Learning Lab is a collection of small JavaScript exercises (**modules**) that teachers set up in an admin and students open in an iframe in Moodle. It is plain HTML, CSS, JavaScript ES modules and PHP: no build step, no npm, no Composer. It runs on an ordinary PHP web hotel (simply.com).

```
                Moodle page                                    Teacher's browser
   ┌───────────────────────────────────┐              ┌──────────────────────────────┐
   │ <iframe src=".../play.html?a=…">  │              │ /admin/  (single-page app)   │
   │   player  →  modules/<key>/       │              │   module editor.js           │
   └─────────────┬─────────────────────┘              └──────────────┬───────────────┘
                 │ GET /api/public/…  (no login, no cookies)          │ /api/…  (session + CSRF)
                 ▼                                                   ▼
          ┌─────────────────────────────── api/index.php ───────────────────────────────┐
          │  Router → Controllers → Db (PDO)                                            │
          └──────────────────────────────────────┬──────────────────────────────────────┘
                                                 ▼
        MySQL / MariaDB (shared database): learninglab_users, _assignments, _courses, _course_items, _attempt_stats, _media
```

## Folder layout

```
learning-lab/                  ← the site root (upload this folder's contents to public_html)
  index.html                   redirects the bare site address to admin/
  play.html                    player page – the address Moodle embeds
  player/                      player code (js/, css/)
  admin/                       teacher admin (index.html, js/, css/)
  modules/<key>/               one folder per exercise module (see Module-Contract)
  shared/                      tokens, base CSS, shared components, api.js, dom.js
  api/                         PHP JSON API (index.php, routes.php, src/)
  media/                       uploaded images (written by the API)
  database/                    schema.sql, migrations/, migrate.php (blocked from the web)
  tools/                       wiki/import checks, API test, deploy script (never uploaded)
  .github/                     GitHub Actions: checks on every PR, deploy on main
  dev-router.php               local development with `php -S` (never uploaded)
  .htaccess                    security headers, frame-ancestors for play.html
```

## Key ideas

- **Modules are folders.** A module is found by its `manifest.json`. The platform knows nothing about what is inside a module; it stores the module's data as JSON in `assignments.config`, with a `schema_version`. New modules and new versions of a module's data never need a database change. → [Module-Contract](Module-Contract), [Database](Database)
- **Assignments and courses.** An assignment is one task in one module, with a difficulty (green Easy, yellow Harder, red Hardest, black Expert) and a status (draft, published, archived). A course is an ordered list of assignments from any modules.
- **Shared library.** All teachers see and can edit all assignments and courses. Author and last editor are recorded and can be filtered on (“Mine”). A `version` number stops two teachers from overwriting each other.
- **No student data (GDPR).** Students never log in and get no cookies. The only thing stored is an anonymous count of attempts per assignment, course and day.
- **One UI system.** The player, the admin and every module use the same tokens, the same atomic-design components and the same MVC pattern as the original Match Word proof of concept. → [Components](Components), [Modules](Modules), [Design-Tokens](Design-Tokens)

## Player

`play.html?a=<assignment>` or `play.html?c=<course>&i=<n>`.

1. `PlayerController` reads the URL and fetches the assignment (`GET /api/public/assignments/{id}`) or the course (`GET /api/public/courses/{id}`).
2. `moduleLoader` loads `modules/<key>/manifest.json`, the module's CSS, `player.js` and `schema.js`.
3. `schema.migrate(config, schemaVersion)` upgrades the stored config.
4. `player.mount(slot, config, ctx)` starts the module. `ctx.reportAttempt()` sends one anonymous count.
5. In a course, `CourseNav` lets students move between assignments. The previous module is `destroy()`ed first. The URL's `i` is updated so a reload stays on the same assignment.

Unpublished items show “Not available” to students. A logged-in teacher sees them with a yellow preview bar.

## Admin

`/admin/` – a single-page app with a hash router.

| Route | Page |
|---|---|
| `#/assignments` | List with search and filters (author, module, difficulty, status); “New assignment” |
| `#/assignments/{id}` | Platform fields, sharing (link and iframe code), facts, and the module's own editor below |
| `#/courses` | List with filters; “New course” |
| `#/courses/{id}` | Fields, sharing, the ordered assignment list, and a picker to add assignments |
| `#/users` | Administrators only: add teachers, edit, reset passwords, deactivate |
| `#/profile` | Your own name, email and password |

Login and first-time setup are shown instead of any page when nobody is logged in. Leaving a page with unsaved changes asks first.

**New assignment:** choose module, title and difficulty → the admin calls the module's `createConfig()` and `POST /api/assignments` → the edit page opens with the module's `editor.js` mounted below the platform fields. Every edit in the module editor is reported through `onChange`; the admin runs `validate()` and shows the problems. An assignment can always be saved as a draft, but not as *published* while problems remain.

## Embedding in Moodle

The admin's *Share and embed* panel gives the link and an iframe code:

```html
<iframe src="https://<site>/play.html?a=k3f9xq2mzt" title="…" width="100%" height="720" style="border:0"
        allow="clipboard-read; clipboard-write" loading="lazy"></iframe>
```

- Paste it in the HTML (source code) view of a Moodle Page, Label or text field. Moodle only keeps iframes for users with the *trusted content* permission (or when the site allows them); otherwise add it as a **URL resource** set to *Embed*.
- `allow="clipboard-…"` lets Match Word's *Copy image* and *Paste image* work inside the iframe.
- `play.html` sends `Content-Security-Policy: frame-ancestors 'self' <your Moodle>` (root `.htaccess`), so other sites can't embed it. Set your Moodle address there. → [Deployment](Deployment)

## Decisions

| Decision | Why |
|---|---|
| Vanilla JS modules, no build step | Same stack as the proof of concept; students can read the code; nothing to install on simply.com. |
| Plain PHP + PDO, no framework | Runs on any PHP web hotel without Composer or SSH; the API is small. |
| JSON config per assignment + `schema_version` | Modules can change and be added without touching the database or other modules. |
| Module registry = folders | Installing a module is uploading a folder. |
| Hash router in the admin | Works without server rewrite rules. |
| Each assignment holds its own content | Simple and safe: editing one assignment never changes another. Duplicate to reuse. |
| Every teacher edits everything, with `version` | A shared library for the team, without silent overwrites. |
| `learninglab_` table prefix | The simply.com database is shared with other sites. |
| GitHub Actions deploy on every merge to `main` | Production only (proof of concept); checks must pass first; no manual uploads. |
| No student identities (LTI not used) | GDPR: nothing personal to protect. Grade passback would need LTI 1.3 later. |
