---
name: saas-ui-redesign
description: Redesign a Vue 3 application's UI into a modern SaaS-style interface - replace the top navigation bar with a collapsible vertical sidebar on the left, apply a consistent spacing and type scale through design tokens, and polish cards, tables, forms, and modals. Use when the user asks to modernize, restyle, or "make professional" a Vue 3 app, move navigation to a sidebar, or fix inconsistent spacing across views.
---

# SaaS UI Redesign for Vue 3

This skill changes how the app looks and how its layout is structured. It must not change behavior. Data loading, API calls, filters, routing targets, i18n keys, and emitted events stay exactly as they are. If a visual change seems to need a logic change, stop and ask the user first.

## Ground rules

1. **Read the project instructions first.** Check `CLAUDE.md`, `client/CLAUDE.md`, and `.claude/agents/`. If the project requires `.vue` work to go through a specialist subagent (this repo requires `vue-expert`), delegate each phase below to that agent with a precise brief. Do not edit `.vue` files directly.
2. **Respect the existing design system.** If the project defines colors or rules (for example "slate palette, no emojis in UI"), map the tokens in `references/design-tokens.css` onto those values. Do not introduce a new palette.
3. **No new dependencies without asking.** Use inline SVG for icons, not an icon package. A UI framework (Tailwind, Vuetify, PrimeVue) is a separate decision the user has to make.
4. **Comment non-obvious logic.** Add a short comment explaining the reason for anything a reader would question, such as exact-match active links, breakpoint-driven drawer state, or `localStorage` persistence.
5. **Work in phases and verify after each one.** Do not restyle every view in a single pass.

## Phase 1 - Audit (read only)

Collect these before changing anything:

- **App shell:** the root component (usually `App.vue`) with its header, nav, and `<router-view>` wrapper.
- **Routes:** the router config (`main.js` or `router/index.js`). Note every path, and treat `/` separately (see the active state notes in Phase 3).
- **Nav labels:** whether labels come from i18n (`t('nav.x')`) or are hard-coded. Keep i18n calls as they are and point out any hard-coded labels to the user.
- **Header extras:** anything else in the top bar, such as a language switcher, profile menu, search, or global filter bar. Each one needs a new home.
- **Global styles:** where they live, any CSS variables already defined, and the colors, spacings, radii, and font sizes that actually appear. Use grep to find the most common hard-coded values.
- **Per-view patterns:** how views structure page headers, stat cards, tables, and modals. Look for duplicated CSS you can consolidate into shared classes.

Give the user a short summary of the audit and the target layout before Phase 2.

## Phase 2 - Design tokens

Copy `references/design-tokens.css` into the app's global stylesheet (the unscoped `<style>` in `App.vue`, or `src/styles/tokens.css` imported from `main.js`). Change the color values to match the project's palette. Keep the token names.

Then replace hard-coded values in global styles with tokens. Scoped view styles get converted in Phase 4.

Spacing rules the rest of the redesign depends on:

- Use only the 4px-based scale (`--space-1` through `--space-12`). Do not use arbitrary pixel values for padding, margin, or gap.
- Page content padding is `--space-8` on desktop and `--space-4` on mobile.
- The gap between cards in a grid is `--space-6`. Padding inside a card is `--space-6`.
- The gap between a section header and its content is `--space-4`.
- Use `gap` on grid and flex containers instead of margins on children.

## Phase 3 - App shell with sidebar

Target structure:

```
+-----------+--------------------------------------------+
| Logo      | Topbar: page title | filters | lang | user |
|           +--------------------------------------------+
| Nav item  |                                            |
| Nav item  |   <router-view>  (max-width container)     |
| Nav item  |                                            |
|           |                                            |
| --------- |                                            |
| Collapse  |                                            |
+-----------+--------------------------------------------+
```

Implementation requirements:

- **Layout:** use CSS Grid on the root, with `grid-template-columns: var(--sidebar-width) 1fr`. The sidebar uses `position: sticky; top: 0; height: 100vh`, and its nav list gets `overflow-y: auto`. The main column scrolls normally.
- **Component:** extract `AppSidebar.vue` (and `AppTopbar.vue` if the topbar has more than two things in it). Keep nav items in an array (`{ to, labelKey, icon }`) and render them with `v-for`, keyed by `to`.
- **Active state:** use `router-link`'s built-in classes. Do not compare `$route.path` by hand. Give the `/` link the `exact` behavior by styling `.router-link-exact-active` for it, because otherwise `/` matches every route. Give the other links `.router-link-active` so nested routes keep the parent highlighted. Active style is a subtle tinted background, a 3px left accent bar, and a stronger text color.
- **Icons:** an 18-20px inline SVG for each item, using `stroke="currentColor"` so it follows the text color. No emojis.
- **Collapse (desktop):** a toggle at the bottom of the sidebar switches `--sidebar-width` between `--sidebar-width-expanded` (240px) and `--sidebar-width-collapsed` (64px). Collapsed mode shows only icons, with the label kept in `title` and `aria-label`. Save the state in `localStorage` and read it at startup.
- **Mobile (below 1024px):** the sidebar becomes an off-canvas drawer opened by a menu button in the topbar, with a backdrop overlay. Close it on route change (watch `$route`), on backdrop click, and on Escape. Lock body scroll while it is open.
- **Topbar:** sticky, white or surface background, bottom border. Shows the current page title (from route meta or the active nav item), then the global filter bar if the app has one, then the existing language switcher and profile menu, with no changes to their behavior. If the filter bar is too wide for the topbar, place it as a sticky strip directly under the topbar instead.
- **Accessibility:** wrap the nav in `<nav aria-label="Main">`, add `aria-current="page"` (router-link does this automatically), give the toggle buttons `aria-expanded`, show a visible `:focus-visible` ring, and keep the text contrast ratio at 4.5:1 or above.
- Remove the old top-nav markup and its CSS completely. Do not leave dead styles behind.

## Phase 4 - Polish views and components

Go through the views one at a time, starting with the most-used one (usually the dashboard). For each view:

- **Page header:** the title (`--text-2xl`, semibold) and an optional muted subtitle on the left, primary actions on the right. Do not repeat a title the topbar already shows.
- **Stat / KPI cards:** a muted label, a large value (`--text-3xl`, tabular numbers), and an optional delta shown with status color plus an arrow or sign, not color alone. Lay them out in an auto-fit grid: `repeat(auto-fit, minmax(220px, 1fr))`.
- **Cards:** `--color-surface` background, a 1px `--color-border` border, `--radius-lg`, and `--shadow-sm`. Do not stack heavy shadows.
- **Tables:** a sticky header row with muted uppercase `--text-xs` labels, `--space-3` cell padding, row hover tint, right-aligned and `tabular-nums` numbers, and pill-shaped status badges. Put wide tables inside an `overflow-x: auto` wrapper.
- **Buttons:** primary, secondary, ghost, and danger variants, all the same height (36px), `--radius-md`, with visible focus and disabled states.
- **Forms and filters:** inputs and selects the same height as buttons, with labels above the fields and consistent `--space-2` spacing between label and field.
- **Modals:** max width 560px (840px for detail views), `--radius-lg`, `--shadow-lg`, a header with a close button, a scrollable body, and a footer with actions aligned right.
- **Charts:** keep the existing chart logic. Change only colors (tokens), font sizes, gridline color (`--color-border`), and spacing.
- **Empty, loading, and error states:** every data region needs all three. Use skeleton blocks or a muted spinner for loading, a muted message for empty, and a status-red message for errors.

Move repeated classes (`.card`, `.stat-card`, `.badge`, `.btn`, `.table`) into global styles. Delete the scoped duplicates in views only after the global version renders correctly.

## Phase 5 - Verify

Make sure the dev servers are running (use the project's `start` skill if it has one). Then use Playwright:

1. Visit every route at 1440px, 1024px, and 390px wide. Take a screenshot of each one and look at it.
2. Check for each route:
   - The correct nav item is highlighted, and only one item.
   - There is no horizontal page scroll.
   - Spacing between cards is the same as on other views.
   - Text does not overflow in collapsed or mobile mode.
3. Test the interactions: collapse toggle (and that it persists after a reload), opening and closing the mobile drawer (button, backdrop, Escape, and navigating to another route), every modal, every filter, and switching the language. Translated labels must still fit.
4. Read the browser console. A clean redesign adds no new errors or warnings.
5. Confirm that data and behavior match the screenshots from before the change. Numbers, filters, and modals must work as they did.

If the project has a code-reviewer agent, run it on the diff afterwards.

## Report back

Summarize for the user:
- The files you added or changed.
- The token mapping you chose.
- Anything you intentionally left alone.
- Problems the redesign uncovered but did not fix, such as hard-coded labels, broken endpoints, or unrouted views.

Include the before and after screenshots of the main view.
