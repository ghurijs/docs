---
title: The admin theme
description: Give the Ghuri admin a modern look with @ghuri/admin-theme - a Tailwind skin with a sidebar, light and dark modes, tabs, icons and branding settings.
---

`@ghuri/admin-theme` is an opt-in skin for [the admin](/topics/admin/). `@ghuri/admin` keeps its
Django look as the default; the theme replaces the pages through the admin's
[theme API](/topics/admin-reference/) without changing how you write `ModelAdmin` classes. It plays
the role django-unfold plays for Django.

You get a sidebar with search, collapsible apps and pinned models, card tables, light and dark
modes, a mobile layout, tabs on long forms, icons, and settings for your logo, name and accent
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

## In the browser

- `⌘K` / `Ctrl+K` focuses the sidebar search; arrow keys and Enter open a match.
- The user menu at the foot of the sidebar holds Change password, Log out and a Light / Dark / Auto
  switch.
- Change list search, filters, sorting and paging update the table in place and keep the URL in sync.
- Change forms warn before you leave with unsaved changes, and `⌘S` / `Ctrl+S` saves.
- Below 1024px the sidebar becomes a drawer and tables become row lists.

Every page also works without JavaScript. Pinned models, open apps and the colour scheme are kept in
the browser's `localStorage`, per device.
