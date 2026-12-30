# Changelog

All notable changes to this portfolio are documented in this file. Format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions
follow [SemVer](https://semver.org/).

## [Unreleased]

## [1.2.7] — 2026-12-29

Security release for two advisories in development dependencies. Also folds in the three open
Dependabot PRs (#73, #74, #75).

### Security
- **`minimatch` 11.0.10 → 11.0.28**, clearing GHSA-p9q2-3w37-w9wr (moderate, CVE-2026-162207:
  CPU denial of service while compiling patterns, fixed in 11.0.25). Lint tooling only. The
  `overrides` floor moves from `^11.0.10` to `^11.0.25`. See `DECISIONS.md`.
- **`semver` 6.3.1 → 6.3.2 and 7.8.5 → 7.8.6**, clearing GHSA-rfgr-cjwv-66j6 (moderate,
  CVE-2026-137201: regular-expression denial of service in range parsing). Both fixes fit their
  parents' declared ranges, so no override was needed.
- Dependabot had raised no alert or PR for either; `npm audit` found both. It now reports 0
  vulnerabilities, with and without `--omit=dev`.

### Changed
- `three` and `@types/three` 0.187.0 → 0.188.0 (#74). `three` 0.188 still ships `THREE.Clock` with
  the same deprecation message, so the screensaver's warning filter stays.
- `next` and `eslint-config-next` 16.5.2 → 16.5.3 (#73, bug-fix backports only).
- `zustand` 5.1.0 → 5.1.1 (#75).
- Corrected the `minimatch` override's removal condition in `DECISIONS.md`, which named only three
  of the seven packages that depend on it, and two out-of-date version details about the warning
  filter.
- Verified on a production build: lint, all 14 tests, and `next build` pass; routes and security
  headers respond as before; in Chrome the 3D Pipes screensaver renders on `three` 0.188, dismisses
  and relaunches, desktop and mobile layouts work, windows open and close, and the resume PDF
  renders, with a clean console.
- `deployment-security` diagram re-stamped; the other diagrams describe architecture this release
  doesn't touch.

## [1.2.6] — 2026-12-15

Picks up `next` 16.5.2 on the day it shipped, and folds in the two open Dependabot PRs (#70, #71).

### Security
- **`next` and `eslint-config-next` 16.5.0 → 16.5.2.** The release contains hardening fixes that
  read as security work (a platform header leak in Server Action redirects, prefetch requests kept
  on the current origin, several `next/image` input-handling checks, a `rustls-webpki` upgrade). No
  advisory or CVE was published for them at release time, `npm audit` reported 0, and Dependabot had
  no alert. This site has no Server Actions and its image optimizer only accepts `i.ytimg.com`, so
  its exposure was low. #70 proposed 16.5.1, which does not include these fixes.

### Changed
- Open Graph images are now rendered by `resvg` instead of `sharp` (a `next` 16.5.2 default).
  Checked by eye against the previous images: no visible difference.
- Turned off Next's agent upgrade reminders (`experimental.agentUpgrade: false`), which made
  `next dev` rewrite `AGENTS.md`. See `DECISIONS.md`.
- `@types/node` 26.6.11 → 26.6.12 (#71), `@types/react` 19.3.3 → 19.3.4, `postcss` 8.5.34 → 8.5.35.
- Verified on a production build: lint, all 14 tests, and `next build` pass; routes, security
  headers, and the image optimizer respond as before; in Chrome the desktop and mobile layouts
  render, windows open and close, the resume PDF renders under the CSP, and the 3D Pipes
  screensaver launches and dismisses, with a clean console.
- `deployment-security` diagram re-stamped; the other diagrams describe architecture this release
  doesn't touch.

## [1.2.5] — 2026-12-07

Security release for two vulnerable development dependencies, with no visitor-facing changes. Both
are reached only through the lint toolchain and never ship to the site. Also folds in the two open
Dependabot PRs (#67, #68).

### Security
- **`cross-spawn` 7.0.6 → 7.1.2** (via `eslint`), clearing three Windows command- and
  argument-injection advisories: GHSA-ghv9-86vm-4v8m (critical, CVE-2026-137199),
  GHSA-m6qr-m48x-3xhh (high, CVE-2026-137198), and GHSA-w3gc-668g-rf8f (high, CVE-2026-137197). The
  fix is inside `eslint`'s declared range, so it needed no override. Dependabot had raised no alert
  or PR for it; `npm audit` found it.
- **`minimatch` 11.0.4 → 11.0.10** (#67), clearing GHSA-cf2h-pxjq-68xw (high, CVE-2026-140008),
  GHSA-c859-jr93-m5j4 (medium, CVE-2026-140006), and GHSA-hqmv-qgp3-jx75 (medium, CVE-2026-140007).
  The `overrides` floor moves from `^11.0.1` to `^11.0.10` so a vulnerable release can't be resolved
  again. See `DECISIONS.md`.

### Changed
- `next` and `eslint-config-next` 16.4.6 → 16.5.0 (#68), a minor release rather than a security fix
  for this site. Homepage JavaScript grew by about 2 KB gzipped and stays under the 150 KB budget,
  with little headroom (about 145 KB without the legacy polyfill).
- Verified on a production build: lint (all 57 tracked JS/TS files, with seeded violations still
  caught), all 14 tests, and `next build` pass; routes, security headers, and server-rendered content
  respond as before; in Chrome the desktop and mobile layouts render, windows open and close, the
  resume PDF renders under the CSP, and the 3D Pipes screensaver launches and dismisses.
- `deployment-security` diagram re-stamped; the other diagrams describe architecture this release
  doesn't touch.

## [1.2.4] — 2026-11-30

Dependency maintenance with no visitor-facing changes. Folds the three open Dependabot PRs (#63, #64,
#65) into a single reviewed change.

There are no security fixes in this release. `npm audit` reported 0 vulnerabilities before and after,
and GitHub had no open Dependabot alerts.

### Changed
- `@types/react` 19.3.0 → 19.3.3 (#63).
- `@types/node` 26.6.6 → 26.6.11 and `postcss` 8.5.33 → 8.5.34 (#64).
- `@vercel/speed-insights` 2.1.0 → 2.1.1 (#65).
- Verified on a production build: lint, all 14 tests, and `next build` (including the TypeScript pass
  the `@types/*` updates affect) pass; every route and the security headers respond as before; in
  Chrome the desktop renders, windows open, stack and close, and the 3D Pipes screensaver mounts,
  survives the launch grace, and closes on a keypress with a clean console.
- `deployment-security` diagram re-stamped; the other diagrams describe architecture this release
  doesn't touch.

## [1.2.3] — 2026-11-19

Dependency maintenance with no visitor-facing changes. Folds the four open Dependabot PRs (#58, #59,
#60, #61) and one in-range patch they did not cover into a single reviewed change.

There are no security fixes in this release. `npm audit` reported 0 vulnerabilities before and after,
GitHub had no open Dependabot alerts, and the `next` 16.4.6 release notes list bug-fix backports only.

### Changed
- `next` and `eslint-config-next` 16.4.5 → 16.4.6 (#59): backported bug fixes (route-handler response
  compression, Turbopack dev GC fixes).
- `tailwindcss` and `@tailwindcss/postcss` 4.3.4 → 4.3.5 (#60).
- `zustand` 5.0.16 → 5.1.0 (#61), which backs the window manager and screensaver stores.
- `@vercel/speed-insights` 2.0.0 → 2.1.0 (#58).
- `postcss` 8.5.32 → 8.5.33 (in-range; no PR).
- Verified on a production build: lint, all 14 tests, and `next build` pass; every route and the
  security headers respond as before; in Chrome the desktop renders, windows open and route-sync
  (the `zustand` path), and the 3D Pipes screensaver mounts, survives the launch grace, and closes on
  a keypress with a clean console.
- `deployment-security` diagram re-stamped; the other diagrams describe architecture this release
  doesn't touch.

## [1.2.2] — 2026-11-03

Dependency maintenance with no visitor-facing changes. Clears the one advisory `npm audit` reports and
folds in the four open Dependabot PRs (#52, #54, #55, #56) plus the in-range patch updates they did not
cover, as one reviewed change instead of four separate merges.

### Security
- **`minimatch` forced to 11.0.4 via `overrides`** (GHSA-g3hv-75wg-m249, published 2026-10-30:
  denial of service through glob-pattern amplification, affects every release below 11.0.1). It was
  the single root cause of the 16 moderate findings `npm audit` reported (`eslint`, `@eslint/*`,
  `typescript-eslint`, and the react/import/jsx-a11y plugins all reach it). It is lint tooling only
  and never ships to the site, and no consumer's declared range allows the fix (`eslint` 9 wants
  `^3.1.5`, `eslint` 10.14 wants `^10.2.6`), so an override was the only route. Lint was
  checked against the original tree: identical findings on a file seeded with violations from the
  next, jsx-a11y, typescript-eslint, and react-hooks rule families, the same 58 files linted, ignores
  still honored, no fatal errors. `npm audit` now reports 0 vulnerabilities, with and without
  `--omit=dev`. See `DECISIONS.md`.
- The `braces` advisory (GHSA-vfj7-8cjw-p6xm) that 1.1.4 recorded as accepted is no longer reported:
  GitHub withdrew it on 2026-10-23. `braces` 3.0.3 is still in the tree.

### Changed
- `next` and `eslint-config-next` 16.4.3 → 16.4.5, `tailwindcss` and `@tailwindcss/postcss`
  4.3.3 → 4.3.4 (in-range patch updates).
- `react`/`react-dom` 19.3.0 → 19.3.1 (#52); `zustand` 5.0.15 → 5.0.16 (#54).
- `three` 0.186.1 → 0.187.0 and `@react-three/fiber` 9.8.1 → 9.8.2 (#55), with `@types/three`
  moved to 0.187 to match. three 0.187 still ships `THREE.Clock`, and fiber 9.8.2 still constructs it,
  so the warning filter stays; the screensaver was checked in Chrome on the new versions.
- `@types/node` 26.6.4 → 26.6.6 and `postcss` 8.5.29 → 8.5.32 (#56).
- `deployment-security` diagram re-verified and re-stamped; the other diagrams describe architecture
  this release doesn't touch.

## [1.2.1] — 2026-10-23

Maintenance release with no visitor-facing changes: a `security.txt`, one dependency advisory, and
seven diagrams brought back in line with the code.

### Added
- `/.well-known/security.txt` (RFC 9116). `Contact` is the private vulnerability reporting link from
  `SECURITY.md`, and `Canonical` is the `www` host. `src/lib/securityTxt.test.ts` checks the required
  fields and fails once `Expires` is within 30 days, so CI is the renewal reminder (see `DECISIONS.md`).
- `AGENTS.md`, the Next.js agent-rules file `next dev` writes. Committed so it stops appearing as an
  untracked file.

### Security
- `zod` 4.6.5 → 4.6.7, a transitive dependency of `eslint-config-next` (via
  `eslint-plugin-react-hooks`), clearing GHSA-mrhx-c7xc-m3w5 (high, memory exhaustion validating
  oversized constrained collections). It runs at lint time only and is not in the production bundle.
  `npm audit` now reports 0 vulnerabilities.

### Changed
- Diagrams: `boot-sequence`, `c4-container`, `class-diagram`, `dual-layer-architecture`,
  `open-app-flow`, `overview`, and `window-lifecycle-state` were re-verified against the code and
  re-stamped v1.2.1. Fixes include the boot sequence's timing and where the booted flag is written, the
  screensaver launch grace, the window-only apps (Blitzcast, Ampline, Resume, Media Player), the
  Maximized → Minimized transition, and `Links.siteRepo`. `README.md` there no longer says the context
  diagram has two external dependencies. Every Mermaid block parses with Mermaid 11.4.1.
- `SECURITY.md` links the new `security.txt`.

## [1.2.0] — 2026-10-23

Ampline gets the same treatment Blitzcast has: a desktop app that embeds its live site, ampline.js.org,
in a window. Ampline is a color-graded statusline for Claude Code, and its site's playground
runs the real renderer in the browser, so embedding it shows the product rather than a description
of it. Also clears three published Next.js advisories.

### Added
- **Ampline desktop app** — an icon between Blitzcast and Resume on the desktop and a matching
  Start menu row, opening a window (`AmplineContent`) that iframes `https://ampline.js.org/`, with
  an "Open in new tab" escape hatch. Like Blitzcast it is desktop-only: no SSR route, never
  crawled; the Ampline project page remains the crawlable content. The iframe sets
  `allow="clipboard-write"` so the site's Copy buttons work inside the frame.
- `IconAmpline` — the logo's four-bar silhouette (heights 5/7/10/8) as a gray bevelled pixel icon
  using the existing icon palette.
- **Project page links** — a "Website source on GitHub" footer link (new optional `links.siteRepo`)
  and a live link to ampline.js.org on the Ampline project page.
- Tests: `src/lib/csp.test.ts` pins `frame-src` and `frame-ancestors`; `src/content/projects.test.ts`
  covers the Ampline project's links.

### Changed
- Ampline project copy: the outcome and status now reflect the live site rather than "in active
  development".
- CSP `frame-src` adds `https://ampline.js.org` (alongside `'self'`, YouTube, and Blitzcast).
  `frame-ancestors` is unchanged at `'self'`.
- Companion change, in the ampline-website repo (0.3.1): ampline.js.org's own `frame-ancestors`
  moved from `'none'` to `https://cartertull.com https://www.cartertull.com`. Without it the
  embed renders blank.
- Docs: `CLAUDE.md`, `DECISIONS.md`, `SECURITY.md` (its stale `frame-ancestors 'none'` sentence now
  says `'self'`), and the context and deployment diagrams updated for the above.

### Security
- `next` and `eslint-config-next` 16.4.0 → 16.4.3, clearing three published Next.js advisories:
  GHSA-2464-fhr4-w9xw (critical, remote code execution via Image Optimization with SVG),
  GHSA-p3m5-59mp-jv5r (denial of service in Server Actions), and GHSA-673q-mjm6-r5xr (remote
  code execution via `use cache` typed arrays).

## [1.1.5] — 2026-10-13

Bug-fix and warning cleanup release. Everything here was found by exercising 1.1.4 in a real
browser and reading CI output rather than trusting a passing build.

### Fixed
- **3D Pipes dismissed itself on a double-click after the first launch.** The 800 ms launch
  grace covered only `pointermove`, so a double-click's second `pointerdown` — landing ~10 ms
  after a cached saver mounted — closed it before a frame drew, and the overlay's own
  `onPointerDown` handler bypassed the grace entirely. The first launch of a page hid this
  behind the chunk download. Dismissal now has a single path (the gate's window listener), and
  `pointermove`/`pointerdown`/`touchstart` are ignored for 800 ms after a manual launch;
  keyboard and wheel still exit instantly.
- **`THREE.Clock` deprecation warning on every screensaver mount.** `@react-three/fiber` 9.8.1
  (latest stable) still constructs `THREE.Clock`. The warning is filtered with three's
  `setConsoleFunction` hook, matching only that message — everything else three logs is
  forwarded. The `DECISIONS.md` entry that claimed a `~0.182` pin handled this had been stale
  since 1.1.2.
- **Low-contrast version label** (`#525252` on `#c0c0c0`, 4.29:1 against the 4.5:1 AA minimum)
  in the taskbar, Start menu, and mobile bottom bar → `text-neutral-700` (5.70:1). It was the one
  failing Lighthouse accessibility audit on every route.

### Added
- `npm test` — `node --test` over `src/**/*.test.ts`, no new dependencies. Seven unit tests
  cover the launch-grace rule and the warning filter, and CI now runs them between lint and
  build.

### Changed
- `react`/`react-dom` 19.2.8 → 19.3.0 and `@types/react`/`@types/react-dom` → 19.3.0.
  `@react-three/fiber` 9.8.1 widened its peer to `<19.4`, which was the only thing holding React
  back. Pins stay tilde (`~19.3.0`) so 19.4 can't slip past fiber's new ceiling.
- `.github/dependabot.yml`: React family ignored at `>=19.4.0` (was `>=19.3.0`); `eslint` major
  bumps ignored (see below).
- `package.json` `allowScripts` denies `unrs-resolver`'s postinstall. npm began warning about
  unreviewed install scripts in CI; the package ships prebuilt per-platform bindings as optional
  dependencies, so the script isn't needed. Verified with a clean `npm ci`, lint, tests, and
  build.
- Docs: `CLAUDE.md`, `DECISIONS.md`, `SECURITY.md`, `README.md`, and the deployment diagram
  updated for the above.

### Known
- **`eslint@9.39.5` is flagged deprecated** (`npm ci` prints a warning in CI). ESLint 10 was
  trialled in an isolated worktree and lints the repo identically, but `eslint-plugin-react`,
  `-import`, and `-jsx-a11y` (bundled by `eslint-config-next`) still declare `eslint` peers
  capped at ^9, so `npm ls` reports them invalid. Held back until they widen; see `DECISIONS.md`.
- **`braces` ≤3.0.3** (dev-only, no patched release) — re-checked, unchanged from 1.1.4.
- Chrome DevTools reports "Lazy-loaded images should have explicit dimensions" for
  `brand-mark.svg` in dev mode. The element carries `width`/`height` in server HTML and measured
  CLS is 0.0001 (budget 0.1), so this is a heuristic false positive.

## [1.1.4] — 2026-10-12

Security maintenance. Clears every open Dependabot alert and folds in the four open Dependabot
PRs (#40–#43) as one reviewed change instead of four separate merges.

### Fixed
- **Critical `next` advisory.** `next` 16.3.5 → 16.4.0 clears every advisory in the 16.0.0–16.3.7
  range, including remote code execution in `next/og` `ImageResponse` (GHSA-vcvr-r3jv-pc5j, used
  by the OG image routes), SSRF in image optimization (GHSA-cjq9-62q9-8jv4), and cache poisoning
  in SSG/ISR (GHSA-4jqv-mc3x-m676, GHSA-mcj8-r9mp-w47p).
- `sharp` 0.35.4 → 0.35.5 (GHSA-wq5f-xc86-pv6w, librsvg dependency), via `next`'s image pipeline.
- `source-map-js` 1.2.1 → 1.2.2 (GHSA-68fv-2mgg-jv7q, event-loop DoS), via `postcss` and Tailwind.
- `npm audit --omit=dev` reports zero vulnerabilities for the production dependency tree.

### Changed
- `eslint-config-next` 16.3.5 → 16.4.0, to match `next`.
- `@react-three/fiber` 9.7.0 → 9.8.1 (peers `react` `>=19 <19.4`; `react` stays on `~19.2.8`).
- `three` 0.186.0 → 0.186.1.
- `@types/node` 26.6.2 → 26.6.4.
- `postcss` 8.5.28 → 8.5.29 (routine patch, no advisory).

### Known
- `braces` ≤3.0.3 (GHSA-vfj7-8cjw-p6xm, stack-exhaustion DoS on deeply nested patterns) has no
  patched release on npm. It is reached only through `eslint-config-next` → `fast-glob` →
  `micromatch` → `braces`, which is lint tooling and never ships to the site. Accepted; see
  `DECISIONS.md`.

## [1.1.3] — 2026-09-21

Dependency maintenance. Stops Dependabot from re-proposing the two bumps that are still
blocked upstream, which were failing Vercel preview deploys and CI on every weekly run.

### Fixed
- Dependabot PRs #37 (`react`/`react-dom` 19.3) and #38 (`typescript` 7) both failed:
  `@react-three/fiber@9.7.0` still peers `react "<19.3"` (`npm install` ERESOLVE, the Vercel
  build failure), and `typescript-eslint@8.70.1` still peers `typescript "<6.1.0"` (lint
  aborts with "does not support TS 7.0"). Neither upstream has moved since 1.1.2.
  `.github/dependabot.yml` now ignores `react`, `react-dom`, `@types/react`,
  `@types/react-dom` at `>=19.3.0` and `typescript` major bumps, so the failing PRs stop
  being opened. Remove those entries when the upstream ranges lift.
- `SECURITY.md` said `X-Frame-Options: DENY`; `next.config.ts` has shipped `SAMEORIGIN` since
  the "Framing headers are `'self'`/`SAMEORIGIN`, not `'none'`/`DENY`" decision — the policy
  doc just hadn't been updated to match.
- `CLAUDE.md` pointed to `portfolio-implementation-plan.md` as the "authoritative spec" — a
  file that has never once existed in this repo's git history. Reworded to say what's actually
  true: `CLAUDE.md` itself is the architecture map, `DECISIONS.md` the decision log.
- `SECURITY.md`'s supported-versions table still said `1.0.x`, three patch releases behind
  the version it shipped next to. Reworded to name "latest release" rather than a hardcoded
  minor, so it can't drift out of sync with the version bump again.

### Added
- `diagrams/` — nine hand-maintained Mermaid diagrams (C4 context/container, a component
  diagram of the dual-layer architecture, a class diagram of the core data model, a window
  lifecycle state diagram, boot-sequence/open-app-flow sequence diagrams, a deployment/security
  diagram, and a one-page overview linking all of them), each stamped with the version it
  reflects. Linked from `README.md`, `CLAUDE.md`, `SECURITY.md`, and `DECISIONS.md`.

### Changed
- `@types/node` 26.5.1 → 26.6.2.

## [1.1.2] — 2026-09-14

Dependency maintenance. Resolves the peer-dependency conflict that was failing every
Vercel deployment, and closes out the security advisories Dependabot had open.

### Fixed
- **Vercel builds were failing on `npm install`.** Dependabot's grouped React bump pulled
  react/react-dom to 19.3.0, but `@react-three/fiber@9.7.0` (the 3D Pipes screensaver)
  caps its peer range at `react "<19.3"` — no stable fiber release lifts that yet. `react`
  and `react-dom` are now pinned with `~19.2.8` (tilde, not caret) so a future 19.2.x patch
  can't silently jump past that ceiling again. The equivalent `typescript-eslint` ceiling
  (`typescript "<6.1.0"`, nested under `eslint-config-next`) blocked the dev-tooling
  group's TypeScript 7 bump the same way; `typescript` stays on `^6.0.3` until that catches
  up too. See `DECISIONS.md`.
- Two high-severity advisories: `js-yaml` (GHSA-2883-xcg3-v3hh, uncapped CPU use on merge
  keys) via `eslint`'s dependency chain, and `sharp` (GHSA-rgj7-g3m4-5g8c, libheif memory
  corruption) via `next`'s image pipeline. `npm audit` reports zero vulnerabilities.

### Changed
- `next` 16.3.2 → 16.3.5, `eslint-config-next` 16.2.10 → 16.3.5, `three` 0.185.1 → 0.186.0
  (with matching `@types/three`), `postcss` 8.5.26 → 8.5.28, `@types/node` 26.1.0 → 26.5.1.

## [1.0.1] — 2026-08-14

Patch release, almost entirely mobile. The first release made from a live site, so several
items came from using it on an actual phone rather than from a desktop browser at 390px.

### Added
- The Start menu now works on mobile. `StartMenu.tsx` is a new module exporting `StartButton`
  (the button, its menu, open/close state, outside-click dismissal, and focus return as one
  unit), which both `Taskbar` and `MobileShell` render — so there is one implementation of
  Start-menu behavior rather than a mobile copy free to drift from the desktop one.
- The CRT toggle is in the mobile taskbar. The CRT overlay already rendered on mobile; only
  the control to turn it off was missing, so the preference was unreachable on a phone.
- Touch targets scale up only on touch devices, via the `pointer-coarse:` variant. Desktop
  keeps its compact Win95 row heights.

### Fixed
- **Component classes silently beat every Tailwind utility.** `globals.css` defined `.btn95`,
  `.title-btn`, `.desktop-icon` and the bevels outside any cascade layer, while Tailwind v4
  puts utilities in `@layer utilities` — and unlayered CSS wins over *all* layered CSS
  regardless of specificity. Any utility set alongside those classes was dead. The visible
  consequence: the mobile full-screen app's close button, the only touch way out of an open
  app, rendered at **18×16px** instead of the intended size. Those rules are now wrapped in
  `@layer components`, which fixes the close button (now 44×36) and makes every existing
  utility override in the codebase start working.
- The mobile taskbar button said "Carter Tull" and only minimized open windows, which looked
  broken when tapped from the icon grid with nothing open. It is now a real Start button.
- The mobile close control was a back arrow (←) on the left; it is now an X on the right,
  matching the desktop titlebar and Windows 95.
- Minimizing the last visible window dropped focus to `<body>`, stranding keyboard users at
  the top of the tab order. `minimizeApp()` now hands focus to the desktop, mirroring what
  `closeApp()` already did.
- The idle screensaver could fire while reading. `scroll` doesn't bubble, so scrolling inside
  a window never counted as activity; the listeners are now registered with `capture: true`
  (on both the arm and dismiss paths, with matching `removeEventListener` options so nothing
  leaks).
- `aria-modal="true"` on the mobile full-screen app told assistive tech to ignore everything
  outside it, but the taskbar stayed live and Tab-reachable — and now holds the Start and CRT
  buttons. Dropped, since keeping the taskbar reachable is the intent.
- Both taskbars carried `aria-label` on a role-less `<div>`, where it is discarded. They are
  `<nav>` elements now. (`role="toolbar"` was deliberately not used: it obliges roving-tabindex
  arrow-key navigation that neither taskbar implements.)
- The Start menu is capped at `70dvh` and scrolls, so it can't overflow past the top of the
  viewport on a phone in landscape, where the parent is `overflow-hidden` and it would be
  unrecoverable. `dvh` rather than `vh` because iOS measures `vh` against the URL-bar-hidden
  viewport.
- The decorative brand mark in the About window is `loading="lazy"`, stopping React 19 from
  auto-injecting a preload that Chrome then warned was unused on every page load.

### Changed
- The Personal Portfolio Website project entry records that the site is live at
  `cartertull.com`, links to it, and mentions the pre-launch security review and CSP work.
- Dependency patches: `next` 16.3.0→16.3.1, `react`/`react-dom` 19.2.7→19.2.8, `tailwindcss`
  and `@tailwindcss/postcss` 4.3.2→4.3.3, `@react-three/fiber` 9.6.1→9.7.0, plus type packages
  and `eslint-config-next`. `npm audit` reports 0 vulnerabilities across 457 dependencies.
  `eslint` 10, `typescript` 7, and `three` 0.185 are deliberately held back.

## [1.0.0] — 2026-08-13

First public release, on the `cartertull.com` domain. The version reflects a site that is
deployed and reviewed rather than any rewrite — the architecture is unchanged from 0.3.0.

### Added
- Security response headers on every route (`next.config.ts`): a Content-Security-Policy,
  `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, and
  HSTS with `preload`. The CSP was derived from what this app actually does and verified
  against a production build in a real browser, which caught two policies that looked correct
  on paper and broke the site in practice:
  - Chrome renders a PDF `<object>` through its internal viewer **frame**, so the resume window
    needs `frame-src 'self'` in addition to `object-src 'self'`.
  - The same headers ride on `/Carter-Tull-Resume.pdf` itself, so `frame-ancestors 'none'` left
    the resume window unable to frame its own PDF. Scoped to `'self'` (with `X-Frame-Options:
    SAMEORIGIN` to match), which still refuses the cross-origin framing that clickjacking needs.
  `script-src` keeps `'unsafe-inline'` — see `DECISIONS.md` for why a nonce is the wrong trade
  here — and `'unsafe-eval'` is added in development only, since React's dev build needs it and
  its production build never does.
- `poweredByHeader: false`, dropping the `X-Powered-By: Next.js` version disclosure.
- `.github/dependabot.yml`: weekly grouped npm and github-actions version updates, on top of the
  repo-level security alerts that were already enabled.
- `generateStaticParams` on the per-project OG image route, so all nine cards are rasterized at
  build time instead of on every social-crawler fetch.
- `NEXT_PUBLIC_SITE_URL` now falls back to Vercel's system environment variables before
  `localhost` (`src/lib/site.ts`), so a forgotten variable can't ship localhost canonicals and
  preview deploys self-canonicalize instead of claiming to be production.

### Fixed
- The 404 and error documents were rendered `display: none` and were unreachable whenever
  JavaScript was enabled. Both live inside `.ssr-layer`, which the desktop hides on mount
  (`globals.css`), so a render error hid its own "Try again" button and a bad URL showed a
  normal desktop. They now opt out via an `.ssr-escape` class, and the URL-sync effect in
  `DesktopChrome` no longer rewrites an unrecognised path to `/` — a broken link stays visible
  in the address bar instead of being silently swallowed.
- A cancelled pointer (interrupting system gesture, pen leaving range) left a window stuck in
  drag/resize: the state ref was cleared only on `pointerup`, so the next `pointermove` moved
  the window with no button held. `onLostPointerCapture` now covers both paths.
- `sessionStorage`/`localStorage` access in `DesktopChrome` was unguarded. These throw in Safari
  private mode, with site data blocked, and in partitioned third-party frames — and an exception
  in a `useState` initializer took the entire desktop layer down with it. Now guarded, with the
  preference simply not persisting.
- Closing a window that had been restored from its taskbar button dropped focus to `<body>`:
  closing unmounts that button, and the `isConnected` check ran before React committed. The
  check now happens inside the animation frame, falling back to the desktop container.
- The skip link pointed at `#desktop-main`, which only existed in the desktop branch — it was a
  dead anchor for every mobile visitor. `MobileShell`'s root now carries that id.
- A full-screen mobile app is genuinely modal, but the icon grid behind it stayed focusable, so
  Tab walked straight out of the dialog into invisible controls. The grid is now `inert` while an
  app is open, and the dialog declares `aria-modal`.
- Project titles on the projects index were `<h3>` directly under an `<h1>`, skipping a level in
  both the page and the desktop window. Now `<h2>`.
- The per-project OG image route rendered a PNG for any slug, falling back to "Project" instead
  of 404ing — an unbounded set of uncached Satori renders, each embedding attacker-chosen text on
  this domain. It now mirrors the page route's `notFound()` guard.
- JSON-LD is escaped for `<` and U+2028/2029 before being written into the `<script>` block. Not
  exploitable today (every value is a compile-time constant), but it stops that from being
  load-bearing.
- A manual screensaver launch under `prefers-reduced-motion` or Save-Data could not be exited:
  the effect that attached the dismissal listeners also armed the idle timer, and bailed out
  early for those users — so a deliberate click (which intentionally bypasses those preferences)
  left a full-screen overlay only a reload could clear. Dismissal now lives in its own effect,
  gated on the screensaver being active rather than on the user's motion/data preferences. The
  idle timer itself is still never armed for them.
- A manual launch no longer dismisses itself on the first stray `pointermove`: the pointer is
  still resting on the icon that was just clicked, so incidental drift is ignored for 800 ms.
  Deliberate input (`pointerdown`/`keydown`/`wheel`/`touchstart`) still exits immediately, and
  idle-triggered launches keep dismissing on any activity with no grace at all.
- Activity during the three/R3F chunk download now cancels the launch instead of dropping the
  screensaver onto a desktop the user has gone back to using: `launch()`/`exit()` share a
  generation token, so an import that resolves after a newer exit or launch can no longer
  activate. The loaded module is still cached, so a later launch stays instant.
- `openApp()` honours an `AppDef.launch`, so screen-takeover apps can never be opened as a
  window. Previously only matching `appId === "screensaver"` checks in `IconGrid` and the Start
  Menu kept the screensaver from becoming a 0x0 floating window with a blank taskbar button.

### Changed
- The 3D Pipes desktop icon drops the chrome joint that was painted over the end of the pipe;
  the monitor now shows a bare scarlet elbow.
- `SECURITY.md` replaced its placeholder text — which said the site had no production domain and
  no review — with a real policy: supported versions, scope, response expectations, and the
  CSP trade-off stated explicitly rather than left to be discovered.
- CI runs with an explicit read-only `GITHUB_TOKEN` (`permissions: contents: read`).
- The `#E23A3A` rule in `CLAUDE.md` now reads "gradient end" rather than "title-bar gradient
  end", matching where it is actually used (title bar, boot progress bar, Start menu sidebar).
  The code was consistent; the rule was narrower than the design.

### Removed
- `Carter_Tull_Resume.pdf` at the repo root — a byte-identical duplicate of
  `public/Carter-Tull-Resume.pdf`, which is the only copy ever served. Nothing referenced the
  root filename.

### Security
- Resolved every open Dependabot alert (20 → 0): `next` 16.2.10 → 16.3.0 (7 advisories, including
  two high-severity SSRF issues and a Turbopack middleware bypass), `postcss` bumped to `8.5.26`
  directly and via a re-pinned `overrides.next.postcss` (2 advisories the pinned `next` copy would
  otherwise have kept vulnerable at 8.5.16), `sharp` pulled up transitively with the `next` bump
  (libvips CVEs), `js-yaml` 4.3.0 → 4.3.1 (quadratic CPU consumption in `!!omap` resolution), and
  `nanoid` 3.3.15 → 3.3.18 (infinite loop on zero/negative size). Applied by hand on this branch
  rather than merging Dependabot's PRs #7–#10, which were closed with a comment pointing here.
  `brace-expansion` (dev-only, via `eslint`/`eslint-config-next`'s dependency tree) also cleared,
  swept up by `npm audit fix` alongside the rest — not part of any of the four PRs.
- Full code and security review ahead of the first public deploy (`npm audit`: 0 vulnerabilities
  across 457 dependencies). Findings are the Added/Fixed entries above; the review also confirmed
  no secrets have ever been committed, no server-side attack surface exists (no route handlers,
  middleware, or server actions), and the dynamic `[slug]` param is exact-matched against a
  static array rather than interpolated into any lookup.

## [0.3.0] — 2026-08-10

### Added
- CI: a GitHub Actions workflow (`.github/workflows/ci.yml`) running `npm run lint` and
  `npm run build` on every push/PR to `main`.
- Branch protection on `main`: the CI check must pass and be up to date, changes must go
  through a pull request (enforced for admins too), force-pushes and branch deletion are
  blocked, and merged branches delete themselves automatically.
- Dependabot vulnerability alerts and automated security update PRs, turned on at the repo
  level.
- `SECURITY.md` — a baseline placeholder policy (private vulnerability reporting via GitHub
  advisories), since the site hasn't had a full security review yet and isn't deployed
  publicly. Linked from the README.
- A "3D Pipes" desktop icon (between Skills and Resume) and matching Start Menu row that play
  the idle-gated 3D Pipes screensaver on demand, bypassing `prefers-reduced-motion` since a
  deliberate click is explicit opt-in (the idle timer still fully respects it). Screensaver
  trigger state moved from `ScreensaverGate`'s local closure into a new `useScreensaverStore`
  so the idle timer and the new manual triggers share one code path.

### Fixed
- `.gitignore` had been a generic Python-project template since the very first commit,
  including a bare `lib/` rule that also matched `src/lib/` — so `src/lib/site.ts` and
  `src/lib/og.tsx` had never actually been committed to this repo, on any branch, in its
  entire history. Every local build succeeded only because the files existed on disk; a real
  fresh clone (what CI, and eventually a deploy, actually builds from) was broken the whole
  time. Replaced the gitignore with one scoped to what this repo actually is, and committed
  the two files. Caught by the CI workflow above on its very first run.

### Changed
- CI now runs on Node 24 (current Active LTS, up from 22), and `actions/checkout`/
  `actions/setup-node` bumped from v4 to v7 — v4 of both ran on the deprecated Node 20
  Actions runtime.

## [0.2.0] — 2026-08-09

### Added
- Version and copyright display in the taskbar and Start menu
  (`SITE_VERSION`/`COPYRIGHT` in `src/lib/site.ts`, sourced from
  `package.json`), plus this changelog.
- Certifications & training section on the About page listing all 11
  completed Anthropic Academy courses as a chip list, plus the
  ConstructConnect AI Enablement Program and Microsoft Python Programming
  Fundamentals.
- Three new project write-ups — **Ampline** (color-graded Claude Code
  statusline, published to npm), **Claude Code Workbench** (open-source
  agentic developer tooling framework), and **Blitzcast** (NFL/CFB
  win-probability predictor) — each linking out to its public GitHub repo
  (and npm for Ampline).
- `LICENSE` file (MIT).

### Changed
- `package.json` version bumped to `0.1.0-beta` ahead of a `1.0.0` tag,
  then to `0.2.0` for this release, tagged `v0.2.0` on GitHub.
- Updated title from Automation Developer to Software Engineer sitewide
  (profile, page metadata, JSON-LD, manifest, OG images) to match the
  current resume.
- Rewrote the About bio and homepage summary to match the current role and
  read less like a resume; later shortened further to a plainer, more
  casual two-paragraph bio.
- Overhauled the Skills page from 4 groups to 7, adding roughly 40 missing
  entries (Terraform, the GCP service list, FastAPI/Spring Boot/Next.js,
  PostgreSQL/pgvector, Anthropic Claude/MCP, OAuth 2.0/OIDC, and more).
- Renamed the Blitzcast project slug from `blitzcast-nfl-predictor` to
  `blitzcast` and retitled it to cover NFL & CFB, matching the renamed
  GitHub repo.
- Removed the Redis and Anthropic Claude API tags from the Universal Web
  Scraper tech stack (not actually used) and updated its approach bullet
  to match.
- Simplified the "Skills - System Properties" window title to "Skills".
- Removed the redundant intro line from the top of the Projects window.
- Capitalized "i-Dotter" (previously "i-dotter") throughout — video
  playlist titles and About page prose.
- Rewrote sitewide prose to read less AI-generated: dropped em dashes
  (kept only in project titles, matching LinkedIn), semicolons, and
  repeated "X rather than Y" / rule-of-three sentence patterns from every
  project write-up and the About bio.
- Swapped the served resume PDF (`public/Carter-Tull-Resume.pdf`) for the
  current version.

### Fixed
- **Taskbar reordering glitch** — clicking between windows or restoring a
  minimized one reshuffled the taskbar buttons, because `windowStore`'s
  single `order` array did double duty as both z-index stacking order and
  taskbar render order, and `focus()` spliced the active window to the end
  of it on every click. Split into `order` (z-index, unchanged) and a new
  append-only `openOrder` (taskbar), so taskbar buttons now stay in
  first-opened-left to most-recent-right order regardless of focus.
- **Window-open position glitch** — the `.win-anim` keyframe animated the
  `transform` property (`scale(0.96) → scale(1)`) on the same element
  whose position is also set via an inline `transform: translate3d(...)`.
  Since a CSS animation replaces the animated property's value for its
  duration, the window's position was wiped for ~120ms, snapping it to the
  top-left corner of its container before jumping back. Fixed by animating
  the standalone `scale` property instead, which composes independently of
  `transform`.

### Removed
- `VERSION.md` and `.env.local.example` — versioning is now tracked via
  git tags/GitHub releases per repo convention; the site's one env var is
  documented directly in the README instead.

## [0.1.0] — 2026-07-06 to 2026-07-09

### Added
- Initial release (2026-07-06): dual-layer SSR/desktop architecture — a
  fully server-rendered, crawlable content layer with a Windows 95–style
  desktop shell on top (floating windows, taskbar/Start menu, boot
  sequence, CRT toggle, idle-gated 3D Pipes screensaver) and a full-screen
  mobile shell. First three project write-ups: Quandary Interpreter,
  E-Commission Card, Class-Schedule Web Scraper.
- Blitzcast — AI/ML NFL Matchup Predictor, Personal Portfolio Website,
  Universal Web Scraper — AI Discovery & Crawling Platform (ConstructConnect
  hackfest), and Maze Explorer (Unity/C#, Ohio State University course
  project) project write-ups (2026-07-09).

### Changed
- Named The Ohio State University explicitly in the Quandary Interpreter
  and E-Commission Card write-ups, matching the other OSU-affiliated
  entries.
- Added Git to the E-Commission Card tech stack.
- Removed the hold-back note in `CLAUDE.md` that kept the NFL predictor and
  Universal Web Scraper write-ups unpublished.
