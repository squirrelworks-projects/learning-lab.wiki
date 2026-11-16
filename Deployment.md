# Deployment

How to run Learning Lab locally and how to put it on simply.com.

## Requirements

- PHP **8.1 or newer** with `pdo_mysql`, `fileinfo` and `json` (all standard on simply.com; pick the version under *Website → PHP version* in the control panel). PHP 8.3 is tested.
- MySQL 5.7+ or MariaDB 10.3+ (MariaDB 10.11 is tested).
- Apache with `mod_rewrite` and `mod_headers` (simply.com's Linux hosting). The `.htaccess` files do the rest.
- https (simply.com includes a free certificate). The clipboard functions and secure cookies need it.

## Local development

The API needs PHP, so Live Server alone is not enough for the admin. Use PHP's built-in server:

1. Install PHP and MySQL/MariaDB locally (e.g. XAMPP on Windows).
2. Create a database and run `database/schema.sql` in it.
3. Copy `api/config.sample.php` to `api/config.php` and fill in the database details. Set `'debug' => true`.
4. From the repo root: `php -S localhost:8000 dev-router.php`
5. Open http://localhost:8000/admin/ – the first visit asks you to create the administrator account.
6. Students' view: http://localhost:8000/play.html?a=…

`dev-router.php` does what `api/.htaccess` does on Apache (sends `/api/*` to `api/index.php`) and blocks the same private folders.

## Config

The API looks for its config in this order and uses the first file it finds:

1. the path in the environment variable `LEARNING_LAB_CONFIG`
2. `learning-lab.config.php` in the folder **above** the site root – **recommended on simply.com**, because it is outside the web root
3. `api/config.php` – blocked from the web by `api/.htaccess` and ignored by git

| Key | Default | Description |
|---|---|---|
| `db.dsn` | – | `mysql:host=…;dbname=…;charset=utf8mb4` |
| `db.user`, `db.password` | – | Database login |
| `debug` | `false` | Show PHP error messages in API responses. Never `true` in production. |
| `session_name` | `learninglab` | Name of the teacher session cookie |
| `upload_max_bytes` | 5 MB | Max image upload. PHP's own `upload_max_filesize` must be at least this. |
| `login_max_failures` | `5` | Failed logins before an account is locked |
| `login_lock_minutes` | `15` | How long it stays locked |

## First deploy to simply.com

1. **Database:** control panel → *Databases* → create a MySQL database. Note the host (e.g. `mysqlXX.unoeuro.com`), database name, user and password. Open phpMyAdmin → select the database → *Import* → `database/schema.sql`.
2. **Upload** the contents of the repo to `public_html` (or a sub-folder of it) with FTP/SFTP. Leave out `.git`, `.wiki`, `tools` and `dev-router.php` (they are blocked anyway if uploaded).
3. **Config:** upload a filled-in copy of `api/config.sample.php` as `learning-lab.config.php` to the folder that **contains** `public_html` (one level above the site root). If the site is in a sub-folder, the file goes one level above that sub-folder.
4. **Moodle address:** edit the root `.htaccess` and replace `https://moodle.example.dk` in the `frame-ancestors` line with your Moodle's address. Without this, browsers refuse to show the player inside Moodle.
5. **Media folder:** make sure `media/` exists and is writable by PHP (it is by default on simply.com). Keep `media/.htaccess`: it stops uploaded files from ever running as code.
6. Open `https://<your-domain>/admin/` and create the administrator account. Add the other teachers under *Users*.
7. Check that `https://<your-domain>/database/schema.sql` and `https://<your-domain>/api/config.php` give 403/404.

## Updating

- Upload the changed files. No build step.
- If the change includes a file in `database/migrations/`, run it in phpMyAdmin **before** uploading the code (see [Database](Database#changing-the-schema)).
- JS and CSS are cached for 5 minutes (`mod_expires` in `.htaccess`), so students get changes quickly.
- Never delete `media/` or overwrite it with an empty folder: it holds the uploaded images.

## Backups

- The database: phpMyAdmin → *Export* (or simply.com's automatic backups).
- The `media/` folder.
Everything else is in git.
