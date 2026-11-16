# Design tokens

All visual values live as CSS custom properties in [`shared/css/tokens.css`](https://github.com/squirrelworks-projects/learning-lab/blob/main/shared/css/tokens.css). The player, the admin and every module load it (through `shared/css/shared.css`), so they all share one look. Components use only `var(--token)`, never raw colors, sizes or spacing.

## Rules

1. **Use tokens only.** Colors, spacing, font sizes, radii, shadows, z-index, sizes and durations must come from a token.
   - Allowed raw values: hairline borders (`1px`, `2px`), `0`, `100%`, `50%`, `opacity`, unitless layout values (`flex: 1`, `1fr`), and **media query breakpoints** (`@media (max-width: 60rem)`), because CSS variables don't work inside media queries.
2. **Add a new token to `tokens.css` first**, then document it here in the same task.
3. **Name by role, not appearance:** `--color-danger`, not `--color-red`. The exception is the difficulty colours: green, yellow, red and black are the names of the levels themselves.
4. **Keep scales in order:** pick the closest existing step (`--space-3`, `--space-4`, …) before adding a new one.
5. Modules use the same tokens. A module that needs its own token adds it to `tokens.css` with a module-specific name (`--color-sticker-bg`) and documents it here.

Naming pattern: `--{category}-{role}[-{variant}]`, e.g. `--color-brand-hover`, `--z-sticker-dragging`.

---

## Color

### Brand
| Token | Value | Used in |
|---|---|---|
| `--color-brand` | `#4f46e5` | `.a-button--primary`, `.a-link`, active navigation, `.o-app-header__brand`, `.a-chip:hover` border, `.m-paste-zone__icon`, `.o-toolbar__title`, checkbox accent |
| `--color-brand-hover` | `#4338ca` | `.a-button--primary:hover` |
| `--color-brand-contrast` | `#ffffff` | Text on brand and danger backgrounds (`.a-button--primary`, `.a-button--danger`) |

### Surface
| Token | Value | Used in |
|---|---|---|
| `--color-surface` | `#ffffff` | Cards and panels: inputs, `.a-chip`, `.o-meta-form`, `.o-data-table`, `.o-picker`, sidebar, toolbars, headers; toast text |
| `--color-surface-muted` | `#f4f5f7` | Page `body`, ghost and icon button hover, table row hover, `.o-mw-subject`, read-only copy fields, `kbd` |
| `--color-surface-stage` | `#e5e7eb` | `.o-stage` behind the screenshot, image thumbnails while loading |

### Text
| Token | Value | Used in |
|---|---|---|
| `--color-text` | `#1f2937` | Body text, inputs, `.m-paste-zone__title`, tooltip and toast background, `.a-button--danger:hover` |
| `--color-text-muted` | `#6b7280` | Secondary text: labels, hints, table headers, `.o-sidebar__hint`, meta lists, disabled buttons |

### Border
| Token | Value | Used in |
|---|---|---|
| `--color-border` | `#d1d5db` | Inputs, buttons, chips, cards, tables, layout dividers, `.m-paste-zone` and empty states (dashed) |

### Sticker (Match Word)
| Token | Value | Used in |
|---|---|---|
| `--color-sticker-bg` | `#fde047` | `.a-sticker` background |
| `--color-sticker-text` | `#422006` | `.a-sticker` text and remove icon |
| `--color-sticker-border` | `#ca8a04` | `.a-sticker` border |

### Feedback
| Token | Value | Used in |
|---|---|---|
| `--color-focus` | `#2563eb` | Global `:focus-visible` outline |
| `--color-danger` | `#dc2626` | Error text (`.m-field__error`, `.o-save-error`, `.o-sidebar__error`, `.o-toolbar__notice`), invalid input border, `.a-button--danger`, error toast, `.a-sticker__remove:hover` |
| `--color-danger-surface` | `#fef2f2` | Background of `.m-message--error` and `.m-error-list--error` |
| `--color-success` | `#15803d` | Success toast, `.m-message--success` border |
| `--color-success-surface` | `#f0fdf4` | `.m-message--success` background |
| `--color-info-surface` | `#eef2ff` | `.o-sidebar__instructions`, `.o-embed__note`, active navigation link |
| `--color-drop-target` | `rgba(79, 70, 229, 0.12)` | `.o-stage--drop-active` while dragging over the stage |

### Difficulty
Always shown together with the level's name ([`DifficultyBadge`](Components#difficultybadge)), never as colour alone. Text colours are chosen for contrast on their background.

| Token | Value | Used in |
|---|---|---|
| `--color-difficulty-green` | `#16a34a` | `.a-difficulty--green` – Easy |
| `--color-difficulty-green-text` | `#ffffff` | Text on green |
| `--color-difficulty-yellow` | `#facc15` | `.a-difficulty--yellow` – Harder; also `.m-preview-notice`, `.o-unsaved` and the `.m-error-list` border (warning colour) |
| `--color-difficulty-yellow-text` | `#422006` | Text on yellow |
| `--color-difficulty-red` | `#dc2626` | `.a-difficulty--red` – Hardest |
| `--color-difficulty-red-text` | `#ffffff` | Text on red |
| `--color-difficulty-black` | `#111827` | `.a-difficulty--black` – Expert |
| `--color-difficulty-black-text` | `#ffffff` | Text on black |

### Status
| Token | Value | Used in |
|---|---|---|
| `--color-status-draft` | `#6b7280` | `.a-status--draft` |
| `--color-status-published` | `#15803d` | `.a-status--published` |
| `--color-status-archived` | `#9ca3af` | `.a-status--archived` |

---

## Typography

| Token | Value | Used in |
|---|---|---|
| `--font-family-base` | `system-ui, -apple-system, "Segoe UI", Roboto, sans-serif` | `body` |
| `--font-family-mono` | `ui-monospace, "Cascadia Code", Consolas, monospace` | Terms (`.a-chip`, `.a-sticker`, term inputs), copy fields, file paths, `kbd` |
| `--font-size-xs` | `0.75rem` (12px) | Labels, hints, badges, table headers, `.m-term-item__tip`, notices |
| `--font-size-sm` | `0.875rem` (14px) | Buttons, inputs, selects, chips, stickers, tables, toasts |
| `--font-size-md` | `1rem` (16px) | `body` |
| `--font-size-lg` | `1.25rem` (20px) | Section titles: `.o-toolbar__title`, `.o-sidebar__title`, `.o-embed__title`, `.o-picker__title`, editor sections, `.m-message__title` |
| `--font-size-xl` | `1.5rem` (24px) | Page titles: `.m-page-header__title`, `.o-auth-form__title` |
| `--font-weight-regular` | `400` | Reserved (default weight) |
| `--font-weight-bold` | `600` | Buttons, links, labels, badges, titles, stickers |
| `--line-height-tight` | `1.2` | `.a-sticker`, `.a-difficulty`, page titles, `.o-toolbar__notice` |
| `--line-height-base` | `1.5` | `body`, `.a-textarea` |

---

## Spacing

4px base scale. Used for `padding`, `margin` and `gap`.

| Token | Value | Typical use |
|---|---|---|
| `--space-1` | `0.25rem` (4px) | Small gaps, chip and badge vertical padding |
| `--space-2` | `0.5rem` (8px) | Button padding, gaps between controls |
| `--space-3` | `0.75rem` (12px) | Input and chip horizontal padding, row gaps |
| `--space-4` | `1rem` (16px) | Panel padding, form field gaps; also the checkbox size |
| `--space-5` | `1.25rem` (20px) | Card padding (`.o-meta-form`, `.o-picker`, editor sections), list gaps |
| `--space-6` | `1.5rem` (24px) | Section gaps on edit pages, `.m-message` padding, course item number width |
| `--space-7` | `2rem` (32px) | `.m-paste-zone` and `.t-centered__card` padding |
| `--space-8` | `3rem` (48px) | `.m-paste-zone` and `.m-message` margin, empty-state icon size, page bottom padding |

---

## Radius

| Token | Value | Used in |
|---|---|---|
| `--radius-sm` | `4px` | `.a-sticker`, thumbnails, `kbd` |
| `--radius-md` | `8px` | Buttons, inputs, cards, tables, toasts, tooltips |
| `--radius-pill` | `999px` | `.a-chip`, `.a-difficulty`, `.a-status`, `.o-unsaved` |

## Shadow

| Token | Value | Used in |
|---|---|---|
| `--shadow-sm` | `0 1px 2px rgba(0,0,0,.12)` | `.a-chip` (resting), `.o-panel-form` |
| `--shadow-md` | `0 4px 12px rgba(0,0,0,.18)` | `.a-sticker`, `.m-term-item__tip`, `.o-stage__canvas`, `.m-toast`, `.t-centered__card` |

---

## Layout sizes

| Token | Value | Used in |
|---|---|---|
| `--size-sidebar` | `280px` | `.t-workspace` column; caps `.m-term-item__tip`; minimum width of the search filter and of user-form columns |
| `--size-toolbar` | `56px` | `.t-workspace` toolbar row, `.o-app-header` height |
| `--size-paste-zone` | `28rem` | `.m-paste-zone` and `.m-message` max width |
| `--size-content` | `72rem` | Max width of the admin (`.t-admin__main`, `.o-app-header`), toasts, wide panel forms |
| `--size-form` | `26rem` | Max width of narrow forms (`.o-panel-form`, `.t-centered__card`) and of the course item menu in the player |
| `--size-thumb` | `4.5rem` | Image thumbnails in the Match Word editor; minimum column width in `.o-meta-form__row` and `.m-term-row` |
| `--size-meta-label` | `8em` | Label column of `.m-meta-list` |

## Z-index layers

Spaced out so new layers can be added between them.

| Token | Value | Used in |
|---|---|---|
| `--z-stage` | `1` | `.o-stage__canvas` (stacking context for stickers) |
| `--z-sticker` | `10` | `.a-sticker` |
| `--z-sticker-dragging` | `20` | `.a-sticker--dragging`, so the dragged sticker is on top |
| `--z-tooltip` | `30` | `.m-term-item__tip`, the sticky admin header, toasts |

## Motion

| Token | Value | Used in |
|---|---|---|
| `--duration-fast` | `120ms` | Hover and drop transitions on buttons, chips, tooltips, the stage and the sticker remove button |
