---
name: saas-redesign
description: Redesigns a Vue 3 application's UI into a modern SaaS-style interface with a fixed vertical navigation sidebar on the left, a compact top bar in the content area, consistent spacing, and a polished professional look. Replaces the top horizontal nav bar entirely.
---

# SaaS Redesign Skill

Transforms the Vue 3 app shell from a top navigation bar into a modern SaaS layout with a fixed left sidebar. The redesign must feel complete and polished — not a partial port.

---

## Mandatory delegation rule

**ANY change to a `.vue` file MUST be delegated to the `vue-expert` subagent.**
Do not edit `.vue` files directly. Delegate all frontend work as a single, fully-specified task.

---

## Target layout

```
┌──────────┬──────────────────────────────────────────────┐
│          │  [Top bar: page title + FilterBar]            │
│ Sidebar  ├──────────────────────────────────────────────┤
│  240px   │                                              │
│ (fixed)  │   <router-view />  (scrollable content)     │
│          │                                              │
│          │                                              │
│  [User]  │                                              │
└──────────┴──────────────────────────────────────────────┘
```

- Sidebar is fixed, full-height, does not scroll with content
- Main area is a flex column: top bar (sticky) + scrollable page content
- No horizontal top nav bar remains

---

## Design tokens

Use these exact values throughout. They are already consistent with the app's existing palette.

```css
--sidebar-bg:        #0f172a;   /* dark slate — sidebar background */
--sidebar-width:     240px;
--sidebar-border:    #1e293b;   /* subtle divider between sidebar and content */
--sidebar-text:      #94a3b8;   /* default nav label color */
--sidebar-text-hover:#e2e8f0;   /* hovered nav label */
--sidebar-active-bg: #1e293b;   /* active nav item background */
--sidebar-active-fg: #f1f5f9;   /* active nav item label */
--sidebar-accent:    #3b82f6;   /* active indicator bar / accent */

--topbar-bg:         #ffffff;
--topbar-border:     #e2e8f0;
--topbar-height:     56px;

--content-bg:        #f8fafc;
--content-padding:   1.5rem 2rem;
```

---

## Sidebar anatomy

### 1. Brand section (top)
```
┌─────────────────────┐
│  ■  FactoryOps      │  ← logo mark (SVG square) + company name
│     Inventory       │  ← subtitle in smaller muted text
└─────────────────────┘
```
- Height: ~72px, padding: 0 16px
- Logo mark: 28×28px SVG with rounded corners, `#3b82f6` fill
- Brand name: 15px, font-weight 600, color `#f1f5f9`
- Subtitle: 11px, color `#475569`
- Bottom border: 1px solid `#1e293b`

### 2. Navigation items (middle, flex-grows to fill space)
Each item:
```
  [icon]  Label
```
- Padding: 10px 12px
- Gap between icon and label: 10px
- Icon size: 18×18px SVG (stroke, not fill — `currentColor`, strokeWidth 1.5)
- Border-radius: 7px
- Margin: 2px 8px
- Default state: color `#94a3b8`, background transparent
- Hover: color `#e2e8f0`, background `#1e293b`
- Active: color `#f1f5f9`, background `#1e293b`, left border 3px solid `#3b82f6`
  - The 3px border replaces the left margin on active items (use padding-left compensation)

**Nav items and their SVG icons** (Heroicons outline style — use these exact paths):

| Route | Label (use `t()`) | SVG path |
|-------|-------------------|----------|
| `/` | `t('nav.overview')` | `M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6` |
| `/inventory` | `t('nav.inventory')` | `M20 7l-8-4-8 4m16 0l-8 4m8-4v10l-8 4m0-10L4 7m8 4v10M4 7v10l8 4` |
| `/orders` | `t('nav.orders')` | `M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2` |
| `/spending` | `t('nav.finance')` | `M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z` |
| `/demand` | `t('nav.demandForecast')` | `M7 12l3-3 3 3 4-4M8 21l4-4 4 4M3 4h18M4 4h16v12a1 1 0 01-1 1H5a1 1 0 01-1-1V4z` |
| `/reports` | `'Reports'` | `M9 17v-2m3 2v-4m3 4v-6m2 10H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z` |

### 3. Footer section (bottom of sidebar)
Stacked vertically, separated from nav by a top border (`#1e293b`):

```
┌─────────────────────┐
│  [globe]  EN / 日本語 │  ← LanguageSwitcher (restyled inline)
│  [avatar] Name      │  ← ProfileMenu (restyled inline)
│           Role      │
└─────────────────────┘
```
- Each item: padding 10px 16px
- Avatar: 32px circle, background `#1e293b`, initials in `#94a3b8`
- Name: 13px, `#e2e8f0`; Role: 11px, `#475569`
- Clicking the user row opens the existing `showProfileDetails` modal
- Clicking the tasks icon (optional: small bell/checkmark icon next to user) opens `showTasks`

---

## Top bar (inside content area)

```
┌──────────────────────────────────────────────────┐
│  Page title (dynamic)          [FilterBar pills] │
└──────────────────────────────────────────────────┘
```
- Height: `--topbar-height` (56px)
- Background white, bottom border `#e2e8f0`
- Sticky at top of the content column (not the whole viewport)
- Left side: current page title (derive from route, e.g. "Dashboard", "Inventory")
  - 15px, font-weight 600, color `#0f172a`
- Right side: `<FilterBar />` component, horizontally compact
- **FilterBar** must be moved from `App.vue` (where it currently sits below the header) into this top bar. The FilterBar selects/dropdowns should render inline at reduced size.

---

## App.vue layout structure

Replace the current template with this structure:

```html
<div class="app-shell">
  <!-- Fixed sidebar -->
  <aside class="sidebar">
    <div class="sidebar-brand"> ... </div>
    <nav class="sidebar-nav">
      <router-link v-for="item in navItems" ... />
    </nav>
    <div class="sidebar-footer">
      <LanguageSwitcher />
      <div class="sidebar-user" @click="showProfileDetails = true">
        ... avatar, name, role ...
        <button @click.stop="showTasks = true">tasks icon</button>
      </div>
    </div>
  </aside>

  <!-- Scrollable content column -->
  <div class="content-column">
    <header class="content-topbar">
      <span class="page-title">{{ currentPageTitle }}</span>
      <FilterBar />
    </header>
    <main class="main-content">
      <router-view />
    </main>
  </div>
</div>
```

Key CSS:
```css
.app-shell {
  display: flex;
  height: 100vh;
  overflow: hidden;
}

.sidebar {
  width: var(--sidebar-width);
  min-width: var(--sidebar-width);
  background: var(--sidebar-bg);
  border-right: 1px solid var(--sidebar-border);
  display: flex;
  flex-direction: column;
  position: fixed;
  top: 0; left: 0; bottom: 0;
  z-index: 100;
  overflow-y: auto;
}

.content-column {
  margin-left: var(--sidebar-width);
  flex: 1;
  display: flex;
  flex-direction: column;
  height: 100vh;
  overflow: hidden;
}

.content-topbar {
  height: var(--topbar-height);
  background: var(--topbar-bg);
  border-bottom: 1px solid var(--topbar-border);
  display: flex;
  align-items: center;
  padding: 0 2rem;
  gap: 1rem;
  position: sticky;
  top: 0;
  z-index: 50;
  flex-shrink: 0;
}

.main-content {
  flex: 1;
  overflow-y: auto;
  padding: var(--content-padding);
  background: var(--content-bg);
}
```

---

## FilterBar adjustments

The FilterBar component currently renders full-width below the header. Inside the top bar it must be compact:
- Dropdowns use `font-size: 0.8rem`, reduced padding (`6px 10px`)
- Hide the "Filters" label text if present, keep only the selects + reset button
- Keep scoped styles — only adjust sizing via the parent `.content-topbar .filter-bar` selector in App.vue's unscoped styles, or pass a `compact` prop if the component supports it

If FilterBar needs structural changes, delegate that to vue-expert as well.

---

## Page title derivation

Add a `computed` property to App.vue `setup()`:

```javascript
import { useRoute } from 'vue-router'

const route = useRoute()

const pageTitles = {
  '/':          () => t('nav.overview'),
  '/inventory': () => t('nav.inventory'),
  '/orders':    () => t('nav.orders'),
  '/spending':  () => t('nav.finance'),
  '/demand':    () => t('nav.demandForecast'),
  '/reports':   () => 'Reports',
}

const currentPageTitle = computed(() => {
  const fn = pageTitles[route.path]
  return fn ? fn() : ''
})
```

---

## Global style updates

The existing global styles in `App.vue <style>` must be updated:

1. **Remove** `.top-nav`, `.nav-container`, `.nav-tabs` blocks entirely
2. **Keep** `.main-content` but remove its `max-width` and horizontal `margin: 0 auto` (the sidebar provides the layout constraint now)
3. **Keep** all `.stat-card`, `.card`, `.badge`, `table`, `.loading`, `.error` blocks — they are page-level styles still used by views
4. **Add** the sidebar/shell CSS variables and new layout rules described above

---

## What NOT to change

- `useFilters.js` — filter state management is unchanged
- `api.js` — no API changes
- Any view component (`views/*.vue`) — layout changes are shell-only
- Modal components — keep as-is, they use `position: fixed` already
- `ProfileMenu.vue` — repurpose its trigger but keep the component if needed, or inline the user display directly in the sidebar footer

---

## Execution steps for vue-expert

1. Read the current `client/src/App.vue` in full
2. Read `client/src/components/FilterBar.vue` to understand its current markup
3. Read `client/src/composables/useAuth.js` to get user name/role/avatar fields
4. Implement all changes to `App.vue` (template + script + style)
5. If FilterBar needs sizing changes, update `FilterBar.vue` as well
6. Verify there are no leftover references to `.top-nav` or `.nav-container` in any file

After changes, confirm:
- Sidebar renders on the left at 240px wide with dark background
- Active route is highlighted with left accent bar
- FilterBar appears in the top bar on the right
- Main content scrolls independently without moving the sidebar
- All 6 nav routes are functional
- Profile modal and tasks modal still open correctly
- No horizontal scrollbar on the page
