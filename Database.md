# Database

MySQL 5.7+ or MariaDB 10.3+ (simply.com runs MariaDB). The schema is in [`database/schema.sql`](https://github.com/squirrelworks-projects/learning-lab/blob/main/database/schema.sql). Every table and column must be documented on this page (the coverage check enforces it).

## Design rules

- **Every table name starts with `learninglab_`**, because the database on simply.com is shared with other sites. Constraint names are prefixed too (`fk_learninglab_…`, `ck_learninglab_…`), because MySQL requires them to be unique in the whole database. Index names only need to be unique per table. Below, the prefix is left out in the running text (“`assignments.config`” means `learninglab_assignments.config`).

- **The platform tables never change when a module is added.** A module's own data lives in `assignments.config` as JSON, together with `schema_version`. The module's `schema.js` upgrades old configs (see [Module-Contract](Module-Contract)).
- **No student data (GDPR).** Students never log in, get no cookies, and nothing about them is stored. The only thing recorded when they use an assignment is an anonymous count in `attempt_stats`.
- **Public ids in URLs.** `public_id` is a random 10-character id (`Ids::create()`), so links such as `play.html?a=k3f9xq2mzt` can't be guessed or counted through. Numeric `id`s are only used in the teacher admin.
- **Every teacher can edit everything**, so assignments and courses have a `version` number. A save must send the version it started from; if someone else saved in between, the API answers `409 conflict` instead of overwriting.
- All times are stored in UTC (`Db::connect()` sets the session time zone to `+00:00`). The API returns them as ISO 8601 with `Z`.
- Character set `utf8mb4` everywhere (Danish letters and emoji work).

## Migrations and changing the schema

[`database/migrate.php`](https://github.com/squirrelworks-projects/learning-lab/blob/main/database/migrate.php) keeps the database in step with the code. **The deploy runs it automatically** after every upload ([Deployment](Deployment)); you only run it by hand locally.

```bash
php database/migrate.php            # apply what is missing
php database/migrate.php --status   # show applied and pending migrations
```

- **Empty database** (no `learninglab_users` table): runs `schema.sql`, then marks every file in `database/migrations/` as applied, because `schema.sql` already contains them. So the very first deploy creates the tables by itself.
- **Later runs:** applies each new `database/migrations/NNN-description.sql` once, in name order, and records it in `learninglab_schema_migrations`.
- It reads the same config file as the API, and only runs from the command line (the web gets a 404, and `database/` is blocked by `.htaccess` anyway).
- A failing migration stops the run with an error, and the deploy fails. MySQL commits table changes immediately, so a half-applied migration must be fixed by hand before running it again.

To change the schema:
1. Add `database/migrations/NNN-short-description.sql` (`001-…`, `002-…`) with the `ALTER TABLE` statements. End each statement with `;` at the end of a line. Use the `learninglab_` prefix.
2. Make the same change in `schema.sql`, so a fresh install gets the same result.
3. Run `php database/migrate.php` locally and test.
4. Update this page in the same task.
5. **Never edit a migration after it has been deployed.** To undo one, write a new migration.

Adding a new module never needs a migration.

### learninglab_schema_migrations
Created by `migrate.php` itself (not in `schema.sql`).

| Column | Type | Description |
|---|---|---|
| `name` | VARCHAR(190), PK | File name in `database/migrations/` |
| `applied_at` | DATETIME | When it was applied |

## Tables

```
learninglab_users ──< learninglab_assignments >──< learninglab_course_items >── learninglab_courses
        │                       │
        │                       └──< learninglab_attempt_stats
        └──< learninglab_media
```

### learninglab_users
Teacher accounts. There are no student accounts.

| Column | Type | Description |
|---|---|---|
| `id` | INT, PK | |
| `email` | VARCHAR(190), unique | Lower-cased. Used to log in. |
| `name` | VARCHAR(120) | Shown as author and editor |
| `password_hash` | VARCHAR(255) | `password_hash()` (bcrypt). Re-hashed automatically when PHP's default changes. |
| `role` | ENUM `teacher`, `admin` | Admins can also manage users. All teachers can edit all assignments and courses. |
| `active` | TINYINT(1) | 0 = can't log in. Users are deactivated, never deleted, so author names stay. |
| `failed_logins` | SMALLINT | Failed logins in a row. Reset on success. |
| `locked_until` | DATETIME, null | Set for `login_lock_minutes` after `login_max_failures` failures. Counting per account means no IP addresses are stored. |
| `created_at` | DATETIME | |
| `last_login_at` | DATETIME, null | |

### learninglab_assignments
One task in one module, e.g. a Match Word exercise.

| Column | Type | Description |
|---|---|---|
| `id` | INT, PK | |
| `public_id` | CHAR(10), unique | Used in `play.html?a=…` |
| `module_key` | VARCHAR(40) | The module folder name, e.g. `match-word`. Checked against `/modules/*/manifest.json` on create. |
| `title` | VARCHAR(200) | Shown to students |
| `description` | TEXT, null | For teachers only |
| `difficulty` | ENUM `green`, `yellow`, `red`, `black` | Easy, Harder, Hardest, Expert. Always shown with its label, never as colour alone. |
| `status` | ENUM `draft`, `published`, `archived` | Only `published` can be opened by students. `archived` is hidden from lists. |
| `config` | LONGTEXT (JSON), `CHECK (JSON_VALID(config))` | The module's own data. Max 2 MB. The platform never looks inside it. |
| `schema_version` | SMALLINT | The module's `SCHEMA_VERSION` when `config` was saved |
| `version` | INT | Increases on every save. Used to detect two teachers saving at once. |
| `author_id` | INT, FK → users | Who created it |
| `updated_by` | INT, FK → users | Who saved it last |
| `created_at` | DATETIME | |
| `updated_at` | DATETIME | |

An assignment used in a course can't be deleted (`ON DELETE RESTRICT` on `course_items`); archive it instead.

### learninglab_courses
An ordered group of assignments, from any modules.

| Column | Type | Description |
|---|---|---|
| `id` | INT, PK | |
| `public_id` | CHAR(10), unique | Used in `play.html?c=…` |
| `title` | VARCHAR(200) | |
| `description` | TEXT, null | |
| `status` | ENUM `draft`, `published`, `archived` | Same meaning as for assignments. Students only see the published assignments in a published course. |
| `version` | INT | As for assignments |
| `author_id` | INT, FK → users | |
| `updated_by` | INT, FK → users | |
| `created_at` | DATETIME | |
| `updated_at` | DATETIME | |

### learninglab_course_items
Which assignments are in a course, in which order.

| Column | Type | Description |
|---|---|---|
| `course_id` | INT, FK → courses, `ON DELETE CASCADE` | |
| `position` | SMALLINT | 1, 2, 3, … Primary key together with `course_id`. |
| `assignment_id` | INT, FK → assignments, `ON DELETE RESTRICT` | Unique per course: an assignment can only be in a course once. |

Saving a course replaces all its rows (in one transaction).

### learninglab_attempt_stats
Anonymous usage counter. One row per assignment, course and day.

| Column | Type | Description |
|---|---|---|
| `assignment_id` | INT, FK → assignments, `ON DELETE CASCADE` | |
| `course_id` | INT | `0` = opened on its own, otherwise the course it was opened from |
| `day` | DATE | UTC date |
| `count` | INT | Number of attempts that day |

The player calls `POST /public/attempts` when a module calls `ctx.reportAttempt()` (Match Word: when the first sticker is placed). Nothing that identifies a student is sent or stored. Drafts (teacher previews) are not counted.

### learninglab_media
Uploaded images, used in module configs by their path.

| Column | Type | Description |
|---|---|---|
| `id` | INT, PK | |
| `public_id` | CHAR(10), unique | Also the file name |
| `path` | VARCHAR(255) | Relative to the site root, e.g. `media/k3f9xq2mzt.png`. This is the value modules store. |
| `original_name` | VARCHAR(255) | The uploaded file's name, shown in the image library |
| `mime` | VARCHAR(60) | `image/png`, `image/jpeg`, `image/gif` or `image/webp` (checked with `finfo`, not the file name). SVG is refused because it can contain scripts. |
| `size` | INT | Bytes |
| `width` | INT, null | Pixels |
| `height` | INT, null | Pixels |
| `uploaded_by` | INT, FK → users | |
| `created_at` | DATETIME | |

An image can't be deleted while an assignment's config mentions its path.
