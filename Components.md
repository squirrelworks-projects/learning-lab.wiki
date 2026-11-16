# Components

The UI is built with **atomic design**, the same way in the shared code, the player, the admin and every module. Every component file must be documented on this page by its path (the coverage check enforces it). This page is the reference; the props tables are kept identical to each file's JSDoc header.

| Level | Folder | Class prefix | Rule |
|---|---|---|---|
| Atom | `components/atoms/` | `.a-` | Smallest building block. Uses no other components (except `Icon`). |
| Molecule | `components/molecules/` | `.m-` | A small group of atoms with one job. |
| Organism | `components/organisms/` | `.o-` | A distinct section of the UI, built from molecules and atoms. |
| Template | `components/templates/` | `.t-` | Layout only: named slots (`data-slot`), no content. Views render into the slots. |

There is no “page” level: views put organisms into a template's slots.

## Component contract

```js
export function ComponentName(props) { /* … */ return element; }
```

- **Pure function:** `props → HTMLElement`, built with `el()` from [`shared/js/core/dom.js`](Modules#dom).
- **No model access.** Components never import models, controllers or `api.js`. Data comes in through props; user actions go out through callback props (`onChange`, `onClick`, …).
- **Re-render by replacing.** Views call the component again and swap the element with `mount()`, wrapped in `preserveFocus()` so typing and keyboard focus survive.
- **Ids for focus.** Controls that keep focus across re-renders have a stable `id`.
- **BEM classes:** `.{prefix}-{block}__{element}--{modifier}`, e.g. `.a-sticker__remove`, `.o-stage--drop-active`. Module editor classes add the module's short name (`.o-mw-subject`).
- **Tokens only** in CSS (see [Design-Tokens](Design-Tokens)). CSS goes in the file for the component's level in the same area.
- **Reuse before creating.** Look through the Shared section first. A component used by more than one area belongs in `shared/`.
- Every component file starts with a JSDoc header with the same props as this page.

## Where components live

| Area | Folder | Who uses it |
|---|---|---|
| Shared | `shared/js/components/` | Used by the player, the admin and modules. CSS: `shared/css/atoms.css`, `shared/css/molecules.css`. |
| Player | `player/js/components/` | Only in `play.html`. CSS: `player/css/<level>.css`. |
| Admin | `admin/js/components/` | Only in the teacher admin. CSS: `admin/css/<level>.css`. |
| Match Word module | `modules/match-word/components/` | Only in the Match Word module (player and editor). CSS: `modules/match-word/css/<level>.css`. |

---

# Shared

Used by the player, the admin and modules. CSS: `shared/css/atoms.css`, `shared/css/molecules.css`.

## Shared atoms

### Button
**File:** [`shared/js/components/atoms/Button.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/shared/js/components/atoms/Button.js) · **Returns:** `HTMLButtonElement`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `label` | `string` | no | – | visible text |
| `variant` | `'primary'\|'ghost'\|'icon'\|'danger'` | no | `'primary'` |  |
| `icon` | `Element` | no | – | optional Icon atom placed before the label |
| `ariaLabel` | `string` | no | – | required when variant is 'icon' |
| `disabled` | `boolean` | no | `false` |  |
| `id` | `string` | no | – | lets a view restore focus after re-rendering |
| `type` | `'button'\|'submit'` | no | `'button'` |  |
| `title` | `string` | no | – | native tooltip |
| `onClick` | `(e: MouseEvent) => void` | no | – |  |

**Classes:** `.a-button`, `.a-button--*`, `.a-button__label`

**Tokens:** `--color-border`, `--color-brand`, `--color-brand-contrast`, `--color-brand-hover`, `--color-danger`, `--color-surface-muted`, `--color-text`, `--color-text-muted`, `--duration-fast`, `--font-size-sm`, `--font-weight-bold`, `--radius-md`, `--space-2`, `--space-4`

**CSS:** `shared/css/atoms.css`

**Accessibility:** Native `<button>`. Icon-only buttons must pass `ariaLabel`. Not disabled while busy when keyboard focus must stay on it.

```js
Button()
```

### Checkbox
A native checkbox with its label.

**File:** [`shared/js/components/atoms/Checkbox.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/shared/js/components/atoms/Checkbox.js) · **Returns:** `HTMLLabelElement`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `label` | `string` | yes | – |  |
| `checked` | `boolean` | no | `false` |  |
| `id` | `string` | no | – |  |
| `describedBy` | `string` | no | – |  |
| `onChange` | `(checked: boolean) => void` | no | – |  |

**Classes:** `.a-checkbox`, `.a-checkbox__input`, `.a-checkbox__label`

**Tokens:** `--color-brand`, `--font-size-sm`, `--space-2`, `--space-4`

**CSS:** `shared/css/atoms.css`

**Accessibility:** The whole label is clickable; native checkbox for keyboard and screen readers.

```js
Checkbox({ label })
```

### DifficultyBadge
Coloured pill with the level's name, e.g. a green "Easy". Always shows the text, so the level doesn't depend on colour alone.

**File:** [`shared/js/components/atoms/DifficultyBadge.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/shared/js/components/atoms/DifficultyBadge.js) · **Returns:** `HTMLSpanElement`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `difficulty` | `'green'\|'yellow'\|'red'\|'black'` | yes | – |  |
| `compact` | `boolean` | no | `false` | smaller, for lists |

**Classes:** `.a-difficulty`, `.a-difficulty--*`, `.a-difficulty--compact`, `.a-difficulty__dot`, `.a-difficulty__label`

**Tokens:** `--color-difficulty-black`, `--color-difficulty-black-text`, `--color-difficulty-green`, `--color-difficulty-green-text`, `--color-difficulty-red`, `--color-difficulty-red-text`, `--color-difficulty-yellow`, `--color-difficulty-yellow-text`, `--font-size-xs`, `--font-weight-bold`, `--line-height-tight`, `--radius-pill`, `--space-1`, `--space-2`, `--space-3`

**CSS:** `shared/css/atoms.css`

**Accessibility:** The level name is always written out, so the level never depends on colour alone. The dot is `aria-hidden`.

```js
DifficultyBadge({ difficulty })
```

### Icon
Small inline SVG icon that uses the current text color.

**File:** [`shared/js/components/atoms/Icon.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/shared/js/components/atoms/Icon.js) · **Returns:** `SVGElement`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `name` | `'close'\|'paste'\|'image'\|'trash'\|'copy'\|'check'\|'plus'\|'up'\|'down'\|'left'\|'right'\|'edit'\|'upload'\|'external'\|'logout'\|'list'` | yes | – |  |
| `className` | `string` | no | – |  |

**Classes:** `.a-icon`

**CSS:** `shared/css/atoms.css`

**Accessibility:** Always `aria-hidden="true"`. The parent provides the accessible text.

```js
Icon({ name })
```

### Select
Native dropdown.

**File:** [`shared/js/components/atoms/Select.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/shared/js/components/atoms/Select.js) · **Returns:** `HTMLSelectElement`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `options` | `{value: string, label: string}[]` | yes | – |  |
| `value` | `string` | no | – | selected value |
| `id` | `string` | no | – | for pairing with a <label> |
| `ariaLabel` | `string` | no | – | accessible name when there is no visible <label> |
| `onChange` | `(value: string) => void` | no | – |  |

**Classes:** `.a-select`

**Tokens:** `--color-border`, `--color-surface`, `--color-text`, `--font-size-sm`, `--radius-md`, `--space-2`, `--space-3`

**CSS:** `shared/css/atoms.css`

**Accessibility:** Native `<select>`. Pair with a `<label for>` (through `Field`) or pass `ariaLabel`.

```js
Select({ options })
```

### TextArea
Multi-line text field.

**File:** [`shared/js/components/atoms/TextArea.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/shared/js/components/atoms/TextArea.js) · **Returns:** `HTMLTextAreaElement`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `value` | `string` | no | `''` |  |
| `id` | `string` | no | – |  |
| `rows` | `number` | no | `3` |  |
| `placeholder` | `string` | no | – |  |
| `maxLength` | `number` | no | – |  |
| `describedBy` | `string` | no | – | id of a hint or error element |
| `ariaLabel` | `string` | no | – | accessible name when there is no visible <label> |
| `onInput` | `(value: string) => void` | no | – |  |

**Classes:** `.a-textarea`

**Tokens:** `--color-border`, `--color-surface`, `--color-text`, `--font-size-sm`, `--line-height-base`, `--radius-md`, `--space-2`, `--space-3`

**CSS:** `shared/css/atoms.css`

**Accessibility:** Pair with a label (`Field`) or pass `ariaLabel`.

```js
TextArea()
```

### TextInput
Single-line text field.

**File:** [`shared/js/components/atoms/TextInput.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/shared/js/components/atoms/TextInput.js) · **Returns:** `HTMLInputElement`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `value` | `string` | no | `''` |  |
| `id` | `string` | no | – | for pairing with a <label>, and for restoring focus after re-rendering |
| `type` | `'text'\|'email'\|'password'\|'search'\|'url'` | no | `'text'` |  |
| `name` | `string` | no | – |  |
| `placeholder` | `string` | no | – |  |
| `autocomplete` | `string` | no | – |  |
| `required` | `boolean` | no | `false` |  |
| `maxLength` | `number` | no | – |  |
| `invalid` | `boolean` | no | `false` | marks the field as invalid (aria-invalid) |
| `describedBy` | `string` | no | – | id of a hint or error element |
| `ariaLabel` | `string` | no | – | accessible name when there is no visible <label> |
| `onInput` | `(value: string) => void` | no | – | every keystroke |
| `onChange` | `(value: string) => void` | no | – | when the field loses focus after a change |

**Classes:** `.a-input`, `.a-input--invalid`

**Tokens:** `--color-border`, `--color-danger`, `--color-surface`, `--color-text`, `--font-size-sm`, `--radius-md`, `--space-2`, `--space-3`

**CSS:** `shared/css/atoms.css`

**Accessibility:** Pair with a label (`Field`) or pass `ariaLabel`. `invalid` sets `aria-invalid`; `describedBy` links a hint or error.

```js
TextInput()
```

## Shared molecules

### Field
A label above a form control, with an optional hint and error message. The control must have the same `id` as the field, so the label points to it.

**File:** [`shared/js/components/molecules/Field.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/shared/js/components/molecules/Field.js) · **Returns:** `HTMLDivElement`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `id` | `string` | yes | – | id of the control |
| `label` | `string` | yes | – |  |
| `control` | `Element` | yes | – | TextInput, TextArea, Select, … |
| `hint` | `string` | no | – | help text under the control (id `${id}-hint`) |
| `error` | `string` | no | – | error text under the control (id `${id}-error`, role="alert") |
| `inline` | `boolean` | no | `false` | label and control on one row |

**Classes:** `.m-field`, `.m-field--inline`, `.m-field--invalid`, `.m-field__error`, `.m-field__hint`, `.m-field__label`

**Tokens:** `--color-danger`, `--color-text-muted`, `--font-size-xs`, `--font-weight-bold`, `--space-1`, `--space-2`

**CSS:** `shared/css/molecules.css`

**Accessibility:** The label points at the control with `for`. Pass the hint id (`${id}-hint`) as the control's `describedBy`. Errors use `role="alert"`.

```js
Field({ id, label, control })
```

### Message
A box for loading, empty, info and error states.

**File:** [`shared/js/components/molecules/Message.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/shared/js/components/molecules/Message.js) · **Returns:** `HTMLDivElement`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `title` | `string` | yes | – |  |
| `text` | `string\|Node` | no | – |  |
| `variant` | `'info'\|'error'\|'loading'\|'success'` | no | `'info'` |  |
| `action` | `Node` | no | – | e.g. a Button |

**Classes:** `.m-message`, `.m-message--*`, `.m-message__action`, `.m-message__text`, `.m-message__title`

**Tokens:** `--color-border`, `--color-danger`, `--color-danger-surface`, `--color-success`, `--color-success-surface`, `--color-surface`, `--color-text-muted`, `--font-size-lg`, `--font-size-sm`, `--font-weight-bold`, `--radius-md`, `--size-paste-zone`, `--space-2`, `--space-6`, `--space-8`

**CSS:** `shared/css/molecules.css`

**Accessibility:** `role="alert"` for errors, `role="status"` otherwise, so screen readers announce it.

```js
Message({ title })
```

# Player

Only in `play.html`. CSS: `player/css/<level>.css`.

## Player molecules

### PreviewNotice
Slim bar telling a teacher that what they see is not published yet.

**File:** [`player/js/components/molecules/PreviewNotice.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/player/js/components/molecules/PreviewNotice.js) · **Returns:** `HTMLParagraphElement`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `text` | `string` | no | `'Preview – not published. Students can’t see this yet.'` |  |

**Classes:** `.m-preview-notice`

**Tokens:** `--color-difficulty-yellow`, `--color-difficulty-yellow-text`, `--font-size-xs`, `--font-weight-bold`, `--space-1`, `--space-4`

**CSS:** `player/css/molecules.css`

**Accessibility:** `role="status"`.

```js
PreviewNotice()
```

## Player organisms

### CourseNav
The course title, a list to jump to any assignment, the current assignment's difficulty, and previous/next buttons.

**File:** [`player/js/components/organisms/CourseNav.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/player/js/components/organisms/CourseNav.js) · **Returns:** `HTMLElement` · **Built from:** `Button`, `Icon`, `Select`, `DifficultyBadge`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `title` | `string` | yes | – | course title |
| `items` | `{title: string, difficulty: string}[]` | yes | – |  |
| `index` | `number` | yes | – | 0-based current item |
| `onSelect` | `(index: number) => void` | yes | – |  |

**Classes:** `.o-course-nav`, `.o-course-nav__controls`, `.o-course-nav__count`, `.o-course-nav__title`

**Tokens:** `--color-border`, `--color-surface`, `--color-text-muted`, `--font-size-sm`, `--font-weight-bold`, `--size-form`, `--space-2`, `--space-4`

**CSS:** `player/css/organisms.css`

**Accessibility:** A `<nav aria-label="Course">`. Previous/next are icon buttons with labels; focus stays on them after switching assignment.

```js
CourseNav({ title, items, index, onSelect })
```

## Player templates

### PlayerLayout
An optional header (course navigation, preview notice) above the module. Slots: `header`, `message` (loading and error states) and `module` (owned by the running module).

**File:** [`player/js/components/templates/PlayerLayout.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/player/js/components/templates/PlayerLayout.js) · **Returns:** `HTMLDivElement`

No props.

**Classes:** `.t-player`, `.t-player__header`, `.t-player__message`, `.t-player__module`

**CSS:** `player/css/templates.css`

```js
PlayerLayout()
```

# Admin

Only in the teacher admin. CSS: `admin/css/<level>.css`.

## Admin atoms

### Link
An internal (#/…) or external link.

**File:** [`admin/js/components/atoms/Link.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/components/atoms/Link.js) · **Returns:** `HTMLAnchorElement`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `href` | `string` | yes | – |  |
| `label` | `string\|Node` | yes | – |  |
| `icon` | `Element` | no | – | an Icon placed before the label |
| `variant` | `'text'\|'nav'\|'button'` | no | `'text'` | `button` looks like a ghost Button |
| `current` | `boolean` | no | `false` | marks the current page (aria-current) |
| `external` | `boolean` | no | `false` | opens in a new tab |

**Classes:** `.a-link`, `.a-link--*`

**Tokens:** `--color-border`, `--color-brand`, `--color-info-surface`, `--color-surface-muted`, `--color-text`, `--font-size-sm`, `--font-weight-bold`, `--radius-md`, `--space-1`, `--space-2`, `--space-3`, `--space-4`

**CSS:** `admin/css/atoms.css`

**Accessibility:** `current` sets `aria-current="page"`. External links get `rel="noopener"`.

```js
Link({ href, label })
```

### StatusBadge
The publishing status of an assignment or course.

**File:** [`admin/js/components/atoms/StatusBadge.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/components/atoms/StatusBadge.js) · **Returns:** `HTMLSpanElement`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `status` | `'draft'\|'published'\|'archived'` | yes | – |  |

**Classes:** `.a-status`, `.a-status--*`

**Tokens:** `--color-status-archived`, `--color-status-draft`, `--color-status-published`, `--font-size-xs`, `--font-weight-bold`, `--radius-pill`, `--space-2`

**CSS:** `admin/css/atoms.css`

```js
StatusBadge({ status })
```

## Admin molecules

### CopyField
A read-only value (a link or embed code) with a Copy button.

**File:** [`admin/js/components/molecules/CopyField.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/components/molecules/CopyField.js) · **Returns:** `HTMLDivElement` · **Built from:** `Button`, `Icon`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `id` | `string` | yes | – |  |
| `label` | `string` | yes | – |  |
| `value` | `string` | yes | – |  |
| `multiline` | `boolean` | no | `false` | show in a textarea (for embed code) |
| `onCopy` | `(value: string) => void` | yes | – |  |

**Classes:** `.a-input`, `.a-textarea`, `.m-copy-field`, `.m-copy-field__row`, `.m-copy-field__value`, `.m-field__label`

**Tokens:** `--color-border`, `--color-danger`, `--color-surface`, `--color-surface-muted`, `--color-text`, `--color-text-muted`, `--font-family-mono`, `--font-size-sm`, `--font-size-xs`, `--font-weight-bold`, `--radius-md`, `--space-1`, `--space-2`, `--space-3`

**CSS:** `admin/css/molecules.css`, `shared/css/atoms.css`, `shared/css/molecules.css`

**Accessibility:** Read-only field with a label; focusing it selects the text so Ctrl+C works too.

```js
CopyField({ id, label, value, onCopy })
```

### ErrorList
Problems that stop something from being published or saved.

**File:** [`admin/js/components/molecules/ErrorList.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/components/molecules/ErrorList.js) · **Returns:** `HTMLDivElement|null`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `title` | `string` | yes | – |  |
| `errors` | `string[]` | yes | – | nothing is rendered when empty |
| `variant` | `'error'\|'warning'` | no | `'warning'` |  |

**Classes:** `.m-error-list`, `.m-error-list--*`, `.m-error-list__items`, `.m-error-list__title`

**Tokens:** `--color-danger`, `--color-danger-surface`, `--color-difficulty-yellow`, `--color-surface`, `--font-size-sm`, `--font-weight-bold`, `--radius-md`, `--space-1`, `--space-3`, `--space-4`, `--space-5`

**CSS:** `admin/css/molecules.css`

```js
ErrorList({ title, errors })
```

### MetaList
A list of facts as label/value pairs (author, last edited, attempts, …).

**File:** [`admin/js/components/molecules/MetaList.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/components/molecules/MetaList.js) · **Returns:** `HTMLDListElement`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `items` | `{label: string, value: string\|Node}[]` | yes | – | items with an empty value are skipped |

**Classes:** `.m-meta-list`, `.m-meta-list__item`

**Tokens:** `--color-text-muted`, `--font-size-sm`, `--size-meta-label`, `--space-2`

**CSS:** `admin/css/molecules.css`

```js
MetaList({ items })
```

### PageHeader
Page title with an optional line above it (e.g. a back link), badges and actions.

**File:** [`admin/js/components/molecules/PageHeader.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/components/molecules/PageHeader.js) · **Returns:** `HTMLDivElement`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `title` | `string` | yes | – |  |
| `before` | `Node` | no | – | shown above the title, e.g. a back Link |
| `badges` | `Node[]` | no | – | shown after the title |
| `actions` | `Node[]` | no | – | buttons on the right |

**Classes:** `.m-page-header`, `.m-page-header__actions`, `.m-page-header__badges`, `.m-page-header__before`, `.m-page-header__row`, `.m-page-header__title`

**Tokens:** `--font-size-sm`, `--font-size-xl`, `--line-height-tight`, `--space-2`, `--space-3`

**CSS:** `admin/css/molecules.css`

```js
PageHeader({ title })
```

### Toast
A short message at the bottom of the screen (saved, error, …).

**File:** [`admin/js/components/molecules/Toast.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/components/molecules/Toast.js) · **Returns:** `HTMLDivElement` · **Built from:** `Button`, `Icon`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `message` | `string` | yes | – |  |
| `variant` | `'success'\|'error'\|'info'` | no | `'info'` |  |
| `onClose` | `() => void` | no | – |  |

**Classes:** `.m-toast`, `.m-toast--*`, `.m-toast__message`

**Tokens:** `--color-danger`, `--color-success`, `--color-surface`, `--color-text`, `--font-size-sm`, `--radius-md`, `--shadow-md`, `--size-content`, `--space-3`, `--space-4`

**CSS:** `admin/css/molecules.css`

**Accessibility:** Errors use `role="alert"` and stay until closed; other toasts use `role="status"` and close after 4 s.

```js
Toast({ message })
```

## Admin organisms

### AppHeader
Product name, main navigation, the logged-in teacher and Log out.

**File:** [`admin/js/components/organisms/AppHeader.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/components/organisms/AppHeader.js) · **Returns:** `HTMLDivElement` · **Built from:** `Button`, `Icon`, `Link`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `user` | `{name: string, role: string}` | yes | – |  |
| `current` | `'assignments'\|'courses'\|'users'\|'profile'` | yes | – | the active section |
| `onLogout` | `() => void` | yes | – |  |

**Classes:** `.o-app-header`, `.o-app-header__brand`, `.o-app-header__nav`, `.o-app-header__user`

**Tokens:** `--color-brand`, `--font-size-lg`, `--font-weight-bold`, `--size-content`, `--size-toolbar`, `--space-1`, `--space-2`, `--space-4`, `--space-5`

**CSS:** `admin/css/organisms.css`

**Accessibility:** Main navigation in `<nav aria-label="Main">`; the current section has `aria-current="page"`.

```js
AppHeader({ user, current, onLogout })
```

### AssignmentMetaForm
The platform fields of an assignment: title, description, difficulty and status. The module's own data is edited by the module's editor, not here.

**File:** [`admin/js/components/organisms/AssignmentMetaForm.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/components/organisms/AssignmentMetaForm.js) · **Returns:** `HTMLDivElement` · **Built from:** `Select`, `TextArea`, `TextInput`, `Field`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `record` | `{title: string, description: string, difficulty: string, status: string}` | yes | – |  |
| `moduleName` | `string` | yes | – |  |
| `errors` | `Object<string, string>` | no | – | field name → message, from the API |
| `onField` | `(field: string, value: string) => void` | yes | – | text fields call it on every keystroke |

**Classes:** `.a-description`, `.a-difficulty`, `.a-status`, `.a-title`, `.m-field`, `.m-field__label`, `.o-meta-form`, `.o-meta-form__row`, `.o-meta-form__static`

**Tokens:** `--color-border`, `--color-surface`, `--font-size-sm`, `--radius-md`, `--size-thumb`, `--space-2`, `--space-4`, `--space-5`

**CSS:** `admin/css/organisms.css`

```js
AssignmentMetaForm({ record, moduleName, onField })
```

### AssignmentPicker
Search all assignments (from every module and teacher) and add one to the course.

**File:** [`admin/js/components/organisms/AssignmentPicker.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/components/organisms/AssignmentPicker.js) · **Returns:** `HTMLElement` · **Built from:** `Button`, `Icon`, `Select`, `TextInput`, `DifficultyBadge`, `StatusBadge`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `assignments` | `{id: number, title: string, module: string, difficulty: string, status: string, author: {name: string}\|null}[]` | yes | – | the ones not in the course yet |
| `moduleNames` | `Object<string, string>` | yes | – |  |
| `query` | `string` | yes | – |  |
| `difficulty` | `string` | yes | – | '' for all |
| `onQuery` | `(query: string) => void` | yes | – |  |
| `onDifficulty` | `(difficulty: string) => void` | yes | – |  |
| `onAdd` | `(id: number) => void` | yes | – |  |

**Classes:** `.o-picker`, `.o-picker__empty`, `.o-picker__filters`, `.o-picker__item`, `.o-picker__list`, `.o-picker__main`, `.o-picker__meta`, `.o-picker__more`, `.o-picker__name`, `.o-picker__title`

**Tokens:** `--color-border`, `--color-surface`, `--color-text-muted`, `--font-size-lg`, `--font-size-xs`, `--font-weight-bold`, `--radius-md`, `--space-2`, `--space-3`, `--space-5`, `--space-6`

**CSS:** `admin/css/organisms.css`

**Accessibility:** A `<section>` labelled by its heading. Each Add button names the assignment.

```js
AssignmentPicker({ assignments, moduleNames, query, difficulty })
```

### AuthForm
The login form, or the first-time setup form that creates the first administrator.

**File:** [`admin/js/components/organisms/AuthForm.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/components/organisms/AuthForm.js) · **Returns:** `HTMLFormElement` · **Built from:** `Button`, `TextInput`, `Field`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `mode` | `'login'\|'setup'` | yes | – |  |
| `values` | `{name?: string, email: string, password: string}` | yes | – |  |
| `error` | `string` | no | – | shown above the button |
| `busy` | `boolean` | no | `false` | disables the button while the request runs |
| `onInput` | `(field: string, value: string) => void` | yes | – |  |
| `onSubmit` | `() => void` | yes | – |  |

**Classes:** `.o-auth-form`, `.o-auth-form__error`, `.o-auth-form__intro`, `.o-auth-form__title`

**Tokens:** `--color-danger`, `--color-text-muted`, `--font-size-sm`, `--font-size-xl`, `--space-4`

**CSS:** `admin/css/organisms.css`

**Accessibility:** Uses `autocomplete` (username, current-password, new-password) so password managers work. Errors use `role="alert"`.

```js
AuthForm({ mode, values, onInput, onSubmit })
```

### CourseItemList
The course's assignments in order, with move up/down and remove. Unpublished assignments are flagged: students won't see them.

**File:** [`admin/js/components/organisms/CourseItemList.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/components/organisms/CourseItemList.js) · **Returns:** `HTMLDivElement` · **Built from:** `Button`, `Icon`, `DifficultyBadge`, `StatusBadge`, `Link`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `items` | `{id: number, title: string, module: string, difficulty: string, status: string, attempts?: number}[]` | yes | – |  |
| `moduleNames` | `Object<string, string>` | yes | – | module key → name |
| `onMove` | `(index: number, direction: -1\|1) => void` | yes | – |  |
| `onRemove` | `(index: number) => void` | yes | – |  |

**Classes:** `.o-course-items`, `.o-course-items__actions`, `.o-course-items__attempts`, `.o-course-items__empty`, `.o-course-items__item`, `.o-course-items__list`, `.o-course-items__main`, `.o-course-items__module`, `.o-course-items__number`, `.o-course-items__warning`

**Tokens:** `--color-border`, `--color-surface`, `--color-text-muted`, `--font-size-xs`, `--font-weight-bold`, `--radius-md`, `--space-2`, `--space-3`, `--space-5`, `--space-6`

**CSS:** `admin/css/organisms.css`

**Accessibility:** Move and remove buttons say which assignment they act on. Focus follows the moved item.

```js
CourseItemList({ items, moduleNames, onMove, onRemove })
```

### CourseMetaForm
Title, description and status of a course.

**File:** [`admin/js/components/organisms/CourseMetaForm.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/components/organisms/CourseMetaForm.js) · **Returns:** `HTMLDivElement` · **Built from:** `Select`, `TextArea`, `TextInput`, `Field`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `record` | `{title: string, description: string, status: string}` | yes | – |  |
| `errors` | `Object<string, string>` | no | – | field name → message |
| `onField` | `(field: string, value: string) => void` | yes | – |  |

**Classes:** `.o-meta-form`

**Tokens:** `--color-border`, `--color-surface`, `--font-size-sm`, `--radius-md`, `--size-thumb`, `--space-2`, `--space-4`, `--space-5`

**CSS:** `admin/css/organisms.css`

```js
CourseMetaForm({ record, onField })
```

### DataTable
A simple table. Each column renders its cell from the row.

**File:** [`admin/js/components/organisms/DataTable.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/components/organisms/DataTable.js) · **Returns:** `HTMLDivElement`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `caption` | `string` | yes | – | describes the table (visually hidden) |
| `columns` | `{label: string, render: (row: Object) => (Node\|string), className?: string}[]` | yes | – |  |
| `rows` | `Object[]` | yes | – |  |
| `emptyText` | `string` | no | `'Nothing here yet.'` |  |
| `loading` | `boolean` | no | `false` |  |

**Classes:** `.o-data-table`, `.o-data-table__empty`, `.o-data-table__table`

**Tokens:** `--color-border`, `--color-surface`, `--color-surface-muted`, `--color-text-muted`, `--font-size-sm`, `--font-size-xs`, `--radius-md`, `--space-3`, `--space-4`, `--space-6`

**CSS:** `admin/css/organisms.css`

**Accessibility:** A real `<table>` with a (visually hidden) `<caption>` and `scope="col"` headers.

```js
DataTable({ caption, columns, rows })
```

### EmbedPanel
The student link and the iframe code to paste into Moodle, plus a preview link.

**File:** [`admin/js/components/organisms/EmbedPanel.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/components/organisms/EmbedPanel.js) · **Returns:** `HTMLElement` · **Built from:** `Icon`, `CopyField`, `Link`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `url` | `string` | yes | – | absolute play.html URL |
| `title` | `string` | yes | – | used as the iframe's title (for screen readers) |
| `published` | `boolean` | yes | – | when false, explain that students can't open it yet |
| `onCopy` | `(value: string) => void` | yes | – |  |

**Classes:** `.o-embed`, `.o-embed__note`, `.o-embed__title`

**Tokens:** `--color-info-surface`, `--font-size-lg`, `--font-size-xs`, `--radius-md`, `--space-2`, `--space-3`

**CSS:** `admin/css/organisms.css`

**Accessibility:** Copy fields are labelled; the value is selected when it gets focus.

```js
EmbedPanel({ url, title, published, onCopy })
```

### ListFilters
A search field and dropdown filters above a list.

**File:** [`admin/js/components/organisms/ListFilters.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/components/organisms/ListFilters.js) · **Returns:** `HTMLDivElement` · **Built from:** `Select`, `TextInput`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `filters` | `{id: string, label: string, type: 'search'\|'select', value: string, options?: {value: string, label: string}[]}[]` | yes | – |  |
| `onChange` | `(id: string, value: string) => void` | yes | – | search fields call it on every keystroke |

**Classes:** `.o-list-filters`, `.o-list-filters__item`, `.o-list-filters__item--grow`

**Tokens:** `--size-sidebar`, `--space-2`

**CSS:** `admin/css/organisms.css`

**Accessibility:** `role="search"`. Every control has an `aria-label`.

```js
ListFilters({ filters, onChange })
```

### NewAssignmentForm
Pick the module, a title and a difficulty for a new assignment.

**File:** [`admin/js/components/organisms/NewAssignmentForm.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/components/organisms/NewAssignmentForm.js) · **Returns:** `HTMLFormElement` · **Built from:** `Button`, `Select`, `TextInput`, `Field`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `modules` | `{key: string, name: string, description: string}[]` | yes | – |  |
| `values` | `{module: string, title: string, difficulty: string}` | yes | – |  |
| `error` | `string` | no | – |  |
| `busy` | `boolean` | no | `false` |  |
| `onInput` | `(field: string, value: string) => void` | yes | – |  |
| `onSubmit` | `() => void` | yes | – |  |
| `onCancel` | `() => void` | yes | – |  |

**Classes:** `.o-panel-form`, `.o-panel-form__actions`, `.o-panel-form__error`

**Tokens:** `--color-border`, `--color-danger`, `--color-surface`, `--font-size-lg`, `--font-size-sm`, `--radius-md`, `--shadow-sm`, `--size-content`, `--size-form`, `--size-sidebar`, `--space-2`, `--space-4`, `--space-5`

**CSS:** `admin/css/organisms.css`

```js
NewAssignmentForm({ modules, values, onInput, onSubmit })
```

### NewCourseForm
The title of a new course. Assignments are added on the edit page.

**File:** [`admin/js/components/organisms/NewCourseForm.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/components/organisms/NewCourseForm.js) · **Returns:** `HTMLFormElement` · **Built from:** `Button`, `TextInput`, `Field`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `values` | `{title: string}` | yes | – |  |
| `error` | `string` | no | – |  |
| `busy` | `boolean` | no | `false` |  |
| `onInput` | `(field: string, value: string) => void` | yes | – |  |
| `onSubmit` | `() => void` | yes | – |  |
| `onCancel` | `() => void` | yes | – |  |

**Classes:** `.o-panel-form`, `.o-panel-form__actions`, `.o-panel-form__error`

**Tokens:** `--color-border`, `--color-danger`, `--color-surface`, `--font-size-lg`, `--font-size-sm`, `--radius-md`, `--shadow-sm`, `--size-content`, `--size-form`, `--size-sidebar`, `--space-2`, `--space-4`, `--space-5`

**CSS:** `admin/css/organisms.css`

```js
NewCourseForm({ values, onInput, onSubmit, onCancel })
```

### ProfileForm
Change your own name, email and password.

**File:** [`admin/js/components/organisms/ProfileForm.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/components/organisms/ProfileForm.js) · **Returns:** `HTMLFormElement` · **Built from:** `Button`, `TextInput`, `Field`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `values` | `{name: string, email: string, currentPassword: string, newPassword: string}` | yes | – |  |
| `error` | `string` | no | – |  |
| `busy` | `boolean` | no | `false` |  |
| `onInput` | `(field: string, value: string) => void` | yes | – |  |
| `onSubmit` | `() => void` | yes | – |  |

**Classes:** `.o-panel-form`, `.o-panel-form--narrow`, `.o-panel-form__actions`, `.o-panel-form__error`, `.o-panel-form__title`

**Tokens:** `--color-border`, `--color-danger`, `--color-surface`, `--font-size-lg`, `--font-size-sm`, `--radius-md`, `--shadow-sm`, `--size-content`, `--size-form`, `--size-sidebar`, `--space-2`, `--space-4`, `--space-5`

**CSS:** `admin/css/organisms.css`

```js
ProfileForm({ values, onInput, onSubmit })
```

### UserForm
Add a teacher, or edit one (admins only).

**File:** [`admin/js/components/organisms/UserForm.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/components/organisms/UserForm.js) · **Returns:** `HTMLFormElement` · **Built from:** `Button`, `Checkbox`, `Select`, `TextInput`, `Field`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `values` | `{name: string, email: string, role: string, active: boolean, password: string}` | yes | – |  |
| `editing` | `boolean` | yes | – | false = new user (password required) |
| `isSelf` | `boolean` | no | `false` | editing yourself: role and active can't be changed |
| `error` | `string` | no | – |  |
| `busy` | `boolean` | no | `false` |  |
| `onInput` | `(field: string, value: string\|boolean) => void` | yes | – |  |
| `onSubmit` | `() => void` | yes | – |  |
| `onCancel` | `() => void` | yes | – |  |

**Classes:** `.o-panel-form`, `.o-panel-form__actions`, `.o-panel-form__error`, `.o-panel-form__grid`, `.o-panel-form__static`, `.o-panel-form__title`

**Tokens:** `--color-border`, `--color-danger`, `--color-surface`, `--font-size-lg`, `--font-size-sm`, `--radius-md`, `--shadow-sm`, `--size-content`, `--size-form`, `--size-sidebar`, `--space-2`, `--space-4`, `--space-5`

**CSS:** `admin/css/organisms.css`

```js
UserForm({ values, editing, onInput, onSubmit })
```

## Admin templates

### AdminLayout
Header on top, page content below, toasts at the bottom. Slots: `header`, `main`, `toast`.

**File:** [`admin/js/components/templates/AdminLayout.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/components/templates/AdminLayout.js) · **Returns:** `HTMLDivElement`

No props.

**Classes:** `.t-admin`, `.t-admin__header`, `.t-admin__main`, `.t-admin__toast`

**Tokens:** `--color-border`, `--color-surface`, `--size-content`, `--space-4`, `--space-5`, `--space-6`, `--space-8`, `--z-tooltip`

**CSS:** `admin/css/templates.css`

```js
AdminLayout()
```

### CenteredLayout
One centred card, for login and setup. Slot: `main`.

**File:** [`admin/js/components/templates/CenteredLayout.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/components/templates/CenteredLayout.js) · **Returns:** `HTMLDivElement`

No props.

**Classes:** `.t-centered`, `.t-centered__card`

**Tokens:** `--color-border`, `--color-surface`, `--radius-md`, `--shadow-md`, `--size-form`, `--space-4`, `--space-7`

**CSS:** `admin/css/templates.css`

```js
CenteredLayout()
```

### EditLayout
The edit page for an assignment or course. Slots: `header` (title and actions), `form` (main fields), `side` (sharing and facts), and `body` (full width below: the module editor, or the course's assignment list).

**File:** [`admin/js/components/templates/EditLayout.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/components/templates/EditLayout.js) · **Returns:** `HTMLDivElement`

No props.

**Classes:** `.t-edit`, `.t-edit__body`, `.t-edit__form`, `.t-edit__header`, `.t-edit__side`

**Tokens:** `--font-size-lg`, `--space-3`, `--space-4`, `--space-5`, `--space-6`

**CSS:** `admin/css/templates.css`

```js
EditLayout()
```

### ListLayout
A list page: header, an optional panel (e.g. a "new" form), filters, then the list. Slots: `header`, `panel`, `filters`, `list`.

**File:** [`admin/js/components/templates/ListLayout.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/admin/js/components/templates/ListLayout.js) · **Returns:** `HTMLDivElement`

No props.

**Classes:** `.t-list`, `.t-list__filters`, `.t-list__header`, `.t-list__list`, `.t-list__panel`

**Tokens:** `--space-5`

**CSS:** `admin/css/templates.css`

```js
ListLayout()
```

# Match Word module

Only in the Match Word module (player and editor). CSS: `modules/match-word/css/<level>.css`.

## Match Word module atoms

### Image
The screenshot image. Native image dragging is disabled so it doesn't interfere with dropping terms.

**File:** [`modules/match-word/components/atoms/Image.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/modules/match-word/components/atoms/Image.js) · **Returns:** `HTMLImageElement`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `src` | `string` | yes | – |  |
| `alt` | `string` | no | `''` |  |
| `onLoad` | `(e: Event) => void` | no | – |  |

**Classes:** `.a-image`

**CSS:** `modules/match-word/css/atoms.css`

```js
Image({ src })
```

### Sticker
A placed term, positioned in % of the image. Centered on (x, y).

**File:** [`modules/match-word/components/atoms/Sticker.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/modules/match-word/components/atoms/Sticker.js) · **Returns:** `HTMLDivElement` · **Built from:** `Icon`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `id` | `string` | yes | – |  |
| `label` | `string` | yes | – |  |
| `explanation` | `string` | no | – | shown as native tooltip |
| `x` | `number` | yes | – | left in % |
| `y` | `number` | yes | – | top in % |
| `onPointerDown` | `(e: PointerEvent, id: string) => void` | no | – | start of a move |
| `onKeyDown` | `(e: KeyboardEvent, id: string) => void` | no | – | arrow keys / Delete |
| `onRemove` | `(id: string) => void` | no | – |  |

**Classes:** `.a-sticker`, `.a-sticker__label`, `.a-sticker__remove`

**Tokens:** `--color-danger`, `--color-sticker-bg`, `--color-sticker-border`, `--color-sticker-text`, `--duration-fast`, `--font-family-mono`, `--font-size-sm`, `--font-weight-bold`, `--line-height-tight`, `--radius-sm`, `--shadow-md`, `--space-1`, `--space-3`, `--z-sticker`, `--z-sticker-dragging`

**CSS:** `modules/match-word/css/atoms.css`

**Accessibility:** Focusable `role="button"`. Arrow keys move it (Shift = larger steps), Delete/Backspace remove it. The × button is skipped in the tab order.

```js
Sticker({ id, label, x, y })
```

### WordChip
A draggable pill holding one term.

**File:** [`modules/match-word/components/atoms/WordChip.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/modules/match-word/components/atoms/WordChip.js) · **Returns:** `HTMLSpanElement`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `label` | `string` | yes | – | the term text |
| `termId` | `string` | yes | – | written to dataTransfer on drag |
| `onDragStart` | `(e: DragEvent, termId: string) => void` | no | – |  |
| `onActivate` | `(termId: string) => void` | no | – | Enter/Space; keyboard alternative to dragging |
| `describedBy` | `string` | no | – | id of an element describing the term |

**Classes:** `.a-chip`, `.a-chip--dragging`

**Tokens:** `--color-border`, `--color-brand`, `--color-surface`, `--duration-fast`, `--font-family-mono`, `--font-size-sm`, `--radius-pill`, `--shadow-sm`, `--space-1`, `--space-3`

**CSS:** `modules/match-word/css/atoms.css`

**Accessibility:** Focusable (`tabindex=0`, `role="button"`). Enter/Space places the term in the middle of the visible image (keyboard alternative to dragging).

```js
WordChip({ label, termId })
```

## Match Word module molecules

### ImagePicker
Special option values (never valid image paths). */ const PASTE = '__paste__'; const PASTED = '__pasted__';  /** Molecule: ImagePicker – choose the background image: one of the assignment's images, "Paste image from clipboard" (when allowed), or (when one is shown) the pasted image.

**File:** [`modules/match-word/components/molecules/ImagePicker.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/modules/match-word/components/molecules/ImagePicker.js) · **Returns:** `HTMLDivElement` · **Built from:** `Select`, `Icon`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `images` | `{title: string, src: string}[]` | yes | – |  |
| `value` | `string\|null` | yes | – | src of the selected asset, null when none or a pasted image is shown |
| `isPasted` | `boolean` | no | `false` | a pasted/dropped image is shown; adds and selects "Pasted image" |
| `allowPaste` | `boolean` | no | `true` | show "Paste image from clipboard" |
| `onChange` | `(src: string) => void` | yes | – | an example was chosen; '' means "none" |
| `onPaste` | `() => void` | yes | – | "Paste image from clipboard" was chosen |

**Classes:** `.m-field`, `.m-field--inline`, `.m-field__label`

**Tokens:** `--color-danger`, `--color-text-muted`, `--font-size-xs`, `--font-weight-bold`, `--space-1`, `--space-2`

**CSS:** `shared/css/molecules.css`

```js
ImagePicker({ images, value, onChange, onPaste })
```

### ImageRow
One image of the assignment in the editor: thumbnail, title, move and remove.

**File:** [`modules/match-word/components/molecules/ImageRow.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/modules/match-word/components/molecules/ImageRow.js) · **Returns:** `HTMLLIElement` · **Built from:** `Button`, `Icon`, `TextInput`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `index` | `number` | yes | – |  |
| `count` | `number` | yes | – | number of images (to disable moving past the ends) |
| `image` | `{title: string, src: string}` | yes | – |  |
| `url` | `string` | yes | – | full URL of the image, for the thumbnail |
| `onTitle` | `(value: string) => void` | yes | – |  |
| `onMove` | `(direction: -1\|1) => void` | yes | – |  |
| `onRemove` | `() => void` | yes | – |  |

**Classes:** `.m-image-row`, `.m-image-row__actions`, `.m-image-row__main`, `.m-image-row__src`, `.m-image-row__thumb`

**Tokens:** `--color-border`, `--color-surface`, `--color-surface-stage`, `--color-text-muted`, `--font-family-mono`, `--font-size-xs`, `--radius-md`, `--radius-sm`, `--size-thumb`, `--space-1`, `--space-2`, `--space-3`

**CSS:** `modules/match-word/css/molecules.css`

**Accessibility:** Every icon button says which image it acts on.

```js
ImageRow({ index, count, image, url })
```

### PasteZone
Empty state shown on the stage before an image is loaded.

**File:** [`modules/match-word/components/molecules/PasteZone.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/modules/match-word/components/molecules/PasteZone.js) · **Returns:** `HTMLDivElement` · **Built from:** `Icon`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `title` | `string` | no | `'No screenshot yet'` |  |
| `allowPaste` | `boolean` | no | `true` | explain how to paste; when false, say that there is no image |

**Classes:** `.m-paste-zone`, `.m-paste-zone__hint`, `.m-paste-zone__icon`, `.m-paste-zone__title`

**Tokens:** `--color-border`, `--color-brand`, `--color-surface`, `--color-surface-muted`, `--color-text`, `--color-text-muted`, `--font-family-mono`, `--font-size-lg`, `--font-size-xs`, `--font-weight-bold`, `--radius-md`, `--radius-sm`, `--size-paste-zone`, `--space-1`, `--space-3`, `--space-7`, `--space-8`

**CSS:** `modules/match-word/css/molecules.css`

```js
PasteZone()
```

### SubjectPicker
Label + Select for choosing a subject.

**File:** [`modules/match-word/components/molecules/SubjectPicker.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/modules/match-word/components/molecules/SubjectPicker.js) · **Returns:** `HTMLDivElement` · **Built from:** `Select`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `subjects` | `{id: string, name: string}[]` | yes | – |  |
| `activeId` | `string` | yes | – |  |
| `onChange` | `(id: string) => void` | yes | – |  |

**Classes:** `.m-field`, `.m-field__label`

**Tokens:** `--color-danger`, `--color-text-muted`, `--font-size-xs`, `--font-weight-bold`, `--space-1`, `--space-2`

**CSS:** `shared/css/molecules.css`

```js
SubjectPicker({ subjects, activeId, onChange })
```

### TermItem
A WordChip with its explanation shown as a tooltip on hover/focus.

**File:** [`modules/match-word/components/molecules/TermItem.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/modules/match-word/components/molecules/TermItem.js) · **Returns:** `HTMLLIElement` · **Built from:** `WordChip`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `term` | `{id: string, term: string, explanation: string}` | yes | – |  |
| `onDragStart` | `(e: DragEvent, termId: string) => void` | yes | – |  |
| `onActivate` | `(termId: string) => void` | no | – | keyboard placement |

**Classes:** `.m-term-item`, `.m-term-item__tip`

**Tokens:** `--color-surface`, `--color-text`, `--duration-fast`, `--font-size-xs`, `--radius-md`, `--shadow-md`, `--size-sidebar`, `--space-1`, `--space-2`, `--space-3`, `--space-7`, `--z-tooltip`

**CSS:** `modules/match-word/css/molecules.css`

**Accessibility:** The explanation is a `role="tooltip"` linked with `aria-describedby`, shown on hover and focus.

```js
TermItem({ term, onDragStart })
```

### TermRow
One term in the editor: the term, its explanation, and a remove button.

**File:** [`modules/match-word/components/molecules/TermRow.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/modules/match-word/components/molecules/TermRow.js) · **Returns:** `HTMLLIElement` · **Built from:** `Button`, `Icon`, `TextInput`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `idPrefix` | `string` | yes | – | unique per row, e.g. 'mw-s0-t3' |
| `term` | `{term: string, explanation: string}` | yes | – |  |
| `onInput` | `(field: 'term'\|'explanation', value: string) => void` | yes | – |  |
| `onRemove` | `() => void` | yes | – |  |

**Classes:** `.m-term-row`

**Tokens:** `--font-family-mono`, `--size-thumb`, `--space-2`

**CSS:** `modules/match-word/css/molecules.css`

**Accessibility:** Inputs have `aria-label`s (there is no visible label per row).

```js
TermRow({ idPrefix, term, onInput, onRemove })
```

## Match Word module organisms

### EditorGeneral
The instructions and whether students may use their own screenshot.

**File:** [`modules/match-word/components/organisms/EditorGeneral.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/modules/match-word/components/organisms/EditorGeneral.js) · **Returns:** `HTMLElement` · **Built from:** `Checkbox`, `TextArea`, `Field`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `instructions` | `string` | yes | – |  |
| `allowOwnImage` | `boolean` | yes | – |  |
| `onInstructions` | `(value: string) => void` | yes | – |  |
| `onAllowOwnImage` | `(value: boolean) => void` | yes | – |  |

**Classes:** `.o-mw-editor-section`, `.o-mw-editor-section__title`

**Tokens:** `--color-border`, `--color-surface`, `--color-text-muted`, `--font-size-lg`, `--font-size-sm`, `--radius-md`, `--space-2`, `--space-3`, `--space-5`

**CSS:** `modules/match-word/css/organisms.css`

```js
EditorGeneral({ instructions, allowOwnImage, onInstructions, onAllowOwnImage })
```

### EditorImages
The screenshots students place terms on: upload new ones, reuse uploaded or example images, retitle, reorder and remove.

**File:** [`modules/match-word/components/organisms/EditorImages.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/modules/match-word/components/organisms/EditorImages.js) · **Returns:** `HTMLElement` · **Built from:** `Button`, `Icon`, `Select`, `ImageRow`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `images` | `{title: string, src: string}[]` | yes | – |  |
| `library` | `{src: string, name: string}[]` | yes | – | images that can be added |
| `uploading` | `boolean` | yes | – |  |
| `uploadError` | `string\|null` | yes | – |  |
| `assetUrl` | `(src: string) => string` | yes | – |  |
| `onUpload` | `(file: File) => void` | yes | – |  |
| `onAddFromLibrary` | `(src: string) => void` | yes | – |  |
| `onTitle` | `(index: number, value: string) => void` | yes | – |  |
| `onMove` | `(index: number, direction: -1\|1) => void` | yes | – |  |
| `onRemove` | `(index: number) => void` | yes | – |  |

**Classes:** `.m-field__error`, `.m-field__hint`, `.o-mw-editor-section`, `.o-mw-editor-section__actions`, `.o-mw-editor-section__empty`, `.o-mw-editor-section__list`, `.o-mw-editor-section__title`

**Tokens:** `--color-danger`, `--color-text-muted`, `--font-size-xs`, `--font-weight-bold`, `--space-1`, `--space-2`

**CSS:** `shared/css/molecules.css`

**Accessibility:** The file input is visually hidden; the Upload button opens it.

```js
EditorImages({ images, library, uploading, uploadError })
```

### EditorSubjects
Subjects (HTML, CSS, …) and their terms. Students pick a subject and drag its terms.

**File:** [`modules/match-word/components/organisms/EditorSubjects.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/modules/match-word/components/organisms/EditorSubjects.js) · **Returns:** `HTMLElement` · **Built from:** `Button`, `Icon`, `TextInput`, `TermRow`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `subjects` | `{name: string, terms: {term: string, explanation: string}[]}[]` | yes | – |  |
| `onName` | `(s: number, value: string) => void` | yes | – |  |
| `onTerm` | `(s: number, t: number, field: 'term'\|'explanation', value: string) => void` | yes | – |  |
| `onAddTerm` | `(s: number) => void` | yes | – |  |
| `onRemoveTerm` | `(s: number, t: number) => void` | yes | – |  |
| `onMove` | `(s: number, direction: -1\|1) => void` | yes | – |  |
| `onRemove` | `(s: number) => void` | yes | – |  |
| `onAdd` | `() => void` | yes | – |  |

**Classes:** `.o-mw-editor-section`, `.o-mw-editor-section__title`, `.o-mw-subject`, `.o-mw-subject__head`, `.o-mw-subject__terms`

**Tokens:** `--color-border`, `--color-surface`, `--color-text-muted`, `--font-size-lg`, `--font-size-sm`, `--radius-md`, `--space-2`, `--space-3`, `--space-5`

**CSS:** `modules/match-word/css/organisms.css`

```js
EditorSubjects({ subjects, onName, onTerm, onAddTerm })
```

### Sidebar
Subject picker and the list of draggable terms.

**File:** [`modules/match-word/components/organisms/Sidebar.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/modules/match-word/components/organisms/Sidebar.js) · **Returns:** `HTMLDivElement` · **Built from:** `SubjectPicker`, `TermItem`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `subjects` | `{id: string, name: string}[]` | yes | – |  |
| `activeId` | `string` | yes | – |  |
| `terms` | `{id: string, term: string, explanation: string}[]` | yes | – |  |
| `onSubjectChange` | `(id: string) => void` | yes | – |  |
| `onTermDragStart` | `(e: DragEvent, termId: string) => void` | yes | – |  |
| `onTermActivate` | `(termId: string) => void` | no | – |  |
| `error` | `string` | no | – | shown instead of the list when loading failed |
| `instructions` | `string` | no | – | the teacher's instructions, shown above the terms |

**Classes:** `.o-sidebar`, `.o-sidebar__error`, `.o-sidebar__hint`, `.o-sidebar__instructions`, `.o-sidebar__list`, `.o-sidebar__title`

**Tokens:** `--color-danger`, `--color-info-surface`, `--color-text-muted`, `--font-size-lg`, `--font-size-sm`, `--radius-md`, `--space-2`, `--space-3`, `--space-4`

**CSS:** `modules/match-word/css/organisms.css`

```js
Sidebar({ subjects, activeId, terms, onSubjectChange })
```

### Stage
Scrollable area holding the screenshot and a sticker layer on top of it. The sticker layer (`.o-stage__layer`) is filled by the view with Sticker atoms, so stickers can be re-rendered without replacing the image or losing the scroll position.

**File:** [`modules/match-word/components/organisms/Stage.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/modules/match-word/components/organisms/Stage.js) · **Returns:** `HTMLDivElement` · **Built from:** `Image`, `PasteZone`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `src` | `string\|null` | yes | – | image source; null shows the PasteZone |
| `allowPaste` | `boolean` | no | `true` | passed to PasteZone |
| `onDragOver` | `(e: DragEvent) => void` | yes | – |  |
| `onDragLeave` | `(e: DragEvent) => void` | yes | – |  |
| `onDrop` | `(e: DragEvent) => void` | yes | – |  |

**Classes:** `.o-stage`, `.o-stage__canvas`, `.o-stage__layer`

**Tokens:** `--color-drop-target`, `--color-surface-stage`, `--duration-fast`, `--shadow-md`, `--space-4`, `--z-stage`

**CSS:** `modules/match-word/css/organisms.css`

**Accessibility:** The stage is the drop target; keyboard users place terms with Enter on a chip instead.

```js
Stage({ src, onDragOver, onDragLeave, onDrop })
```

### Toolbar
Label and icon of the copy button for each copy state. */ const COPY_STATES = {   idle: { label: 'Copy image', icon: 'copy' },   copying: { label: 'Copying…', icon: 'copy' },   copied: { label: 'Copied!', icon: 'check' },   downloaded: { label: 'Downloaded', icon: 'check' },   error: { label: 'Copy failed', icon: 'close' }, };  /** Organism: Toolbar – assignment title, image picker, "copy image" and "clear stickers". The image picker is only shown when there is a choice: more than one image, or students may paste their own.

**File:** [`modules/match-word/components/organisms/Toolbar.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/modules/match-word/components/organisms/Toolbar.js) · **Returns:** `HTMLDivElement` · **Built from:** `ImagePicker`, `Button`, `Icon`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `title` | `string` | no | `'Match Word'` | the assignment's title |
| `allowPaste` | `boolean` | no | `true` | students may paste or drop their own screenshot |
| `images` | `{title: string, src: string}[]` | yes | – |  |
| `value` | `string\|null` | yes | – | selected asset src |
| `stickerCount` | `number` | yes | – |  |
| `hasImage` | `boolean` | yes | – | enables the copy button |
| `isPasted` | `boolean` | no | `false` | the shown image was pasted/dropped (not an example) |
| `copyState` | `'idle'\|'copying'\|'copied'\|'downloaded'\|'error'` | no | `'idle'` |  |
| `notice` | `string` | no | – | short status message, e.g. why a paste failed |
| `onImageChange` | `(src: string) => void` | yes | – |  |
| `onPasteImage` | `() => void` | yes | – | "Paste image from clipboard" chosen in the picker |
| `onCopySnapshot` | `() => void` | yes | – |  |
| `onClearStickers` | `() => void` | yes | – |  |

**Classes:** `.o-toolbar`, `.o-toolbar__notice`, `.o-toolbar__title`

**Tokens:** `--color-brand`, `--color-danger`, `--font-size-lg`, `--font-size-xs`, `--line-height-tight`, `--space-4`

**CSS:** `modules/match-word/css/organisms.css`

```js
Toolbar({ images, value, stickerCount, hasImage })
```

## Match Word module templates

### EditorLayout
The Match Word editor in the admin: instructions and images side by side, subjects below. Slots: `general`, `images`, `subjects`.

**File:** [`modules/match-word/components/templates/EditorLayout.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/modules/match-word/components/templates/EditorLayout.js) · **Returns:** `HTMLDivElement`

No props.

**Classes:** `.t-mw-editor`, `.t-mw-editor__general`, `.t-mw-editor__images`, `.t-mw-editor__subjects`

**Tokens:** `--space-5`

**CSS:** `modules/match-word/css/templates.css`

```js
EditorLayout()
```

### WorkspaceLayout
Sidebar on the left, toolbar on top, stage filling the rest. Only handles layout. Each region is a slot (`data-slot`) that views render into.

**File:** [`modules/match-word/components/templates/WorkspaceLayout.js`](https://github.com/squirrelworks-projects/learning-lab/blob/main/modules/match-word/components/templates/WorkspaceLayout.js) · **Returns:** `HTMLDivElement`

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `sidebar` | `Node` | no | – |  |
| `toolbar` | `Node` | no | – |  |
| `stage` | `Node` | no | – |  |

**Classes:** `.t-workspace`, `.t-workspace__sidebar`, `.t-workspace__stage`, `.t-workspace__toolbar`

**Tokens:** `--color-border`, `--color-surface`, `--size-sidebar`, `--size-toolbar`

**CSS:** `modules/match-word/css/templates.css`

```js
WorkspaceLayout()
```
