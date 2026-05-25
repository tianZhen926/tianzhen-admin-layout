# Admin Style System

Use this reference when adding or revising a backend management view in the Vue admin client.

## Project Anchors

- Admin app: `天真博客/blog`
- Global theme and reusable layout rules: `src/assets/main.css`
- Application shell, sidebar, breadcrumb and tabs: `src/views/menu/index.vue`
- Standard list example: `src/views/permissionManage/index.vue`
- Rich form/dialog example: `src/views/workManage/index.vue`
- Split editor example: `src/views/essay/editor.vue`

If the repository has moved, find these files by name rather than depending on an absolute path.

## Visual Tokens

Keep these meanings stable and edit the global variables rather than scattering new colors:

```css
:root {
  --admin-bg: #fafafa;
  --admin-surface: #ffffff;
  --admin-surface-soft: #f2f6fc;
  --admin-sidebar: #2f4056;
  --admin-sidebar-text: #a7b1c2;
  --admin-header-bg: #f2f6fc;
  --admin-text: #333333;
  --admin-muted: #65758b;
  --admin-border: #dfe6ef;
  --admin-active: #009688;
  --admin-active-hover: #00897b;
  --admin-danger: #ff5722;
  --admin-block-radius: 10px;
  --admin-block-shadow: 0 4px 14px rgba(47, 64, 86, 0.1);
}

html.dark {
  --admin-bg: #18242d;
  --admin-surface: #22313d;
  --admin-surface-soft: #2a3a48;
  --admin-text: #edf5f7;
  --admin-border: #3c4f62;
  --admin-block-shadow: 0 4px 14px rgba(0, 0, 0, 0.24);
}
```

## Shell Rules

- Keep sidebar deep blue-gray and active navigation teal.
- Keep top/header and breadcrumb surfaces pale blue-gray in light mode.
- Keep tabs visually lightweight; the tab strip itself has no enclosing outer card border.
- Keep active tab emphasis to the teal top inset indicator.
- Use the same block radius and shadow on breadcrumb surfaces that behave as content blocks.

## Standard List Page

Use this DOM order:

```vue
<div class="resource-page">
  <div class="page-heading">
    <div>
      <h2>资源管理</h2>
      <p>维护资源内容和启用状态。</p>
    </div>
    <div class="heading-actions">
      <el-button @click="fetchList"><el-icon><Refresh /></el-icon>刷新</el-button>
      <el-button type="primary" @click="openAdd"><el-icon><Plus /></el-icon>新增资源</el-button>
    </div>
  </div>

  <el-form :model="queryForm" class="filter-panel" label-width="82px">
    <el-row :gutter="14">
      <el-col :xs="24" :sm="12" :lg="7">...</el-col>
      <el-col :xs="24" :sm="12" :lg="7">...</el-col>
      <el-col :xs="24" :sm="12" :lg="6">...</el-col>
    </el-row>
    <div class="filter-actions">...</div>
  </el-form>

  <el-table v-loading="loading" :data="rows">...</el-table>
  <el-pagination class="pagination" ... />
</div>
```

List behavior:

- Keep filters on one line at normal desktop widths; allow overflow or wrapping only for small screens.
- Put the primary action in the heading, not inside the table.
- Keep operation columns narrow and fixed to the right where helpful.
- Put all binary states in a label-free switch:

```vue
<el-switch
  v-model="row.status"
  :active-value="1"
  :inactive-value="0"
  @change="handleStatusChange(row)"
/>
```

Do not add `active-text`, `inactive-text`, status pills beside the switch, or duplicate wording in a compact table cell.

## Blocks And Spacing

- Apply `var(--admin-block-radius)` and `var(--admin-block-shadow)` to page headings, filters, search bars, tables, pagination bands, main form panels, and dialogs.
- Use the existing global styles for shared blocks; add scoped CSS only for page-specific internals.
- Maintain 16-18px gaps between principal page blocks.
- Avoid cards inside cards. Dialog internals may use one framed upload or permission-tree panel when it clarifies interaction.

## Dialog Layout

Recommended dialog approach:

```vue
<el-dialog
  v-model="visible"
  width="min(920px, calc(100vw - 32px))"
  destroy-on-close
>
  <el-form label-width="92px">
    <el-row :gutter="14">
      <el-col :xs="24" :sm="12">短字段</el-col>
      <el-col :xs="24">描述、链接、上传器或编辑器</el-col>
      <el-col :xs="24" :sm="12" :lg="6">紧凑辅助字段</el-col>
    </el-row>
  </el-form>
</el-dialog>
```

- Full row: upload cover, audio/URL values, descriptions, Markdown areas, permission trees.
- Two columns: names, category selectors, medium metadata.
- Four columns only at large widths: year, color, sort, status and similarly compact controls.
- Ensure input numbers, color-picker combinations and switches never collide with adjacent labels.

## Quality Checks

- Run `npm run type-check`.
- Inspect an existing running admin page after layout changes; check both common desktop and constrained dialog widths.
- Verify dark theme whenever changing surfaces, text, borders, tables, dialogs, or global variables.
- Leave backend service start/restart to the user.
