# The file map, and why the danger-zone rules exist

The long form of `CLAUDE.md`. This repo is public: nothing private goes here either. Read the matching row before
changing a module, and the matching bug before changing a rule.

## Layout, in full

| Path | What it is |
|---|---|
| `src/pages/` | routes: `index.astro`, `work/[slug].astro` (one case study per featured project), `404.astro`, and the generated files `llms.txt.ts` (a plain-text summary for AI tools), `sitemap.xml.ts` (home plus each featured project) and `robots.txt.ts` (allow all, points at the sitemap), all built from `site.ts` and `loadProjects()` so they cannot drift; `guards.spec.ts` scans the built files like any other. The home page also writes Person JSON-LD into the head through `Base.astro`'s `jsonLd` prop (`index.astro` builds it from `site.ts`) |
| `src/assets/projects/<id>/` | case-study images, only ever written by `scripts/import-image.mjs` |
| `src/content/`, `src/content.config.ts` | the `projects` collection; `schema.ts` holds `makeProjectSchema`, testable without Astro |
| `src/data/site.ts` | name, links, education, skills, certs |
| `src/lib/` | helpers: `projects.ts` (`loadProjects`, the one reader of the collection, sorted and split into featured and compact, with download counts; cached per build), `modrinth.ts` (build-time download count with a fallback), `format.ts` (`formatSpan`, `formatCount`), `clock.ts` (`formatLocalTime`, Eastern by default), `links.ts` (`isExternal`), `transitions.ts` (`quietSkippedTransitions`, see Danger zones) |
| `src/ink/` | the WebGL2 fluid simulation: `fluid.ts` (solver, start/stop, context loss, `press`/`release`: holding the mouse button pours bright ink), `shaders.ts`, `palette.ts` (the fire hue, red through orange to amber, and `liveInkRgb` for the page accent), `size.ts` (canvas pixel cap, grid size) |
| `src/assets/ink-still.webp` | the hero's still: shown without JS or WebGL, under reduced motion, after a lost WebGL context, and if the page's scripts never arrive; never while the live hero loads (`Hero.astro`'s `data-hero-state`: `pending` keeps the hero dark, `live` fades in the ink and dot name) |
| `src/assets/portrait.webp` | the owner's pencil-style portrait, 1000 px square, framed on its cream paper in About's left column under the heading (between heading and text on phones); imported through `scripts/import-image.mjs` |
| `src/motion/` | every scroll, hover and navigation effect: `lifecycle.ts` (`onPage`), `prefs.ts` (reduced motion, `isWide`, `canHover`), `scroll.ts` (Lenis on the GSAP ticker; same-page `#` links glide through its own `<body>` click handler, `html[data-triggers]`), `header.ts` (`initHeader`: `data-solid` past 40 px, `html[data-header-hidden]` on scrolling down past 30% of the viewport, never while the picker is open, focus is inside or under reduced motion), `picker.ts` (`initWorkPicker`: opens on hover at 720 px and up, click, tap, Enter or Space; Escape returns focus to Work), `accent.ts` (`--ink-live`, the page accent), `reveal.ts`, `dots.ts` (`initDotType`: every `[data-dots]` heading, the hero name and case-study titles, drawn as a dot grid the pointer sweeps aside; the real text stays in the page, transparent while the dots are up; stops drawing once settled; nothing under reduced motion), `scrub.ts` (rows and `[data-parallax]`; 720 px and up only), `copy.ts` (click the footer's Email tile to copy the address), `spotlight.ts` (the project cards' cursor light; hover screens only), `clock.ts`, `video.ts` (the case-study clip's pause button); all started from one `onPage` in `Base.astro` |
| `src/components/Button.astro` | the one button: ink-wash hover, no lean; `.btn`, `.btn-fill`, `.btn-text` |
| `src/components/Link.astro` | the one anchor for any link that may leave the site (buttons, footer tiles, Server Insight's links, the cert link, the picker's Server Insight row) |
| `src/components/Footer.astro` | the "Contact" headline (plain text, no hover effect), an invitation line, three contact tiles (Email copies the address and says "Copied", LinkedIn, GitHub; inline outline icons; the address appears only in the Email tile), and the glowing top edge |
| `src/components/Frame.astro` | the frame drawn in the live colour: 1 px lines down both viewport edges with a faint inward glow (no line along the top) |
| `src/components/Nav.astro` | the fixed header; "Work" is a link to `/#work` until `picker.ts` upgrades it to the picker's toggle |
| `src/components/WorkPicker.astro` | the panel under the header: one row per project (featured to its case study, compact to its first link) and a fixed preview area beside them, hidden below 720 px |
| `src/layouts/Base.astro` | every page's shell: meta, `ClientRouter` (pages swap instantly, no cover and no animation), the frame, header with the Work picker, footer |
| `src/components/` | one `.astro` file per section or widget; DOM hooks for motion are `data-*` attributes only |
| `src/styles/` | `tokens.css` (the only colour, type and spacing values; `tests/unit/tokens.test.ts` fails on a colour literal in any other `.astro` or `.css` file, and a translucent dark is `color-mix(in srgb, var(--bg) N%, transparent)`; `theme-color` in `Base.astro` must equal `--bg`) and `global.css` (fonts, reset) |
| `public/favicon.svg` | the "AG" monogram |
| `public/og.png` | the Open Graph image, 1200x630, captured from the live hero |
| `public/media/` | the Stashout raid clip, 12 s, no audio, as `.webm` (VP9) and `.mp4` (H.264); its poster lives in `src/assets/projects/stashout/` |
| `scripts/` | `vitest.mjs` (drive-letter launcher), `import-image.mjs` + `media-rules.mjs` (guarded image import), `capture-stills.mjs` (rewrites `ink-still.webp` and `og.png` from a fresh build: `npm run build && node scripts/capture-stills.mjs --seed N`, then look at both), `shots.mjs` (`npm run build && node scripts/shots.mjs`: full-page screenshots of every page at 1440 and 390, with and without reduced motion, plus the open Work picker, 14 files in the gitignored `shots/`; look at every one) |
| `tests/unit/` | Vitest |
| `tests/e2e/` | Playwright: `*.spec.ts` desktop, `*.phone.spec.ts` phone, `*.reduced.spec.ts` reduced motion |
| `.github/workflows/ci.yml` | CI on every push to `main` that changes more than docs, and every Monday to refresh the download figure; deploys to Pages only from `main`. Only the deploy job holds `pages` and `id-token` write; CI has no retries, on purpose (a retry would have hidden the skipped-transition `AbortError`) |
| `docs/superpowers/` | the design, the plan, and the approved ink prototype |

## Danger zones

Each one happened.

- **npm 10 can't add or upgrade a dependency here.** npm 10.9.9 crashes with `Cannot read properties
  of null (reading 'edgesOut')` while resolving Vitest's optional browser-runner peers. Use
  `npx -y npm@11.21.1 install ...` to change dependencies. `npm ci` on npm 10 works from the
  lockfile, so CI and fresh clones are fine.
- **Vitest crashes from a lowercase drive letter.** With the cwd at `c:\...` (this happens in VS Code
  terminals and in Claude Code's shell), Vite loads Vitest's runner twice and every `describe()`
  throws `Cannot read properties of undefined (reading 'config')`, even for `expect(1).toBe(1)`.
  Setting `root` in `vitest.config.ts` does not help. `npm test` therefore runs
  `scripts/vitest.mjs`, which upper-cases the drive before starting Vitest; never call `npx vitest`
  directly here.
- **Pages used to run Jekyll over the root of `main`** (the legacy build), which published every
  Markdown file as a page. The cutover set the Pages build type to `workflow` and deleted
  `_config.yml`, so Actions deploys `dist/` and Jekyll never runs. Keep the build type on
  `workflow`: switching it back would publish `CLAUDE.md` and `docs/` as pages again.
- **Verification links can carry personal data.** The old site's Badgr certificate link had
  `?identity__email=<the owner's email>` on it. Strip query strings from any credential link.
- **A link to a path that never existed** sat on the old site for months: it was missing a hyphen that the real path had.
  Check every internal link returns 200.
- **The headless browser (Playwright MCP) writes `.playwright-mcp/` into the repo root** whenever a
  session drives a browser from here. It happened twice on 2026-11-10; it is now gitignored.
- **An overflow test can't see overflow on its own here.** `html` and `body` clip `overflow-x`, so
  `scrollWidth` hides a too-wide element, and Playwright's mobile emulation zooms out to fit
  overflow, so `innerWidth` grows with it. The footer's curved edge made the page 429 px wide at a
  390 px viewport while the first version of the phone test passed. `home.phone.spec.ts` lifts the
  clip and compares against the configured viewport width; keep it that way.
- **Stirring the ink from Playwright's mouse came out black 4 times in 6.** Each `mouse.move` is a
  round trip; when they stretched past the sim's 120 ms pointer gap, every stroke was dropped. The
  capture now dispatches the strokes in the page once per frame, and refuses to write a still whose
  brightest channel averages under 28 (stirred 40 to 47, missed 16 to 20).
- **`page.clock.runFor` on the home page times out.** It steps every animation frame, and the ink
  sim renders WebGL on each, so a simulated minute outlasts the 30 s test timeout; the failure then
  reads as an empty element, not a timeout. Use `page.clock.fastForward` to move time.
- **The router crossfades unless told not to.** `ClientRouter` animates every swap with the
  browser's view transition; mid-swap it once blended a snapshot of the new page through the old
  ink cover. `global.css` sets every `::view-transition-*` animation to `none`, so the swap is
  instant; keep it there (`navigation.spec.ts` samples the animations through a navigation, and
  fails without the rule). Not `skipTransition()`: that leaves the router's promises rejecting with
  an unhandled `AbortError` on every navigation.
- **The router skips transitions itself, and never handles the rejection.** A second navigation
  inside one frame of the first (back then forward) makes Astro skip the first view transition; its
  `ready` rejects unhandled and the console shows `AbortError: Transition was skipped`. It failed CI
  once on `bca357b` (1 run in 24 locally). `quietSkippedTransitions()` (`src/lib/transitions.ts`,
  called once from `Base.astro`) marks every transition's `ready` as handled; `navigation.spec.ts`
  skips every transition to make the race happen on each click.
- **Anything that hides content at load must come back without JS.** The old ink preloader was set
  by an inline `<head>` script and only a CSS animation could lift it when the page's scripts never
  arrived; it is gone (round 4). The hero now holds itself dark (`data-hero-state="pending"`, set by
  an inline script before first paint) until the live ink and dot name are ready, and the same rule
  applies: the `hero-static` CSS animation shows the static hero after 2.5 s if nothing else does
  (`hero.spec.ts` blocks every `.js` file and checks). Never make that reveal JS-only.
- **Same-page `#` links broke two ways at once.** Lenis's `anchors` option scrolls on any matching
  click even when other code cancelled it (the Work toggle scrolled to `#work` while opening the
  picker), and the router's own same-page hash handling restores the old scroll position, so
  "About" changed the URL and stayed at the top. `scroll.ts` claims those clicks on `<body>`
  instead: after handlers on the link itself, before the router on `document`. Cancelling the click
  also cancelled the browser's focus move, so "Skip to content" left the next Tab in the header;
  the handler now focuses the target (`tabindex="-1"` where it isn't focusable).
- **The hero name was invisible for a day, live.** While the dots are up the real heading is
  transparent, so a blank dot canvas means no name at all. Resizing a canvas clears it, and the
  start-up `ResizeObserver` callback rebuilt the dots before anything was awake to repaint them; the
  tests only asked that a canvas existed. `build()` in `dots.ts` now paints its own result, and
  `dots.spec.ts` counts painted pixels. Look at the hero in a screenshot after any change there.
- **Playwright waits forever on a 404 home page.** Its `webServer` only counts the server as ready on
  a non-404 status, so a build with no `/` shows up as a 60 s timeout, not a test failure.

## Notes on the gates

Lighthouse on `/` is the exception to 90: headless Chrome renders the ink in software GL, which
costs about 1.9 s of blocking time that a real GPU does not pay (home scored 72, ink off 81, a much
cheaper sim 80; 76 once the ink cover was removed in round 4; the case studies score 97 to 100). Judge home by the ink-off number and the audits,
not the headline.
