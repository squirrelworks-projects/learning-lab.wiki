# Database

MySQL 5.7+ or MariaDB 10.3+ (simply.com runs MariaDB). The schema is in [`database/schema.sql`](https://github.com/squirrelworks-projects/learning-lab/blob/main/database/schema.sql). Every table and column must be documented on this page (the coverage check enforces it).

## Design rules

- **The platform tables never change when a module is added.** A module's own data lives in `assignments.config` as JSON, together with `schema_version`. The module's `schema.js` upgrades old configs (see [Module-Contract](Module-Contract)).
- **No student data (GDPR).** Students never log in, get no cookies, and nothing about them is stored. The only thing recorded when they use an assignment is an anonymous count in `attempt_stats`.
- **Public ids in URLs.** `public_id` is a random 10-character id (`Ids::create()`), so links such as `play.html?a=k3f9xq2mzt` can't be guessed or counted through. Numeric `id`s are only used in the teacher admin.
- **Every teacher can edit everything**, so assignments and courses have a `version` number. A save must send the version it started from; if someone else saved in between, the API answers `409 conflict` instead of overwriting.
- All times are stored in UTC (`Db::connect()` sets the session time zone to `+00:00`). The API returns them as ISO 8601 with `Z`.
- Character set `utf8mb4` everywhere (Danish letters and emoji work).

## Changing the schema

1. Never edit `schema.sql` in a way that breaks an existing database. For a change after the first deploy, add a file `database/migrations/NNN-short-description.sql` (`001-…`, `002-…`) with the `ALTER TABLE` statements, **and** update `schema.sql` so a fresh install gets the same result.
2. Run the migration in phpMyAdmin on simply.com (SQL tab → paste → Go).
3. Update this page in the same task.

Adding a new module never needs a migration.

## Tables

```
users ──< assignments >──< course_items >── courses
  │            │
  │            └──< attempt_stats
  └──< media
```

### users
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

### assignments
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

### courses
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

### course_items
Which assignments are in a course, in which order.

| Column | Type | Description |
|---|---|---|
| `course_id` | INT, FK → courses, `ON DELETE CASCADE` | |
| `position` | SMALLINT | 1, 2, 3, … Primary key together with `course_id`. |
| `assignment_id` | INT, FK → assignments, `ON DELETE RESTRICT` | Unique per course: an assignment can only be in a course once. |

Saving a course replaces all its rows (in one transaction).

### attempt_stats
Anonymous usage counter. One row per assignment, course and day.

| Column | Type | Description |
|---|---|---|
| `assignment_id` | INT, FK → assignments, `ON DELETE CASCADE` | |
| `course_id` | INT | `0` = opened on its own, otherwise the course it was opened from |
| `day` | DATE | UTC date |
| `count` | INT | Number of attempts that day |

The player calls `POST /public/attempts` when a module calls `ctx.reportAttempt()` (Match Word: when the first sticker is placed). Nothing that identifies a student is sent or stored. Drafts (teacher previews) are not counted.

### media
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
