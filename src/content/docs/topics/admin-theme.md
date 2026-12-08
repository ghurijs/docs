---
title: The admin theme
description: Give the Ghuri admin a modern look with @ghuri/admin-theme - a Tailwind skin with a sidebar, light and dark modes, tabs, icons and branding settings.
---

`@ghuri/admin-theme` is an opt-in skin for [the admin](/docs/topics/admin/). `@ghuri/admin` keeps its
Django look as the default; the theme replaces the pages through the admin's
[theme API](/docs/topics/admin-reference/) without changing how you write `ModelAdmin` classes. It plays
the role django-unfold plays for Django.

You get a sidebar with search, collapsible apps and pinned models, card tables, light and dark
modes, a mobile layout, tabs on long forms, icons, date and time pickers, a side drawer for adding
related objects, richer form fields, a dashboard, and settings for your logo, name and accent
colour.

## Install

```bash
npm install @ghuri/admin-theme
```

Add its app config after `AdminConfig`:

```ts title="src/settings.ts"
import { AdminConfig } from '@ghuri/admin'
import { AdminThemeConfig } from '@ghuri/admin-theme'

export default defineSettings((env) => ({
  INSTALLED_APPS: [
    // …
    AdminConfig,
    AdminThemeConfig,
  ],
}))
```

Every `AdminSite` without a theme of its own now uses the skin. To theme one site only, leave the
app config out and set `mySite.theme = adminTheme` (imported from `@ghuri/admin-theme`).

There is no build step in your project. The package compiles its Tailwind stylesheet when it is
built, and the admin serves it as a static file. Icons are inline SVG and nothing loads from a CDN,
so it runs on Cloudflare Workers as well as on Node.

## Settings

Everything lives under one optional key, `ADMIN_THEME`:

```ts title="src/settings.ts"
ADMIN_THEME: {
  SITE_NAME: 'Bariri Bajar',
  SITE_LOGO: 'store', // an icon name, a raw '<svg …>' string, or an image URL
  ACCENT: '#7c3aed',
  ENVIRONMENT: { label: 'Staging', color: 'amber' },
  async SIDEBAR_BADGES(ctx) {
    return {
      'shop.product': await Product.objects.count(), // a plain count
      'shop.order': { count: await pendingOrders(), tone: 'attention' }, // amber pill
    }
  },
  ICONS: { shop: 'shopping-bag', 'shop.order': 'receipt' },
  TABS: { 'shop.order': true },
  TIME_FORMAT: '24h', // pickers: '12h' (default) or '24h'
  TIME_STEP_MINUTES: 15, // times listed by the pickers (default 30)
  MARKDOWN: { 'shop.product': ['description'] },
  DASHBOARD: { widgets: [/* see "Dashboard" below */] },
}
```

| Key | What it does |
|---|---|
| `SITE_NAME`, `SITE_LOGO` | The name and logo in the sidebar and on the login page. The name defaults to the site's `siteHeader` |
| `ACCENT` | One colour that drives the logo tile, the active sidebar item, primary buttons, links and focus rings |
| `ENVIRONMENT` | A badge in the top bar, so nobody edits production by mistake. Hidden when unset |
| `SIDEBAR_BADGES` | Counts next to models, keyed by `app_label.model_name`. A number is a plain count; `tone: 'attention'` or `'danger'` draws a pill |
| `ICONS` | Icons for apps (`app_label`) and models (`app_label.model_name`) |
| `TABS` | Turns on tabs for a model's change form (see below) |
| `TIME_FORMAT`, `TIME_STEP_MINUTES` | How the time pickers show and list times |
| `MARKDOWN` | Fields that get the Markdown editor, per model (see "Form fields") |
| `DASHBOARD` | Widgets for the index page (see "Dashboard") |

For finer control, override the theme's CSS variables (`--ga-accent`, `--ga-radius`,
`--ga-sidebar-width`, …) from a stylesheet listed in `ADMIN_ASSETS.css`.

## Icons

The theme ships a subset of [Lucide](https://lucide.dev) icons. Set one on the admin class:

```ts title="src/shop/admin.ts"
@admin.register(Order)
export class OrderAdmin extends ModelAdmin<Order> {
  icon = 'receipt'
}
```

A model's icon comes from the `icon` property, then `ADMIN_THEME.ICONS`, then a guess from the
model's name (user, group, post, comment, tag, order, product, …), then a neutral fallback. Apps
work the same way, with `icon` on the `AppConfig`. For admins registered on a custom `AdminSite`,
use the `ICONS` setting.

## Tabs

Change forms stay as stacked cards unless an admin opts in:

```ts
class OrderAdmin extends ModelAdmin<Order> {
  tabs = true // a tab per named fieldset and per inline
}
```

Or say what shares a tab:

```ts
tabs = [
  { label: 'General', fieldsets: [0] },
  { label: 'Shipping', fieldsets: ['Shipping', 'Address'] },
  { label: 'Items', inlines: ['items'] },
]
```

A tab containing a field error gets a red dot and the form opens on it, an inline's tab shows its
row count, and all tabs submit together. Without JavaScript every panel is shown.

## Form fields

Every field keeps the admin's real form control, so forms post, validate and work without
JavaScript. With JavaScript:

- **Dates and times** get pickers: a calendar, a time list, and both for date-times. The field stays
  typeable and reads loose input such as `Dec 15`, `1430` or `2:30p`. Date-times are shown in UTC.
- **Related fields** get change, add and view buttons (the admin's
  [related-object links](/docs/topics/admin/#adding-and-changing-related-objects)). Change and add open
  the related form in a side drawer; saving it selects the new item in the form behind, which keeps
  everything already typed.
- **File and image fields** show a thumbnail with Replace and Remove, or a drop zone listing the
  file types the field accepts.
- **JSON fields** get line numbers, a badge saying whether the JSON is valid (and on which line it
  is not), and Format and Copy. Invalid JSON is stopped before the form is sent.
- **Markdown** is opt-in per field:

  ```ts
  class PostAdmin extends ModelAdmin<Post> {
    markdown = ['body']
  }
  ```

  The field gets a toolbar and Write / Preview tabs, and stores plain Markdown. The preview escapes
  HTML and only allows safe link addresses.

## Actions and filters

The admin's [actions on one object](/docs/topics/admin/#actions-on-one-object) appear as a menu on each
row, as buttons in the change form's header (the one marked `primary` is filled) and as extra save
buttons. Its [range and multiple-choice filters](/docs/topics/admin/#range-and-multiple-choice-filters)
appear as chips that open a small panel, and inside the Filters panel on phones.

## Dashboard

With `ADMIN_THEME.DASHBOARD` set, the index page becomes a dashboard built from widgets you declare.
Each widget has a function that returns its data, and receives the period chosen at the top of the
page:

```ts title="src/settings.ts"
DASHBOARD: {
  widgets: [
    {
      type: 'stat',
      title: 'Orders',
      async data({ period }) {
        return { value: await Order.objects.filter({ createdAt__gte: period.start }).count() }
      },
    },
    { type: 'stat', title: 'Pending reviews', data: async () => ({ value: 7, attention: true }) },
    {
      type: 'chart',
      title: 'Orders per day',
      kind: 'bar',
      async data({ period }) {
        return { labels: [/* … */], series: [{ label: 'This period', values: [/* … */] }] }
      },
    },
    { type: 'recent-actions', limit: 5 },
    { type: 'links', links: [{ label: 'Add product', href: '/admin/shop/product/add/' }] },
  ],
}
```

The widget types are `stat`, `chart` (bar or line, drawn by the theme with no chart library),
`table`, `recent-actions` and `links`. A widget whose function fails shows its own error and leaves
the rest of the page working. With no dashboard set, the index stays the list of apps and models.

## In the browser

- `⌘K` / `Ctrl+K` focuses the sidebar search; arrow keys and Enter open a match.
- A Light / Dark / Auto switch sits in the top bar, and again in the user menu at the foot of the
  sidebar, next to Change password and Log out.
- Change list search, filters, sorting and paging update the table in place and keep the URL in sync.
- Change forms warn before you leave with unsaved changes, and `⌘S` / `Ctrl+S` saves.
- Below 1024px the sidebar becomes a drawer and tables become row lists.

- The sidebar stays where you left it from page to page: its scroll position is kept, and so is an opened
  "Show N more" list, until you collapse that app.

Every page also works without JavaScript. Pinned models, open apps and the colour scheme are kept in
the browser's `localStorage`, per device. The sidebar's scroll position and opened "Show N more" lists
are kept in `sessionStorage`, so each browser tab has its own.
