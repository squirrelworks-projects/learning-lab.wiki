# Learning Lab wiki

Learning Lab is a collection of small JavaScript training modules that teachers set up in an admin and students open in an iframe in Moodle. The first module is **Match Word** (drag technical terms onto a screenshot of a web page). Teachers create assignments in a module, rate them by difficulty (green, yellow, red, black), and group assignments from any modules into courses.

Built with plain HTML, CSS and JavaScript ES modules (MVC + atomic design, no build step) and a small PHP + MySQL API, hosted on a subdomain on simply.com. Every merge to `main` is checked and deployed automatically ([Deployment](Deployment)); the git rules are in `CLAUDE.md`.

## Pages

- **[Architecture](Architecture)**: how the player, the admin, the API and modules fit together, embedding in Moodle, and the main decisions.
- **[Module-Contract](Module-Contract)**: what a module folder must contain, how to add a new module, and the Match Word config format.
- **[Database](Database)**: every table and column, and how to change the schema.
- **[API](API)**: every route, the PHP files, error codes and security.
- **[Components](Components)**: every atom, molecule, organism and template in the shared code, the player, the admin and the modules.
- **[Modules](Modules)**: every other JavaScript file: core helpers, models, views and controllers.
- **[Design-Tokens](Design-Tokens)**: all CSS custom properties and the rules for using them.
- **[Deployment](Deployment)**: running it locally, the config file, the GitHub Actions checks, and the automatic deploy to simply.com.

## Quick links

- [README](https://github.com/squirrelworks-projects/learning-lab#readme): how to run it
- [`CLAUDE.md`](https://github.com/squirrelworks-projects/learning-lab/blob/main/CLAUDE.md): the workflow rules for every change
- [`database/schema.sql`](https://github.com/squirrelworks-projects/learning-lab/blob/main/database/schema.sql)
- [`api/routes.php`](https://github.com/squirrelworks-projects/learning-lab/blob/main/api/routes.php)
- [`shared/css/tokens.css`](https://github.com/squirrelworks-projects/learning-lab/blob/main/shared/css/tokens.css)

## Keeping the wiki in sync

The wiki is a separate Git repository (`learning-lab.wiki.git`), cloned into `.wiki/` in the code repo. **The wiki is the source of truth.** Every component, JavaScript file, module, table, column, API route, PHP file and token must be documented here, in the same piece of work as the code change. `bash tools/check-wiki.sh` lists anything missing and must print nothing.
