# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

HTML Academy student project "Sedona" — a static multi-page hotel/travel website with no build system, bundler, or package manager. Pure HTML, CSS, and vanilla JS only.

Live URL: https://irina-64.github.io/314909-sedona-3/

## Checking and Linting

There is no `package.json`. Run tools directly if installed globally:

```bash
# Lint CSS
npx stylelint style/style.css

# Check JS syntax
node --check scripts/modal.js
```

Open pages directly in a browser — no dev server needed.

## Architecture

Three pages, one stylesheet, one script:

| File | Purpose |
|---|---|
| `index.html` | Main page: hero, advantages, services, search CTA, subscription |
| `catalog.html` | Hotels catalog: breadcrumbs, filter form, card grid, pagination |
| `modal.html` | Standalone modal search screen |
| `style/style.css` | All styles — single file, no preprocessor |
| `scripts/modal.js` | Modal open/close + guest count controls, loaded with `defer` |

Images live in `img/` organized by section (`header/`, `hero/`, `catalog/`, `footer/`, `modal/`, `popup/`). Fonts (`PT Sans` 400/700) are local in `fonts/`.

## Key Constraints

- **Fixed desktop layout** — content width `1200px`, centered. No responsive breakpoints.
- **No external dependencies** — no CSS frameworks, component libraries, or runtime dependencies.
- **No vendor prefixes** — Stylelint enforces `property-no-vendor-prefix` and `value-no-vendor-prefix`.
- **No `!important`** — enforced by Stylelint.
- **No ID selectors** — `selector-max-id: 0`.
- **Max nesting depth: 2** (except inside `@media`).
- **Hex colors**: lowercase, long form (e.g. `#ffffff` not `#fff` or `#FFF`).
- **`color-named: never`** — never use named colors.
- **2-space indentation**, LF line endings, UTF-8 (EditorConfig).

## HTML Conventions

- `data-test` attributes mark major regions: `header`, `main`, `hero`, `advantages`, `search`, `filter`, `catalog`, `subscribe`, `footer`.
- Modal is toggled via `data-modal`, `data-modal-open`, `data-modal-close` attributes — JS queries these.
- Semantic landmarks required: `header`, `main`, `footer`, `nav`, `section`.
- `aria-current="page"` on the active nav item.
- Icon-only controls need hidden text for accessibility.
- Forms submit to `https://echo.htmlacademy.ru/`.
- Logo always links to `index.html`; phone uses `tel:` link.

## JavaScript Conventions

- `const` by default, named handlers, cached DOM references.
- Add/remove `document`-level listeners only while modal is open.
- Do not use `innerHTML` for user-provided content.

---

# HTML Academy Sedona Layout — Project Spec (ТЗ)

> Binding technical specification for this project. Follow it for **every**
> change. When a screenshot and this spec disagree, this spec wins.

## When To Use

Use this spec for every change in the Sedona HTML Academy layout:
`index.html`, `catalog.html`, `modal.html`, `style/style.css`, local images,
fonts, and small vanilla JavaScript needed for interface behavior.

## Project Baseline

- Build plain HTML and CSS with progressive enhancement.
- Do not add CSS frameworks, component libraries, bundlers, or external runtime
  dependencies.
- Keep the fixed desktop layout from the mockup: content width is `1200px`,
  centered on a grey page background with a light site shadow.
- Use local PT Sans fonts from `fonts/`.
- Treat the styleguide and interface states as higher priority than individual
  page screenshots when they differ.
- Keep Chrome, Firefox, and Safari compatibility in mind.

## Required Pages And Screens

- `index.html`: main page with hero, advantages, service, search CTA,
  subscription form, footer, and modal trigger.
- `catalog.html`: hotels page with breadcrumbs, filter form, sorting/view
  controls, product cards, pagination, subscription form, and footer.
- `modal.html`: modal search screen, used as the separate modal-state screen.

## Mandatory Technical Requirements

- Logo is always a link to `index.html`.
- Footer HTML Academy logo links to `https://htmlacademy.ru/intensive/htmlcss`.
- Phone number uses a `tel:` link.
- Search and favorites header icons are links to separate placeholder pages.
- Header "Хочу сюда!" is a link to a separate placeholder page.
- Main hero text "Welcome to the gorgeous Sedona, because the Grand Canyon
  sucks!" is a content image with meaningful alternative text.
- Hero background fills the block width and has the white lower mask.
- Service icons for housing, food, and souvenirs are decorative.
- Subscription forms use `required`, do not submit empty email, and send to
  `https://echo.htmlacademy.ru/`.
- The search CTA opens the hotel-search modal.
- Catalog "Гостиницы" navigation item is current and does not link to itself.
- Breadcrumb home icon links to `index.html`.
- Catalog filter is a form sent to `https://echo.htmlacademy.ru/`.
- Filter reset is a real `type="reset"` control.
- Price range controls are interactive.
- View controls are links with GET parameters:
  `catalog.html?view=tile`, `catalog.html?view=card`,
  `catalog.html?view=list`.
- Product card "Подробнее" links to a placeholder hotel detail page.
- Favorite buttons are real buttons; state switching is not required.
- Current pagination item is not interactive and has no hover/focus/active
  states.

## HTML Quality Rules

- Use semantic landmarks: `header`, `main`, `footer`, `nav`, `section`,
  headings, forms, lists.
- Use links only for navigation and buttons for actions.
- Add `aria-current="page"` to the current navigation item.
- Keep hidden text for icon-only controls.
- Use content images via `img` with useful `alt`; decorative images should be
  CSS backgrounds or empty-alt hidden images.
- Avoid dead `href="#"` except where it is intentionally used for CSS-only
  fallback behavior and has no better static destination.

## CSS Quality Rules

- Keep styles in `style/style.css`.
- Follow the existing class naming style and avoid introducing unused classes.
- Preserve visible focus states for interactive controls.
- Do not add responsive breakpoints: the technical specification says the
  layout is not adaptive.
- Reuse existing color variables and button state patterns where possible.

## JavaScript Rules

- Use small vanilla JavaScript only where HTML/CSS cannot provide the required
  interaction cleanly.
- Store scripts in `scripts/` and load them with `defer`.
- Use `const` by default, named handlers, and cached DOM references.
- Do not use `innerHTML` for user-provided content.
- Add and remove document-level handlers only while the modal is open.

## Verification Checklist

- Check all three pages open without console-breaking script errors.
- Run JavaScript syntax checks with `node --check` for every local script.
- Confirm key HTML requirements by searching for links, forms, `required`,
  `type="reset"`, range controls, and active pagination markup.
- If a browser is available, visually inspect `index.html`, `catalog.html`,
  and `modal.html` at the fixed desktop width.
