---
description: Shopify Theme Safe Custom Development Rules
globs: ["**/*.liquid", "assets/**/*.js", "assets/**/*.css", "sections/**/*.liquid", "snippets/**/*.liquid", "templates/**/*.json", "templates/**/*.liquid", "config/**/*.json", "locales/**/*.json"]
alwaysApply: true
---

# Shopify Theme Safe Custom Development Rules

## Goal
Build theme changes that are safe, update-friendly, editor-friendly, responsive, design-consistent, and isolated. Support old and new themes, but prefer Online Store 2.0 best practices whenever the existing theme supports them.

## Compatibility
Detect the theme type before changing code. Never assume Dawn, Impact, Horizon, or any architecture unless confirmed by the existing files.

- JSON templates present → prefer OS 2.0 patterns: sections, blocks, app blocks, dynamic sources, metafields, metaobjects.
- Only Liquid templates → keep changes compatible; do not force OS 2.0-only structures.

## Design Consistency
New sections, snippets, and components must visually match the existing theme. Before writing markup or styles, check existing sections, snippets, CSS classes, theme settings, and design tokens (colors, typography, spacing, border radius, shadows, buttons, cards, grids, animations).

- Reuse existing theme patterns instead of inventing a foreign design.
- If an existing component is useful but needs changes, duplicate it as `custom-*` and adapt the copy.
- Never ship sections that look visually disconnected from the theme.

## Custom Code Separation
Prefer new custom files over editing original theme files.

- Naming: sections, snippets, assets, CSS classes, and data attributes use `custom-*`.
- Keep large custom logic out of core theme files.
- If editing a core file is unavoidable, mark the custom code with the markers below.

## Required Custom Code Markers
Each marker should carry Purpose, Date, and Dependency.

```liquid
{% comment %} CUSTOM START — Purpose: | Date: | Dependency: {% endcomment %}
...
{% comment %} CUSTOM END {% endcomment %}
```
```css
/* CUSTOM START — Purpose: | Date: | Dependency: */
...
/* CUSTOM END */
```
```js
// CUSTOM START — Purpose: | Date: | Dependency:
...
// CUSTOM END
```

## Original Theme Protection
- Never delete original sections, snippets, templates, or assets without explicit instruction.
- When adapting an existing section, snippet, or component, duplicate it as `custom-*` and keep the original as fallback.
- Do not remove schema settings until all template usage is checked.
- Do not overwrite theme-wide behavior unless required.
- Do not modify cart, product, variant picker, quick add, filters, search, or checkout logic without checking existing dependencies.

## Section Isolation
Every custom section must work multiple times on the same page.

- Use `section.id` for unique wrappers; scope CSS and JS to that wrapper.
- Avoid global IDs (`#slider`, `#modal`, `#tabs`, `#accordion`) and global selectors that affect other sections.
- One section instance must never change another.

```liquid
<section id="custom-{{ section.id }}" class="custom-section" data-section-id="{{ section.id }}">
```
```js
const section = container.closest('[data-section-id]');
if (!section) return;
```

## Theme Editor Support
The editor re-renders sections without a full reload, so do not rely only on `DOMContentLoaded`.

- Handle `shopify:section:load` / `shopify:section:unload` and `shopify:block:select` / `shopify:block:deselect`.
- On unload, clean up event listeners, sliders, observers, timers, and intervals.

## Liquid
- Use `{% render %}`, never `{% include %}`.
- Keep Liquid readable; use snippets for reusable markup and pass variables explicitly.
- Make merchant-editable content editable via schema settings, dynamic sources, metafields, or metaobjects — never hardcode it.
- Avoid heavy loops over large collections and hiding business logic in Liquid.
- Do not assume a product, collection, customer, or cart object exists without checking context.

## Schema / Editor
Every custom section must be cleanly configurable in the Theme Editor.

- Clear labels, useful defaults, fallback values, and presets when reusable.
- Use blocks only when they improve merchant editing; avoid overloaded mega-schemas and vague setting IDs.
- Never hardcode text, images, links, colors, or layout values that should be editable.
- Group settings logically: Content, Layout, Colors, Typography, Spacing, Mobile, Advanced.
- Expose enough control for real use while keeping the editor clean and understandable.

## Global vs Section Styling
Custom sections inherit the global theme design by default.

- Reuse existing theme settings or CSS variables for colors, typography, spacing, buttons, cards, and layout.
- Add section-specific overrides only when useful.
- If custom colors are added, let the merchant choose global theme colors or section-specific colors.

```liquid
{% assign use_custom_colors = section.settings.use_custom_colors %}
```

## Responsive
Every custom section must be 100% responsive, mobile-first where possible: working desktop, tablet, and mobile layouts; mobile spacing, typography, and image behavior; no horizontal overflow, broken grids, unreadable text, or unusable touch targets. If desktop and mobile differ strongly, expose reasonable editor settings for both without overloading the schema.

## CSS
- Scope custom CSS by section wrapper or custom class; avoid global pollution and overwriting core classes.
- Prefer existing theme classes and CSS variables (colors, spacing, radius, typography, reusable values).
- Avoid `!important` unless unavoidable; keep CSS small and relevant.
- Do not introduce Tailwind, SCSS, CSS Modules, or build tooling unless the project already uses it.

## JavaScript
- Use JS only where HTML/CSS/Liquid cannot solve it cleanly; keep it progressive-enhancement friendly.
- No global component init unless intentional; no duplicate listeners; use event delegation when useful.
- Do not break cart, variant picker, quick add, predictive search, filters, or the theme editor.
- Do not assume jQuery or global theme objects exist; verify in the current theme.
- Do not add Webpack, Rollup, or Vite unless a build pipeline already exists.

## Assets
- Put custom CSS/JS in `assets/custom-*.css` / `assets/custom-*.js`, loaded only where needed.
- Do not append large code to `theme.css`, `base.css`, `theme.js`, or vendor bundles.
- Do not duplicate libraries the theme already includes.

## Data / Content Architecture
Prefer, in order: (1) native theme setting, (2) section/block setting, (3) dynamic source, (4) metafield, (5) metaobject, (6) custom Liquid/code. Avoid hardcoding product, collection, page, text, image, or URL content merchants may need to edit.

## Performance
- Minimize JS; prefer native browser features.
- Use the Shopify CDN and `image_url`; lazy-load non-critical images.
- Don't load heavy libraries for small UI behavior or duplicate slider/library instances.
- Keep DOM and Liquid loops lean; consider Lighthouse and Theme Check before finalizing.

## Accessibility
- Semantic HTML first: buttons for actions, links for navigation.
- Meaningful alt text unless decorative; keyboard-accessible interactive elements; visible focus states; readable contrast.
- Use ARIA only when semantic HTML is not enough.

## Final Self-Check Before Returning Code
- Custom code separated or clearly marked; original theme intact (no core files edited when a custom section/snippet would work).
- Design matches the theme; existing snippets, components, and classes were checked and reused first.
- Section works as multiple instances; unique IDs; CSS scoped; JS scoped and editor-safe (load/unload handled, init runs on re-render).
- Merchant-editable content lives in schema/metafields/metaobjects; colors, layout, and spacing are configurable without overloading the editor.
- Responsive on mobile, tablet, and desktop (no desktop-only designs); uses `{% render %}` not `{% include %}`; no unnecessary libraries or build tools.
- Compatible with the existing theme generation (no assumed Dawn/jQuery/global objects); Theme Check and Lighthouse concerns considered.
