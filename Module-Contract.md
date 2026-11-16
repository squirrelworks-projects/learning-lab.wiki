# Module contract

A **module** is one kind of exercise (Match Word, and later others). Each module is a folder in [`modules/`](https://github.com/squirrelworks-projects/learning-lab/tree/main/modules). The player, the admin and the API find modules by looking at the folders, so **adding a module never needs a database change or a change to the platform code.**

Every installed module must have a section at the bottom of this page (the coverage check enforces it).

## Files a module must have

```
modules/<key>/
  manifest.json   name, schema version, stylesheets
  schema.js       config format: createConfig, migrate, validate
  player.js       mount(root, config, ctx) – what students see
  editor.js       mountEditor(root, config, ctx) – what teachers edit in the admin
  css/            the module's styles (listed in manifest.json)
  js/, components/, assets/   anything else the module needs
```

`<key>` is lower-case letters, digits and dashes (`match-word`). It is stored in `assignments.module_key`, so **never rename a module folder** once assignments use it.

### `manifest.json`
```json
{
  "key": "match-word",
  "name": "Match Word",
  "description": "One sentence for teachers choosing a module.",
  "schemaVersion": 1,
  "styles": ["css/match-word.css"]
}
```
`key` must equal the folder name, or the API ignores the module. `schemaVersion` must equal `SCHEMA_VERSION` in `schema.js`.

### `schema.js`
| Export | Description |
|---|---|
| `SCHEMA_VERSION` | `number`. Bump it when the config format changes. |
| `createConfig()` | The config of a new assignment (sensible example content, so the teacher starts from something that works). |
| `migrate(config, fromVersion)` | Returns a **new** config at `SCHEMA_VERSION`, filling in missing fields. Throws if `fromVersion` is newer than the code. Add one step per version; never change old steps. |
| `validate(config)` | `{ path, message }[]` – problems that stop the assignment from working. Empty = it can be published. The admin shows the messages and refuses to save it as *published* while there are any. |

Old configs are never rewritten in the database. They are upgraded when loaded (player and admin), and saved in the new version the next time a teacher saves the assignment.

### `player.js`
```js
export function mount(root, config, ctx) { …; return { destroy() { … } }; }
```
- `root` – an empty element the module owns. It fills the space below the course navigation (`height: 100%`).
- `config` – already migrated.
- `ctx` – a frozen [ModuleContext](Modules#modulecontext):

| Member | Description |
|---|---|
| `title` | The assignment title (show it; there is no other heading) |
| `publicId` | The assignment's public id |
| `coursePublicId` | Set when opened from a course, otherwise `null` |
| `preview` | `true` when a teacher previews an unpublished assignment |
| `assetUrl(path)` | Turns a config path (`media/x.png`, `modules/match-word/assets/…`) into a URL. Always use it; never hard-code the site address. |
| `reportAttempt()` | Counts one anonymous attempt. Call it when the student has really started (not on load). Only the first call per mount counts. |

`destroy()` must remove everything the module added outside `root` (document listeners, timers, object URLs). The player empties `root` afterwards. In a course, students switch between assignments without reloading the page, so a module that leaks listeners will break the next one.

**Student data:** a module must not send or store anything about the student (no `localStorage` with names, no analytics). Keeping progress in memory is fine.

### `editor.js`
```js
export function mountEditor(root, config, ctx) { …; return { destroy() { … } }; }
```
Runs inside the admin's assignment page, below the platform fields (title, difficulty, status).

| `ctx` member | Description |
|---|---|
| `onChange(config)` | Call with the whole new config after every change. The admin marks the page as unsaved, re-runs `validate()` and sends the config on Save. |
| `uploadImage(file)` | `Promise<{ src, name, … }>` – uploads to `POST /media`. Store `src` in the config. |
| `listMedia()` | `Promise<{ src, name, … }[]>` – images already uploaded by any teacher. |
| `assetUrl(path)` | As in the player |

Build the editor from the shared atoms and molecules (`TextInput`, `Field`, `Button`, …) so it looks like the rest of the admin.

### Styles
- List the module's CSS files in `manifest.json` → `styles`. The loader ([`player/js/moduleLoader.js`](Modules#moduleloader)) adds them to the page and removes the previous module's styles, so **only one module's CSS is loaded at a time**. The same stylesheet is used in the player and in the admin editor.
- Use the shared tokens (`var(--…)`) only, and the BEM prefixes `.a-`, `.m-`, `.o-`, `.t-`. Don't reuse a class name of a shared or admin component. For editor classes, add the module's short name: `.o-mw-subject`.

## Adding a new module – checklist

1. Create `modules/<key>/` with the files above. Copying `modules/match-word/` and deleting what you don't need is the quickest start.
2. Write `schema.js` first: what does a teacher configure, and what does a new assignment start with?
3. Build `player.js` (MVC + atomic design, like Match Word) and `editor.js`.
4. Open the admin: the module appears under *New assignment* by itself.
5. Document the module: a section on this page (config format and what counts as an attempt), its components on [Components](Components), its JS files on [Modules](Modules), new tokens on [Design-Tokens](Design-Tokens). Run the coverage check.

## Changing a module's config format

1. Bump `SCHEMA_VERSION` in `schema.js` and `schemaVersion` in `manifest.json`.
2. Add a step in `migrate()`: `if (fromVersion < 2) { … }`.
3. Update `createConfig()`, `validate()`, the player and the editor.
4. Update the module's section below.

---

## match-word

**Match Word** – students drag technical terms onto a screenshot of a web page. Each term becomes a sticker they can move. They can copy the result as a PNG to hand in.

- Folder: [`modules/match-word/`](https://github.com/squirrelworks-projects/learning-lab/tree/main/modules/match-word)
- Schema version: **1**
- Attempt: counted when the first sticker is placed.
- Teacher options: instructions, the images, whether students may paste their own screenshot, and subjects with terms.

### Config (schema version 1)
```json
{
  "instructions": "Drag each term onto the part of the page it describes.",
  "allowOwnImage": true,
  "images": [ { "title": "Example: Coffee shop", "src": "modules/match-word/assets/examples/coffee-shop.svg" } ],
  "subjects": [
    { "id": "html", "name": "HTML", "terms": [
      { "id": "html-nav", "term": "<nav>", "explanation": "Semantic element that wraps a block of navigation links." }
    ] }
  ]
}
```

| Field | Description |
|---|---|
| `instructions` | Shown in the sidebar above the terms. Empty = not shown. |
| `allowOwnImage` | `true`: students may paste (Ctrl+V), drop or pick “Paste image from clipboard”. `false`: only the teacher's images. |
| `images[]` | `title` (shown in the image menu) and `src` (relative to the site root: `media/…` for uploads, `modules/match-word/assets/examples/…` for the bundled examples). The first image is shown first. The image menu is hidden when there is only one image and own images are off. |
| `subjects[]` | `id`, `name` and `terms`. The subject menu is hidden when there is only one subject. |
| `terms[]` | `id` (unique across all subjects), `term` (the chip text) and `explanation` (tooltip). |

`validate()` requires: at least one image or `allowOwnImage`, every image has a `src` and a title, at least one subject, every subject has a name and at least one term, and no term is empty.

New assignments start with the two example screenshots and the HTML, CSS and UX/UI terms from the original proof of concept ([`js/defaultConfig.js`](Modules#match-word)).

Stickers are not saved: they disappear when the page reloads or the image changes (no student data).
