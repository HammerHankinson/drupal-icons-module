# UI Icon Packs

## Overview

The **UI Icon Packs** module provides custom SVG icon packs to Drupal using the
**Drupal 11 Icon API**.

It is designed to:

- Centralize all custom SVG icons used across the site
- Provide **multiple icon packs** (e.g. Teal Icons, Services Icons)
- Allow editors to **visually select icons** when used with the **UI Icons** contrib modules
- Support gradual migration from legacy list-based icon fields to modern Icon fields

This module does **not** provide UI by itself. It integrates with:
- Core Drupal Icon API (Drupal 11.1+)
- `ui_icons`
- `ui_icons_fields`
- `ui_icons_picker`

---

## Requirements

- Drupal **11.1+**
- PHP 8.1+
- Contrib modules:
  - `ui_icons`
  - `ui_icons_fields`
  - `ui_icons_picker` (recommended for visual selection)

---

## What this module provides

- One or more **Icon Packs**, defined in `*.icons.yml`
- Each icon pack:
  - Has a human-readable label
  - Is backed by a folder of SVG files
  - Can be restricted per field / paragraph type
- Icons are rendered using Drupal’s Icon API and field formatters

---

## Folder structure

Example structure used by this module:

```
docroot/modules/custom/ui_icon_packs/
├── ui_icon_packs.icons.yml
└── icons/
    ├── teal/
    │   ├── dental.svg
    │   └── vision.svg
    └── services/
        ├── claims.svg
        └── telehealth.svg
```

---

## Adding an icon to an existing pack

Icon packs are defined in `docroot/modules/custom/ui_icon_packs/ui_icon_packs.icons.yml`
using globbed sources (for example `icons/teal/*.svg`), so **new SVGs are picked
up automatically**.

1. Drop the new SVG in the correct pack folder:
   - `docroot/modules/custom/ui_icon_packs/icons/teal/`
   - `docroot/modules/custom/ui_icon_packs/icons/services/`
2. Keep filenames lowercase and snake_case (these become the icon IDs in the UI).
3. Make sure the SVG has a `viewBox` and no hardcoded `width`/`height` if it
   should scale.
4. Clear caches so Drupal reindexes the pack:
   - `drush cr`

After that, the icon should be available anywhere the pack is allowed (for
example, UI Icons picker fields).

---

## Adding a new icon pack

1. Create a new folder under `docroot/modules/custom/ui_icon_packs/icons/`.
2. Add one or more SVGs to the folder.
3. Register the pack in `docroot/modules/custom/ui_icon_packs/ui_icon_packs.icons.yml`.

Example:

```yaml
new_pack:
  label: 'New Pack'
  extractor: svg
  config:
    sources:
      - icons/new_pack/*.svg
  settings:
    size:
      title: "Size"
      type: "integer"
      default: 24
  template: >-
    <svg
      {{ attributes
        .setAttribute('aria-hidden', 'true')
        .setAttribute('focusable', 'false')
      }}
    >
      {{ content }}
    </svg>
```

4. Clear caches:
   - `drush cr`

If the pack should be available in a specific field or paragraph type, ensure
that field’s Icon formatter or UI Icons configuration allows the new pack.
