---
name: tianzhen-admin-layout
description: Maintain and extend the Vue 3 + Element Plus backend management UI for "天真的博客" in its established modern deep-teal visual system. Use when Codex edits the admin frontend under the Tianzhen blog project, adds or restyles management list pages, search/filter panels, tables, pagination, dialogs, status controls, sidebar/header/tabs/breadcrumbs, light/dark themes, or fixes inconsistent admin layout and color styling.
---

# Tianzhen Admin Layout

Apply the existing admin design system instead of inventing page-local styling.

## Start

1. Locate the admin frontend, currently `天真博客/blog`.
2. Read `src/assets/main.css`, `src/views/menu/index.vue`, and the nearest matching page before editing.
3. Read [references/admin-style-system.md](references/admin-style-system.md) when creating a page, dialog, theme treatment, or layout repair.
4. Preserve APIs, persisted data, and unrelated dirty worktree changes. Do not add fake frontend data.
5. Do not start or restart Java/backend services; the user manages service lifecycle.

## Page Contract

- Build management pages in this order: heading/action row, one-line filter panel, table, pagination.
- Use `.page-heading`, `.heading-actions`, `.filter-panel`, `.pagination`, and shared Element Plus table styling before adding page-specific CSS.
- Use `var(--admin-block-radius)` and `var(--admin-block-shadow)` for content blocks and dialogs.
- Keep action buttons right-aligned and stable; use Element Plus icons for clear commands.
- Render binary status with `el-switch` without `active-text` or `inactive-text`.
- Keep list pages operational and compact: no hero content, decorative panels, or nested cards.

## Dialog Contract

- Use aligned labels and responsive grid columns.
- Give long URLs, upload regions, descriptions, editors, and previews a full row.
- Do not fit four fields into columns narrower than their controls. Use two columns at medium widths and four only when space permits.
- Keep the footer actions in the standard dialog footer with cancel before primary save.

## Theme Contract

- Use the shared teal admin variables and Element Plus variables already defined globally.
- Maintain light and dark behavior together; never introduce fixed white surfaces or unreadable hardcoded text into theme-aware pages.
- Reserve orange-red danger styling for destructive or warning actions.

## Verify

1. Run `npm run type-check` in `天真博客/blog`.
2. If an admin dev server is already running, inspect the changed page in the browser at normal and narrow widths; do not start backend services for visual verification.
3. Check heading, filter row, table, pagination, dialog alignment, status switches, and dark-theme contrast when affected.
