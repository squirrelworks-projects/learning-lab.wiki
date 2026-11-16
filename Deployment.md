# Deployment

Learning Lab runs on a **subdomain on simply.com** (e.g. `learninglab.example.dk`), with **production only** (no staging). Every push to `main` that passes the checks is **deployed automatically** by GitHub Actions over SSH. The database is shared with other sites, so every table is prefixed `learninglab_` ([Database](Database)).

```
branch ─▶ pull request ─▶ check job ─▶ squash-merge to main ─▶ check job ─▶ deploy job ─▶ live
                          (syntax, imports, wiki,                          (rsync over SSH,
                           migrations, API tests)                           migrate.php, smoke test)
```

## Requirements

- PHP **8.1 or newer** with `pdo_mysql`, `fileinfo` and `mbstring` (standard on simply.com; choose the version under *Website → PHP version*). CI tests 8.1 (oldest supported) and 8.5 (what simply.com runs).
- MySQL 5.7+ or MariaDB 10.3+ (MariaDB 10.11 is tested).
- Apache with `mod_rewrite` and `mod_headers` (simply.com's Linux hosting). The `.htaccess` files do the rest.
- https (free on simply.com). The clipboard functions and secure cookies need it.
- SSH access to the web hotel (simply.com: *SSH access* under the product in the control panel).

## Local development

1. Install PHP and MySQL/MariaDB (e.g. XAMPP on Windows) and create an empty database.
2. Copy `api/config.sample.php` to `api/config.php`, fill in the database details and set `'debug' => true`.
3. `php database/migrate.php` – creates the tables.
4. `php -S localhost:8000 dev-router.php`
5. Open http://localhost:8000/admin/ – the first visit asks you to create the administrator account.
6. Before a pull request, on an **empty** migrated database: `bash tools/api-test.sh http://localhost:8000`.

`dev-router.php` does what `api/.htaccess` does on Apache (sends `/api/*` to `api/index.php`) and blocks the same private folders.

## Config

The API and `migrate.php` look for the config in this order and use the first file they find:

1. the path in the environment variable `LEARNING_LAB_CONFIG` (used by CI)
2. `learning-lab.config.php` in the folder **above** the site root – **use this on simply.com**, it is outside the web root and the deploy never touches it
3. `api/config.php` – for local development (ignored by git, never uploaded by the deploy, and unreachable from the web)

| Key | Default | Description |
|---|---|---|
| `db.dsn` | – | `mysql:host=…;dbname=…;charset=utf8mb4` |
| `db.user`, `db.password` | – | Database login |
| `debug` | `false` | Show PHP error messages in API responses. Never `true` in production. |
| `session_name` | `learninglab` | Name of the teacher session cookie |
| `upload_max_bytes` | 5 MB | Max image upload. PHP's own `upload_max_filesize` must be at least this. |
| `login_max_failures` | `5` | Failed logins before an account is locked |
| `login_lock_minutes` | `15` | How long it stays locked |

---

## One-time setup

### 1. Subdomain and database on simply.com
1. Create the subdomain (e.g. `learninglab.example.dk`) in the control panel and turn on https for it.
2. Note the database host, name, user and password from *Databases* (the existing shared database is fine – all tables are prefixed `learninglab_`).
3. Connect once with SFTP or SSH and find the subdomain's folder: `ssh <user>@ssh.simply.com`, then `pwd` and `ls`. The folder that will hold `play.html` is the **deploy path**, e.g. `/var/www/learninglab.example.dk/public_html`. Use the exact absolute path you see.
4. Upload a filled-in copy of `api/config.sample.php` as `learning-lab.config.php` to the folder **above** the deploy path (e.g. `/var/www/learninglab.example.dk/learning-lab.config.php`).

### 2. Deploy key
Make a key pair used only for deploying (no passphrase, because GitHub Actions uses it unattended). In PowerShell or Git Bash:
```bash
ssh-keygen -t ed25519 -C "learninglab-deploy" -N "" -f learninglab_deploy
```
- `learninglab_deploy.pub` (public) → simply.com control panel → the product → *Website* → **SSH access** → add key.
- `learninglab_deploy` (private) → GitHub, next step. Then delete both files from your computer, or keep the private key in a password manager.

Test it: `ssh -i learninglab_deploy <user>@ssh.simply.com "php -v; rsync --version | head -1"`. Both `php` and `rsync` must exist on the server. If `php -v` shows an old version, set the `REMOTE_PHP` variable (below) to the right command.

### 3. GitHub settings
Repository → *Settings* → *Secrets and variables* → *Actions*:

| Kind | Name | Value |
|---|---|---|
| Secret | `SSH_PRIVATE_KEY` | The whole content of `learninglab_deploy`, including the `BEGIN`/`END` lines |
| Secret | `SSH_USER` | Your simply.com FTP/SSH username |
| Variable | `DEPLOY_PATH` | The deploy path from step 1, e.g. `/var/www/learninglab.example.dk/public_html` |
| Variable | `SITE_URL` | `https://learninglab.example.dk` (no trailing slash). Used for the smoke test after deploying. |
| Variable (optional) | `REMOTE_PHP` | PHP command on the server, if `php` is not the right one |

Repository → *Settings* → *Branches* → add a rule (or ruleset) for `main`:
- Require a pull request before merging.
- Require status checks to pass: **`check (PHP 8.1)`** and **`check (PHP 8.5)`**.
- Allow only squash merging (*Settings → General → Pull Requests*), and turn on “Automatically delete head branches”.

### 4. Moodle address
The `frame-ancestors` line in the root `.htaccess` lists the Moodle sites allowed to embed `play.html`. It is currently set to `https://moodle.techcollege.dk`. To allow another Moodle, add its address to the line (separate addresses with spaces) in a normal pull request. If an address is missing, the browser shows "<domain> refused to connect" inside the Moodle iframe. That error comes from this header, not from CORS.

### 5. First deploy
Merge the first pull request to `main` (or press *Run workflow* on the workflow's page). The deploy uploads the code, and `migrate.php` sees an empty database and creates the `learninglab_` tables. Then open `https://<subdomain>/admin/` and create the administrator account. Add the other teachers under *Users*.

---

## How a deploy works

[`.github/workflows/check-and-deploy.yml`](https://github.com/squirrelworks-projects/learning-lab/blob/main/.github/workflows/check-and-deploy.yml) has two jobs.

**`check`** runs on every pull request and every push:
1. Everything below runs twice, on PHP 8.1 and 8.5. PHP syntax (`php -l`) and JavaScript syntax (`node --check`).
2. `node tools/check-imports.mjs` – every import points to a file that exports the name.
3. The wiki coverage check against the pushed wiki (`tools/check-wiki.sh`). **Push the wiki before the code.**
4. `migrate.php` on an empty MariaDB 10.11, twice (the second run must change nothing), then `tools/api-test.sh` against `php -S`.

**`deploy`** runs only for `main`, after `check` passes, one at a time:
1. Writes the SSH key and the server's host key.
2. Runs [`tools/deploy.sh`](https://github.com/squirrelworks-projects/learning-lab/blob/main/tools/deploy.sh):
   - **safety check:** `DEPLOY_PATH` must be absolute, and the folder must be empty or already contain `play.html`. The web hotel hosts other sites, and this stops `rsync --delete` from ever wiping one of them because of a wrong path,
   - writes `REVISION` (commit hash and time; blocked from the web),
   - `rsync --delete` of the repo to `DEPLOY_PATH`, using [`tools/deploy-filter.txt`](https://github.com/squirrelworks-projects/learning-lab/blob/main/tools/deploy-filter.txt): uploaded images in `media/`, both config files and the development files (`.git`, `.github`, `.wiki`, `tools/`, `dev-router.php`, `*.md`) are never uploaded **and never deleted** on the server,
   - `php database/migrate.php` on the server.
3. Smoke test: `SITE_URL/api/auth/me`, `play.html` and `admin/` answer, and `database/schema.sql` is **not** readable.

The GitHub *Environments* page (`production`) shows every deploy and its commit. The server's `REVISION` file shows what is live.

### Working with Claude Code
Claude Code in VS Code follows the step list in `CLAUDE.md` (section 4): it makes the branch, the change, the wiki update and the commits, pushes the wiki and the branch, opens the pull request with `gh`, and waits for the checks. **It always asks before merging**, because merging deploys. After your OK it merges, follows the deploy until “Live site OK”, and tells you it is live.

One-time setup on your computer: install the GitHub CLI (`winget install GitHub.cli`) and log in with `gh auth login` (GitHub.com → HTTPS → log in with a web browser). [`.claude/settings.json`](https://github.com/squirrelworks-projects/learning-lab/blob/main/.claude/settings.json) lets Claude Code run the everyday git and `gh` commands without asking, always asks before `gh pr merge`, `git revert`, `git reset` and `git rebase`, and blocks pushing to `main`, force-pushing, merging with `--admin`, and reading the config files and SSH keys.

### Deploying by hand
From Linux, macOS or WSL (Git Bash on Windows has no `rsync`):
```bash
SSH_USER=<user> DEPLOY_PATH=/var/www/learninglab.example.dk/public_html \
SSH_KEY_FILE=~/.ssh/learninglab_deploy bash tools/deploy.sh
```
It deploys your working copy as it is, so check out `main` first.

### Rolling back
- **Code:** on GitHub, open the pull request that caused the problem and press **Revert**. This opens a new pull request; merging it deploys the previous code.
- **Database:** migrations are not undone automatically. Write a new migration that reverses the change.
- **Re-deploy without changes:** *Actions → Check and deploy → Run workflow* on `main`.

### When a deploy fails
| Symptom in the log | Fix |
|---|---|
| `Refusing to deploy: … not a Learning Lab site` | `DEPLOY_PATH` points at a folder with other content. Fix the variable; never empty another site's folder to get past it. |
| `Permission denied (publickey)` | The public key isn't added in simply.com, or `SSH_USER` is wrong |
| `rsync: command not found` | Ask simply.com support, or deploy by hand with SFTP |
| `Config error: No config file found` | `learning-lab.config.php` is not in the folder above `DEPLOY_PATH` |
| A migration `FAILED` | Fix the database by hand in phpMyAdmin, then re-run the workflow |
| Smoke test: `schema.sql is publicly readable` | `.htaccess` files missing or `AllowOverride` off – contact simply.com |

## Backups

- The database: phpMyAdmin → *Export* (select only the `learninglab_` tables), or simply.com's automatic backups.
- The `media/` folder (uploaded images) – it is not in git.
Everything else is in git.

## Tools

| File | What it does |
|---|---|
| `tools/check-wiki.sh` | Wiki coverage check (see [Home](Home)) |
| `tools/check-imports.mjs` | Checks that every JavaScript import resolves |
| `tools/api-test.sh` | API smoke test against an empty, migrated database |
| `tools/deploy.sh` | Upload and migrate (used by CI) |
| `tools/deploy-filter.txt` | What the deploy never uploads or deletes |
| `database/migrate.php` | Database migrations ([Database](Database#migrations-and-changing-the-schema)) |
