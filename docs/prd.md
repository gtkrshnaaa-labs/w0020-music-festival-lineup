# Product Requirements Document: Electric Orchard Music Festival

- Repository: `w0020-music-festival-lineup`
- Concept: Independent music festival lineup and schedule
- Owner: gtkrshnaaa
- Status: Implemented (v1)
- Design direction: Night-stage neon-brutalist festival poster with acid gradients and outlined type

## 1. Product Summary
Electric Orchard is a design stock independent music festival site with artist lineup, stage schedule, lineup tray, festival journal, and ticket details.

## 2. Goals
- Present artists with genre, stage, and day details.
- Make lineup planning and stage times easy to scan.
- Communicate practical festival and ticket information.
- Deliver a bold neon-brutalist poster design distinct from all other stock sites.

## 3. Non-Goals
- No user accounts, payments, or backend service in v1.
- No third-party booking, ticketing, or e-commerce API integrations.

## 4. Target Audience
Independent music fans, local festival-goers, and groups planning a summer weekend.

## 5. Brand and Visual Direction
Deep indigo stage-night canvas with acid lime, magenta, and cyan gradients, Unbounded outline display type, Inter and Space Grotesk body/labels, diagonal marquees, and neon card blocks. This repository ships a bespoke `src/styles/site.css` with no shared stock template stylesheet.

## 6. Routes and Information Architecture
| Route | Purpose |
| --- | --- |
| `index.html` | Home with hero, featured items, story band, journal preview, and visit call to action |
| `pages/artists.html` | 2027 lineup catalog with search, filters, and lineup |
| `pages/artists/<slug>.html` | Eight detail pages with facts, notes, and related items |
| `pages/journal.html` | Journal index |
| `pages/journal/<slug>.html` | Four full journal articles |
| `pages/schedule.html` | Schedule |
| `pages/tickets.html` | Tickets |

## 7. Content Model
- Catalog item: id, name, category, price, unit, badge, short copy, description, notes, story, four fact pairs (Genre, Stage, Day, From), three detail sections, tint, and Three.js model metadata.

## 8. MVP Features
- Home, catalog, eight detail pages, journal index and four articles, and 2 info pages.
- Live search, category filters, empty state reset, quick look modal with focus trap, favorites, and persistent my festival lineup drawer.
- Eight procedural Three.js renders screenshotted through headless Chromium and optimized to 720px PNGs.
- Automated Playwright coverage and sealed 100/100 visual verification evidence.

## 9. Interaction and State
- Storage prefix: `music-festival-lineup` for favorites and my festival lineup state in localStorage.
- Modal and drawer trap focus, close on Escape, and restore focus on close.

## 10. Accessibility and Performance
- Semantic landmarks, skip link, visible focus rings, live status region, and zero automated axe violations.
- Images use intrinsic dimensions, lazy loading below the fold, and compressed optimized PNG renders.

## 11. Technical Constraints
- Static HTML, modular CSS, and classic deferred JavaScript through `window.ElectricOrchardApp`.
- Works from `file://` and from an unprivileged nginx container with dynamic 50% host resource caps.
- Pinned dependencies: `@axe-core/playwright` 4.14.1, `@playwright/test` 1.65.2, `three` 0.187.0.

## 12. Implementation Status
All PRD routes, data models, interactions, Three.js item renders, automated checks, and sealed verification evidence are implemented in v1. Verification package: `tests/verifications/tasks/task-002-music-festival-lineup/VERIFICATION.md`.
