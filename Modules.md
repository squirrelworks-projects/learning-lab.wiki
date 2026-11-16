# Modules (JavaScript)

Every JavaScript file that is not a UI component: core helpers, models, views, controllers and entry points of the player, the admin and each exercise module. UI components are on [Components](Components); the server is on [API](API). Every file must be documented here by its path (the coverage check enforces it).

> “Module” has two meanings in this project: a **JavaScript module** (any `.js` file, this page) and an **exercise module** such as Match Word (a folder in `modules/`, see [Module-Contract](Module-Contract)).

## MVC – the same pattern everywhere

```
user action ─▶ component callback ─▶ Controller ─▶ Model ──'change'──▶ View ─▶ re-render components
                                         │
                                         └─▶ api.js ─▶ PHP API
```

- **Models** hold state, extend `EventEmitter`, emit `'change'`, and never touch the DOM.
- **Views** mount a template, subscribe to models, and render components into the template's slots inside `preserveFocus()`. They don't change models.
- **Controllers** create models and views, pass callback props (handlers) to the views, call the API, and change the models.
- **Components** never import models, controllers or `api.js`.
- Text fields update models **silently** (no `'change'`), so typing never re-renders the field; adding, removing, moving and saving emit `'change'`.
- A slot owned by someone else (the running exercise module in the player, the module editor in the admin) is never re-rendered by the view around it.

---

# Shared core

Used by the player, the admin and modules. No DOM rendering except `dom.js` helpers.

### EventEmitter
**File:** [`shared/js/core/EventEmitter.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/shared/js/core/EventEmitter.js) · **Exports:** `EventEmitter` (class)

Minimal pub/sub. Models extend this and emit 'change'.

| Member | Kind | Description |
|---|---|---|
| `on(event, fn)` | method |  |
| `emit(event, payload)` | method |  |


### api
**File:** [`shared/js/core/api.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/shared/js/core/api.js) · **Exports:** `SITE_ROOT`, `ApiError` (class), `siteUrl`, `api` · **Extends:** `Error`

Talks to the PHP API in /api. Used by the player, the admin and module editors.
The API's address is worked out from this file's own URL, so the site also works in a sub-folder.

An error response from the API: `{ error: { code, message, details? } }`.

| Export | Description |
|---|---|
| `SITE_ROOT` | The site root (the folder with play.html), e.g. https://example.dk/ or https://example.dk/learning-lab/. |
| `siteUrl(path)` | Turn a path from a config ("media/x.png", "modules/match-word/…") into a full URL. |

| Member | Kind | Description |
|---|---|---|
| `constructor(status, code, message, details)` | method |  |


### difficulty
**File:** [`shared/js/core/difficulty.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/shared/js/core/difficulty.js) · **Exports:** `DIFFICULTIES`, `difficultyLabel`

| Export | Description |
|---|---|
| `DIFFICULTIES` | The four difficulty levels of an assignment, easiest first. The value is what the API stores; the label is always shown next to the colour, so the level never depends on colour alone. |


### dom
**File:** [`shared/js/core/dom.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/shared/js/core/dom.js) · **Exports:** `el`, `mount`, `getSlot`, `preserveFocus`

| Export | Description |
|---|---|
| `el(tag, attrs = {}, ...children)` | Create a DOM element. |
| `mount(parent, ...children)` | Replace all children of `parent` with `children`. |
| `getSlot` | Find a named slot (`data-slot="name"`) in a template. |
| `preserveFocus(render)` | Re-render without losing the user's place: remembers which element (by id) had focus and where the text cursor was, runs `render`, then puts focus and cursor back. |


# Player

`play.html` → `player/js/main.js`. Reads `?a=` / `?c=&i=`, loads the assignment or course from the public API and mounts the module. See [Architecture](Architecture#player).

### main
**File:** [`player/js/main.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/player/js/main.js)

**Uses:** `PlayerController`

### moduleContext
**File:** [`player/js/moduleContext.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/player/js/moduleContext.js) · **Exports:** `createModuleContext`

| Export | Description |
|---|---|
| `createModuleContext(assignment, coursePublicId)` | Returns {ModuleContext} |

**Uses:** `api`, `siteUrl`

### moduleLoader
**File:** [`player/js/moduleLoader.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/player/js/moduleLoader.js) · **Exports:** `loadModule`

| Export | Description |
|---|---|
| `loadModule(key, { editor = false } = {})` | Returns {Promise<{manifest: Object, player: Object, schema: Object, editor?: Object}>} |

**Uses:** `SITE_ROOT`

### PlayerModel
**File:** [`player/js/models/PlayerModel.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/player/js/models/PlayerModel.js) · **Exports:** `PlayerModel` (class) · **Extends:** `EventEmitter` · **Emits:** `'change'`

What the player shows: one assignment, or a course and the index of its current assignment.
Emits 'change'.

| Member | Kind | Description |
|---|---|---|
| `status` | field | {'loading'\|'ready'\|'error'} |
| `error` | field | {{title: string, text?: string}\|null} |
| `course` | field | {{publicId: string, title: string, status: string, items: Object[]}\|null} |
| `index` | field | 0-based index of the current course item |
| `assignment` | field | {Object\|null} the current assignment from the public API |
| `setLoading()` | method |  |
| `setError(title, text)` | method |  |
| `setCourse(course)` | method |  |
| `setIndex(index)` | method |  |
| `setAssignment(assignment)` | method |  |
| `items` | getter |  |
| `currentItem` | getter |  |

**Uses:** `EventEmitter`

### PlayerView
**File:** [`player/js/views/PlayerView.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/player/js/views/PlayerView.js) · **Exports:** `PlayerView` (class)

Renders the header and the loading/error message from PlayerModel.
The `module` slot is never re-rendered here: the running module owns it.

| Member | Kind | Description |
|---|---|---|
| `constructor(root, model, handlers)` | method |  |
| `render()` | method |  |

**Listens to:** `model` `'change'`

**Uses:** `mount`, `getSlot`, `Message`, `PlayerLayout`, `CourseNav`, `PreviewNotice`

### PlayerController
**File:** [`player/js/controllers/PlayerController.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/player/js/controllers/PlayerController.js) · **Exports:** `PlayerController` (class)

Reads the URL, loads the assignment or course from the public API, and mounts the right module.

```
  play.html?a=<assignment publicId>
  play.html?c=<course publicId>            first assignment of the course
  play.html?c=<course publicId>&i=<n>     assignment n (1-based) of the course
```

| Member | Kind | Description |
|---|---|---|
| `constructor(root)` | method |  |
| `init()` | method |  |

**Uses:** `api`, `ApiError`, `PlayerModel`, `PlayerView`, `loadModule`, `createModuleContext`

# Admin

`admin/index.html` → `admin/js/main.js`. A single-page app with a hash router (`#/assignments`, `#/courses/3`, …). One controller per page. See [Architecture](Architecture#admin).

### debounce
**File:** [`admin/js/debounce.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/debounce.js) · **Exports:** `debounce`

| Export | Description |
|---|---|
| `debounce(fn, ms)` | Call `fn` only after `ms` without new calls (e.g. while typing in a search field). Not a component. |


### format
**File:** [`admin/js/format.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/format.js) · **Exports:** `formatDate`, `formatEdited`

Date and text formatting for the admin. Not a component.

| Export | Description |
|---|---|
| `formatDate(iso)` | "2026-11-16T09:30:00Z" → "16 Nov 2026, 10:30" in the browser's language and time zone. |
| `formatEdited(person, iso)` | "Bo, 16 Nov 2026, 10:30" |


### main
**File:** [`admin/js/main.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/main.js)

**Uses:** `AppController`

### options
**File:** [`admin/js/options.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/options.js) · **Exports:** `DIFFICULTY_OPTIONS`, `STATUS_OPTIONS`, `STATUS_HINT`

| Export | Description |
|---|---|
| `DIFFICULTY_OPTIONS` | Select options shared by several admin organisms. Not a component. |
| `STATUS_HINT` | Shown under every status field. |

**Uses:** `DIFFICULTIES`

### router
**File:** [`admin/js/router.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/router.js) · **Exports:** `Router` (class)

Hash router for the admin: #/assignments, #/assignments/12, … Not a component.
A page can refuse to be left (unsaved changes) through `guard`.

| Member | Kind | Description |
|---|---|---|
| `guard` | field | {(() => boolean)\|null} return false to stay on the page |
| `constructor(onRoute)` | method |  |
| `start()` | method |  |
| `go(hash)` | method | Go to a hash like '#/assignments/3'. |
| `forceGo(hash)` | method | Leave the page without asking (e.g. after deleting). |


### FormModel
**File:** [`admin/js/models/FormModel.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/models/FormModel.js) · **Exports:** `FormModel` (class) · **Extends:** `EventEmitter` · **Emits:** `'change'`

Values of a small form (login, new assignment, user, profile), plus busy and error state.
Typing updates values silently, so the form isn't re-rendered on every keystroke. Emits 'change'.

| Member | Kind | Description |
|---|---|---|
| `busy` | field |  |
| `error` | field | {string\|null} |
| `open` | field | {boolean} whether the form is shown (for forms that open in a panel) |
| `constructor(values = {})` | method |  |
| `set(field, value, { silent = true } = {})` | method |  |
| `show(values = this.initial)` | method | Open the form with these values (or the initial ones). |
| `hide()` | method |  |
| `setBusy(busy)` | method |  |
| `setError(message)` | method |  |

**Uses:** `EventEmitter`

### ListModel
**File:** [`admin/js/models/ListModel.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/models/ListModel.js) · **Exports:** `ListModel` (class) · **Extends:** `EventEmitter` · **Emits:** `'change'`

A list from the API (assignments, courses, users, modules) and its filters. Emits 'change'.
Filters are sent as query parameters; empty filters are left out.

| Member | Kind | Description |
|---|---|---|
| `items` | field | {Object[]} |
| `loading` | field |  |
| `error` | field | {string\|null} |
| `constructor(path, key, filters = {})` | method |  |
| `load()` | method |  |
| `setFilter(name, value)` | method | Change one filter. Call load() afterwards. |

**Uses:** `EventEmitter`, `api`

### RecordModel
**File:** [`admin/js/models/RecordModel.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/models/RecordModel.js) · **Exports:** `RecordModel` (class) · **Extends:** `EventEmitter` · **Emits:** `'change'`

The assignment or course being edited: its data, whether it has unsaved changes,
and the save state. Emits 'change' (not on every keystroke – see set()).

| Member | Kind | Description |
|---|---|---|
| `record` | field | {Object\|null} |
| `status` | field | {'loading'\|'ready'\|'error'} |
| `dirty` | field |  |
| `saving` | field |  |
| `error` | field | {string\|null} load or save error |
| `fieldErrors` | field | {Object<string, string>} field → message from the API |
| `conflict` | field | {{updatedBy: string, updatedAt: string}\|null} set when someone else saved first |
| `validation` | field | {string[]} problems found by the module's schema.validate(); block publishing |
| `load(record)` | method |  |
| `fail(message)` | method |  |
| `set(field, value, { silent = false } = {})` | method | Change one field. Text fields pass silent so the page isn't re-rendered while typing; 'change' is still emitted the first time the record becomes dirty (to show "Unsaved changes"). |
| `touch()` | method | Re-render after a change made directly on `record` (e.g. reordering a list). |
| `setValidation(messages)` | method | Emits only when the list of problems changed. |
| `setSaving(saving)` | method |  |
| `setSaveError(message, { fieldErrors = {}, conflict = null } = {})` | method | A save failed. |

**Uses:** `EventEmitter`

### SessionModel
**File:** [`admin/js/models/SessionModel.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/models/SessionModel.js) · **Exports:** `SessionModel` (class) · **Extends:** `EventEmitter` · **Emits:** `'change'`

Who is logged in. Keeps the CSRF token in the API client up to date. Emits 'change'.

| Member | Kind | Description |
|---|---|---|
| `user` | field | {{id: number, name: string, email: string, role: 'teacher'\|'admin'}\|null} |
| `setupNeeded` | field | true while there are no users at all (first-time setup) |
| `status` | field | {'unknown'\|'anonymous'\|'authenticated'} |
| `load()` | method |  |
| `login(email, password)` | method |  |
| `setup(values)` | method |  |
| `logout()` | method |  |
| `setUser(user)` | method | After the teacher changed their own name or email. |
| `isAdmin` | getter |  |

**Uses:** `EventEmitter`, `api`

### AssignmentEditView
**File:** [`admin/js/views/AssignmentEditView.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/views/AssignmentEditView.js) · **Exports:** `AssignmentEditView` (class)

The assignment edit page. Renders the header, the platform fields and the side panel from a RecordModel.
The `body` slot belongs to the module's editor and is never re-rendered here.

| Member | Kind | Description |
|---|---|---|
| `constructor(slot, model, helpers, handlers)` | method |  |
| `render()` | method |  |

**Listens to:** `model` `'change'`

**Uses:** `el`, `mount`, `getSlot`, `preserveFocus`, `Button`, `Icon`, `DifficultyBadge`, `Message`, `EditLayout`, `PageHeader`, `MetaList`, `ErrorList`, `AssignmentMetaForm`, `EmbedPanel`, `StatusBadge`, `Link`, `formatEdited`

### AssignmentListView
**File:** [`admin/js/views/AssignmentListView.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/views/AssignmentListView.js) · **Exports:** `AssignmentListView` (class), `STATUS_FILTER`, `authorOptions`

The assignments page: filters, the table, and the "new assignment" panel.

| Export | Description |
|---|---|
| `authorOptions(users)` | "Everyone", "Mine", then each teacher. |

| Member | Kind | Description |
|---|---|---|
| `constructor(slot, models, handlers)` | method | users: import('../models/ListModel.js').ListModel, form: import('../models/FormModel.js').FormModel}} models |
| `render()` | method |  |

**Listens to:** `model` `'change'`

**Uses:** `el`, `mount`, `getSlot`, `preserveFocus`, `Button`, `Icon`, `DifficultyBadge`, `DIFFICULTIES`, `ListLayout`, `PageHeader`, `ListFilters`, `DataTable`, `NewAssignmentForm`, `StatusBadge`, `Link`, `formatEdited`

### CourseEditView
**File:** [`admin/js/views/CourseEditView.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/views/CourseEditView.js) · **Exports:** `CourseEditView` (class)

The course edit page: fields, sharing, the ordered assignment list and the picker to add more.

| Member | Kind | Description |
|---|---|---|
| `constructor(slot, models, helpers, handlers)` | method | picker: import('../models/FormModel.js').FormModel}} models |
| `render()` | method |  |

**Listens to:** `model` `'change'`

**Uses:** `el`, `mount`, `getSlot`, `preserveFocus`, `Button`, `Icon`, `Message`, `EditLayout`, `PageHeader`, `MetaList`, `CourseMetaForm`, `CourseItemList`, `AssignmentPicker`, `EmbedPanel`, `StatusBadge`, `Link`, `formatEdited`

### CourseListView
**File:** [`admin/js/views/CourseListView.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/views/CourseListView.js) · **Exports:** `CourseListView` (class)

The courses page: filters, the table, and the "new course" panel.

| Member | Kind | Description |
|---|---|---|
| `constructor(slot, models, handlers)` | method |  |
| `render()` | method |  |

**Listens to:** `model` `'change'`

**Uses:** `el`, `mount`, `getSlot`, `preserveFocus`, `Button`, `Icon`, `ListLayout`, `PageHeader`, `ListFilters`, `DataTable`, `NewCourseForm`, `StatusBadge`, `Link`, `formatEdited`, `STATUS_FILTER`, `authorOptions`

### LoginView
**File:** [`admin/js/views/LoginView.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/views/LoginView.js) · **Exports:** `LoginView` (class)

Renders the login form, or the first-time setup form, from a FormModel.

| Member | Kind | Description |
|---|---|---|
| `constructor(slot, form, mode, handlers)` | method |  |
| `render()` | method |  |

**Listens to:** `form` `'change'`

**Uses:** `mount`, `preserveFocus`, `AuthForm`

### ProfileView
**File:** [`admin/js/views/ProfileView.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/views/ProfileView.js) · **Exports:** `ProfileView` (class)

"Your profile": name, email and password of the logged-in teacher.

| Member | Kind | Description |
|---|---|---|
| `constructor(slot, form, handlers)` | method |  |
| `render()` | method |  |

**Listens to:** `form` `'change'`

**Uses:** `mount`, `preserveFocus`, `PageHeader`, `ProfileForm`

### ShellView
**File:** [`admin/js/views/ShellView.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/views/ShellView.js) · **Exports:** `ShellView` (class)

The frame around every admin page: AdminLayout with the AppHeader when logged in,
CenteredLayout for login and setup. Pages render into `main`. Also shows toasts.

| Member | Kind | Description |
|---|---|---|
| `constructor(root, session, handlers)` | method |  |
| `page(layout, section = this.#section)` | method | Prepare an empty page area and return it. |
| `renderHeader()` | method |  |
| `toast(message, variant = 'success')` | method |  |

**Listens to:** `session` `'change'`

**Uses:** `mount`, `getSlot`, `preserveFocus`, `AdminLayout`, `CenteredLayout`, `AppHeader`, `Toast`

### UserListView
**File:** [`admin/js/views/UserListView.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/views/UserListView.js) · **Exports:** `UserListView` (class)

The users page (administrators only): the list of teachers and the add/edit form.

| Member | Kind | Description |
|---|---|---|
| `constructor(slot, models, myId, handlers)` | method |  |
| `render()` | method |  |

**Listens to:** `model` `'change'`

**Uses:** `el`, `mount`, `getSlot`, `preserveFocus`, `Button`, `Icon`, `ListLayout`, `PageHeader`, `DataTable`, `UserForm`, `formatDate`

### AppController
**File:** [`admin/js/controllers/AppController.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/controllers/AppController.js) · **Exports:** `AppController` (class)

Starts the admin: checks the session, shows login or the requested page, and switches pages on navigation.

| Member | Kind | Description |
|---|---|---|
| `constructor(root)` | method |  |
| `init()` | method |  |

**Listens to:** `session` `'change'`

**Uses:** `api`, `SITE_ROOT`, `loadModule`, `SessionModel`, `ListModel`, `ShellView`, `Router`, `LoginController`, `AssignmentListController`, `AssignmentEditController`, `CourseListController`, `CourseEditController`, `UserListController`, `ProfileController`

### AssignmentEditController
**File:** [`admin/js/controllers/AssignmentEditController.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/controllers/AssignmentEditController.js) · **Exports:** `AssignmentEditController` (class)

Editing one assignment. The platform fields are edited here; the module's own data is edited by the
module's editor.js, which runs in the page's `body` slot and reports every change through onChange.

| Member | Kind | Description |
|---|---|---|
| `constructor(slot, ctx, id)` | method |  |
| `canLeave()` | method | Ask before leaving with unsaved changes. |
| `destroy()` | method |  |
| `init()` | method |  |

**Uses:** `RecordModel`, `AssignmentEditView`, `api`, `siteUrl`

### AssignmentListController
**File:** [`admin/js/controllers/AssignmentListController.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/controllers/AssignmentListController.js) · **Exports:** `AssignmentListController` (class)

The assignments list: filtering, and creating a new assignment from a module's createConfig().

| Member | Kind | Description |
|---|---|---|
| `constructor(slot, ctx)` | method |  |
| `init()` | method |  |

**Uses:** `ListModel`, `FormModel`, `AssignmentListView`, `api`, `debounce`

### CourseEditController
**File:** [`admin/js/controllers/CourseEditController.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/controllers/CourseEditController.js) · **Exports:** `CourseEditController` (class)

Editing one course: its fields and the ordered list of assignments (from any module).

| Member | Kind | Description |
|---|---|---|
| `constructor(slot, ctx, id)` | method |  |
| `canLeave()` | method |  |
| `destroy()` | method |  |
| `init()` | method |  |

**Uses:** `RecordModel`, `ListModel`, `FormModel`, `CourseEditView`, `api`

### CourseListController
**File:** [`admin/js/controllers/CourseListController.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/controllers/CourseListController.js) · **Exports:** `CourseListController` (class)

The courses list: filtering, and creating a new (empty, draft) course.

| Member | Kind | Description |
|---|---|---|
| `constructor(slot, ctx)` | method |  |
| `init()` | method |  |

**Uses:** `ListModel`, `FormModel`, `CourseListView`, `api`, `debounce`

### LoginController
**File:** [`admin/js/controllers/LoginController.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/controllers/LoginController.js) · **Exports:** `LoginController` (class)

Login, or first-time setup when there are no users yet.

| Member | Kind | Description |
|---|---|---|
| `constructor(slot, ctx)` | method |  |
| `init()` | method |  |

**Uses:** `FormModel`, `LoginView`

### ProfileController
**File:** [`admin/js/controllers/ProfileController.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/controllers/ProfileController.js) · **Exports:** `ProfileController` (class)

The logged-in teacher's own name, email and password.

| Member | Kind | Description |
|---|---|---|
| `constructor(slot, ctx)` | method |  |
| `init()` | method |  |

**Uses:** `FormModel`, `ProfileView`, `api`

### UserListController
**File:** [`admin/js/controllers/UserListController.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/controllers/UserListController.js) · **Exports:** `UserListController` (class)

Users page (administrators only): add teachers, edit them, reset passwords, deactivate.

| Member | Kind | Description |
|---|---|---|
| `constructor(slot, ctx)` | method |  |
| `init()` | method |  |

**Uses:** `ListModel`, `FormModel`, `UserListView`, `api`

# Match Word

The first module. Entry points `player.js`, `editor.js` and `schema.js` follow the [Module-Contract](Module-Contract#match-word).

### editor
**File:** [`modules/match-word/editor.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/modules/match-word/editor.js) · **Exports:** `mountEditor`

Match Word – editor entry point, used by the teacher admin (module contract: see the Module-Contract wiki page).

| Export | Description |
|---|---|
| `mountEditor(root, config, ctx)` | listMedia: () => Promise<{src: string, name: string}[]>, assetUrl: (path: string) => string}} ctx |

**Uses:** `EditorController`

### player
**File:** [`modules/match-word/player.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/modules/match-word/player.js) · **Exports:** `mount`

Match Word – player entry point (module contract: see the Module-Contract wiki page).
The player calls mount() with a config that has already been migrated by schema.js.

| Export | Description |
|---|---|
| `mount(root, config, ctx)` | Returns {{destroy: () => void}} |

**Uses:** `AppController`

### schema
**File:** [`modules/match-word/schema.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/modules/match-word/schema.js) · **Exports:** `SCHEMA_VERSION`, `createConfig`, `migrate`, `validate`, `newId`

Match Word – the format of an assignment's config, and how to upgrade old configs.
Part of the module contract (see the Module-Contract wiki page).

Config, schemaVersion 1:
```
{
  instructions:  string,                        // shown above the terms
  allowOwnImage: boolean,                       // students may paste/drop their own screenshot
  images:   [{ title: string, src: string }],   // src relative to the site root, e.g. "media/k3f9xq2mzt.png"
  subjects: [{ id: string, name: string,
               terms: [{ id: string, term: string, explanation: string }] }]
}
```
Term ids are unique across all subjects.

| Export | Description |
|---|---|
| `createConfig()` | A new assignment's config. |
| `migrate(config, fromVersion = SCHEMA_VERSION)` | Upgrade a stored config to SCHEMA_VERSION and fill in missing fields. Add one step per version here when the format changes; never change old steps. |
| `validate(config)` | Problems that stop the assignment from working. An empty list means it can be published. |
| `newId(prefix)` | A short random id for new subjects and terms. |

**Uses:** `DEFAULT_CONFIG`

### defaultConfig
**File:** [`modules/match-word/js/defaultConfig.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/modules/match-word/js/defaultConfig.js) · **Exports:** `DEFAULT_CONFIG`

| Export | Description |
|---|---|
| `DEFAULT_CONFIG` | The config a new Match Word assignment starts with: the two example screenshots and the HTML, CSS and UX/UI terms from the proof of concept. Teachers edit it from there. Same format as schema.js describes (schemaVersion 1). |


### EditorModel
**File:** [`modules/match-word/js/models/EditorModel.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/modules/match-word/js/models/EditorModel.js) · **Exports:** `EditorModel` (class) · **Extends:** `EventEmitter` · **Emits:** `'change'`, `'edit'`

The config being edited in the admin. Typing in a text field updates it silently ('input');
adding, removing and moving things emits 'change' so the editor re-renders. Both emit 'edit',
which the controller passes on to the admin.

| Member | Kind | Description |
|---|---|---|
| `library` | field | {{src: string, name: string}[]} uploaded images teachers can reuse |
| `uploading` | field |  |
| `uploadError` | field | {string\|null} |
| `constructor(config)` | method |  |
| `setText(path, value)` | method | Set a value by path, e.g. setText(['subjects', 0, 'terms', 2, 'term'], '<nav>'). No re-render. |
| `setAllowOwnImage(value)` | method |  |
| `addImage(image)` | method |  |
| `move(list, index, direction)` | method | Move or remove an item in a list (images, subjects, or one subject's terms). |
| `remove(list, index)` | method |  |
| `addSubject()` | method |  |
| `addTerm(subjectIndex)` | method |  |
| `setLibrary(items)` | method |  |
| `setUploading(uploading, error = null)` | method |  |

**Uses:** `EventEmitter`, `newId`

### ScreenshotModel
**File:** [`modules/match-word/js/models/ScreenshotModel.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/modules/match-word/js/models/ScreenshotModel.js) · **Exports:** `ScreenshotModel` (class) · **Extends:** `EventEmitter` · **Emits:** `'change'`

The current screenshot (pasted blob or one of the assignment's images) and the list of images.
Emits 'change' when the image or the list changes.

| Member | Kind | Description |
|---|---|---|
| `manifest` | field | {{title: string, src: string}[]} the assignment's images, src as full URLs |
| `src` | field |  |
| `assetSrc` | field | src of the selected assignment image, or null for a pasted image |
| `setManifest(images)` | method | Set the assignment's images and show the first one. |
| `setFromBlob(blob)` | method | Use a pasted/dropped image file. |
| `setFromAsset(src)` | method | Use one of the assignment's images. Empty string clears the image. |
| `destroy()` | method | Free the pasted image's object URL (call when the module is unmounted). |

**Uses:** `EventEmitter`

### StickerModel
**File:** [`modules/match-word/js/models/StickerModel.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/modules/match-word/js/models/StickerModel.js) · **Exports:** `StickerModel` (class) · **Extends:** `EventEmitter` · **Emits:** `'change'`

Stickers placed on the current screenshot. Not persisted. Emits 'change'.

| Member | Kind | Description |
|---|---|---|
| `stickers` | field | {Sticker[]} |
| `add(term, x, y)` | method |  |
| `move(id, x, y)` | method |  |
| `remove(id)` | method |  |
| `clear()` | method |  |

**Uses:** `EventEmitter`

### TermsModel
**File:** [`modules/match-word/js/models/TermsModel.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/modules/match-word/js/models/TermsModel.js) · **Exports:** `TermsModel` (class) · **Extends:** `EventEmitter` · **Emits:** `'change'`

Subjects and their technical terms (from the assignment config), and which subject is active.
Emits 'change' when the subjects are set or the active subject changes.

| Member | Kind | Description |
|---|---|---|
| `subjects` | field |  |
| `activeSubjectId` | field |  |
| `setSubjects(subjects)` | method |  |
| `setSubject(id)` | method |  |
| `activeSubject` | getter |  |
| `activeTerms` | getter |  |
| `findTerm(termId)` | method | Look up a term across all subjects. |

**Uses:** `EventEmitter`

### AppView
**File:** [`modules/match-word/js/views/AppView.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/modules/match-word/js/views/AppView.js) · **Exports:** `AppView` (class)

Mounts the WorkspaceLayout template and creates one view per slot.

| Member | Kind | Description |
|---|---|---|
| `constructor(root, { terms, screenshot, stickers }, options, handlers)` | method |  |
| `render()` | method |  |

**Uses:** `mount`, `getSlot`, `WorkspaceLayout`, `SidebarView`, `ToolbarView`, `StageView`

### EditorView
**File:** [`modules/match-word/js/views/EditorView.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/modules/match-word/js/views/EditorView.js) · **Exports:** `EditorView` (class)

Renders the Match Word editor from EditorModel. Re-renders on 'change' (not while typing).

| Member | Kind | Description |
|---|---|---|
| `constructor(root, model, assetUrl, handlers)` | method |  |
| `render()` | method |  |

**Listens to:** `model` `'change'`

**Uses:** `mount`, `getSlot`, `preserveFocus`, `EditorLayout`, `EditorGeneral`, `EditorImages`, `EditorSubjects`

### SidebarView
**File:** [`modules/match-word/js/views/SidebarView.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/modules/match-word/js/views/SidebarView.js) · **Exports:** `SidebarView` (class)

Renders the Sidebar organism from TermsModel.

| Member | Kind | Description |
|---|---|---|
| `constructor(slot, terms, options, handlers)` | method |  |
| `showError(message)` | method |  |
| `render()` | method |  |

**Listens to:** `terms` `'change'`

**Uses:** `mount`, `Sidebar`

### StageView
**File:** [`modules/match-word/js/views/StageView.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/modules/match-word/js/views/StageView.js) · **Exports:** `StageView` (class)

Renders the Stage organism. The image is only replaced when its src changes;
sticker changes re-render just the sticker layer, so scroll position is kept.

| Member | Kind | Description |
|---|---|---|
| `constructor(slot, screenshot, stickers, options, handlers)` | method | onStickerPointerDown: Function, onStickerKeyDown: Function, onStickerRemove: Function}} handlers |
| `canvas` | getter | The positioned wrapper around the image; sticker % are relative to it. |
| `scroller` | getter | The scroll container. |
| `snapshot()` | method | PNG of the image with its stickers, as currently shown. |
| `setDropActive(active)` | method |  |
| `render()` | method |  |
| `renderStickers()` | method |  |

**Listens to:** `screenshot` `'change'`, `stickers` `'change'`

**Uses:** `mount`, `Stage`, `Sticker`, `renderSnapshot`

### ToolbarView
**File:** [`modules/match-word/js/views/ToolbarView.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/modules/match-word/js/views/ToolbarView.js) · **Exports:** `ToolbarView` (class)

Renders the Toolbar organism from ScreenshotModel and StickerModel.

| Member | Kind | Description |
|---|---|---|
| `constructor(slot, screenshot, stickers, options, handlers)` | method |  |
| `setCopyState(state)` | method | Show copy progress/result on the copy button. Result states reset to 'idle' after a moment. |
| `showNotice(message)` | method | Show a short message in the toolbar (e.g. why a paste failed). Clears itself after a while. |
| `copyState` | getter |  |
| `render()` | method |  |

**Listens to:** `screenshot` `'change'`, `stickers` `'change'`

**Uses:** `mount`, `Toolbar`

### snapshot
**File:** [`modules/match-word/js/views/snapshot.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/modules/match-word/js/views/snapshot.js) · **Exports:** `renderSnapshot`

| Export | Description |
|---|---|
| `renderSnapshot(canvasEl)` | Draw the screenshot and its stickers onto a <canvas> and return it as a PNG blob. Renders at the image's natural resolution. Sticker size, position, colors, font, border, radius and shadow are read from the rendered DOM (getComputedStyle), so the snapshot looks like the screen and keeps following the design tokens. |


### AppController
**File:** [`modules/match-word/js/controllers/AppController.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/modules/match-word/js/controllers/AppController.js) · **Exports:** `AppController` (class)

Creates models and views for one assignment, connects them, and handles app-level input
(paste, image choice). Created by player.js; `destroy()` removes everything it added to the page.

| Member | Kind | Description |
|---|---|---|
| `constructor(root, config, ctx)` | method |  |
| `init()` | method |  |
| `destroy()` | method | Remove listeners and free memory. The player empties the root element afterwards. |

**Listens to:** `stickers` `'change'`

**Uses:** `TermsModel`, `ScreenshotModel`, `StickerModel`, `AppView`, `DragController`

### DragController
**File:** [`modules/match-word/js/controllers/DragController.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/modules/match-word/js/controllers/DragController.js) · **Exports:** `DragController` (class)

Handles all drag interactions:
 - HTML5 drag of a term chip from the sidebar → new sticker on drop
 - dropping an image file on the stage → new screenshot
 - pointer-event moves of existing stickers (mouse + touch)
 - keyboard: place a term with Enter, move stickers with arrow keys, remove with Delete

| Member | Kind | Description |
|---|---|---|
| `constructor({ terms, stickers }, getStageView, onImageFile)` | method |  |
| `handlers` | getter | Handlers for the views. Arrow functions keep `this` bound. |


### EditorController
**File:** [`modules/match-word/js/controllers/EditorController.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/modules/match-word/js/controllers/EditorController.js) · **Exports:** `EditorController` (class)

The Match Word editor in the admin. Turns editor actions into EditorModel changes and reports
every change to the admin through ctx.onChange(config).

| Member | Kind | Description |
|---|---|---|
| `constructor(root, config, ctx)` | method | listMedia: () => Promise<{src: string, name: string}[]>, assetUrl: (path: string) => string}} ctx |
| `init()` | method |  |

**Listens to:** `m` `'edit'`

**Uses:** `EditorModel`, `EditorView`, `DEFAULT_CONFIG`
