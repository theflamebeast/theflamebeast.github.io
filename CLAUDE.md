# Anish Gupta portfolio

The owner's portfolio site, `https://theflamebeast.github.io/`, a static Astro site served by GitHub
Pages from this **public** repo (`theflamebeast/theflamebeast.github.io`). Its readers are recruiters
and engineers.

It replaced the old hand-written page at the cutover on 2026-11-14 (Pages builds through Actions, from `main`).
The designs are in `docs/superpowers/specs/` (`2026-11-10-portfolio-redesign-design.md`, then
`2026-11-11-ink-signature-design.md`, then `2026-11-13-fire-round-design.md`; where they disagree the newest wins)
and the finished plans in `docs/superpowers/plans/`.

Shared workflow rules: ~/.claude/CLAUDE.md § Every repo. This file only holds what is local.

## Blast radius

Everything committed is world-readable, and anything on `main` is live within a minute. So:

- **Never name the owner's other private projects** in any file here. The site covers exactly three
  projects (Stashout, FlameBurst, Server Insight); that list is public, nothing else is.
- **No phone number, no secrets, no private repo links.** The resume holds a phone number; it never
  comes here. `tests/e2e/guards.spec.ts` scans every built file for phone-shaped strings, the old
  brand, gaming links, third-party font hosts and the interpunct.

## Tech stack

- **Astro 7.4.2**, static output. Needs **Node >= 22.23.4** (`.nvmrc`).
- **TypeScript 6.0.3**, not 7: `@astrojs/check` 0.9.12 accepts only TS 5 or 6.
- GSAP 3.15.0 (ScrollTrigger, SplitText ship in the package), Lenis 1.3.27, Fontsource Geist Sans
  and Geist Mono 5.3.0, sharp 0.35.5.
- Tests: Vitest 4.1.12 (unit), Playwright 1.64.1 (end to end, against `astro preview`).
- Every pin is exact and was the newest release at least two weeks old when chosen. The plan's
  Global Constraints record why each was picked.

## Architecture non-negotiables

- **Static output only.** No server, no runtime API calls (the Modrinth download count is fetched at
  build time, with a fallback).
- **The page is complete without JS, without WebGL and under reduced motion.** Effects layer on top
  of content that is already there; reveal start states are applied by JS only.
- **Motion mounts and tears down only through `onPage`** (`src/motion/lifecycle.ts`), because
  `ClientRouter` swaps pages without a reload and a module that listens for anything else leaks.
  No exceptions (the page-transition cover that once was one is gone).
- **Site facts live only in `src/data/site.ts`**; project facts only in the `projects` content
  collection, whose schema fails the build on broken data (a featured project without a cover stops
  `npm run build` with `featured projects need a cover`). Pages and components read it only through
  `loadProjects()` (`src/lib/projects.ts`), which also fetches the download count once per build.

## Layout

The full map, file by file, is in **`docs/INTERNALS.md`**; read a module's row before changing it.

```
src/pages/          index, work/[slug] case studies, 404, llms.txt, sitemap.xml, robots.txt (built from site.ts + loadProjects())
src/content/        the projects collection; schema.ts is testable without Astro
src/data/site.ts    name, links, education, skills, certs
src/lib/            projects, modrinth, format, clock, links, transitions
src/ink/            the WebGL2 fluid simulation behind the hero
src/motion/         every scroll, hover and navigation effect, all started from one onPage in Base.astro
src/components/     one .astro file per section or widget; motion hooks are data-* attributes only
src/layouts/        Base.astro, every page's shell
src/styles/         tokens.css (the only colour, type and spacing values) and global.css
src/assets/         images, only ever written by scripts/import-image.mjs or capture-stills.mjs
public/             favicon, og.png, the Stashout clip
scripts/            vitest.mjs, import-image.mjs, capture-stills.mjs, shots.mjs
tests/unit/         Vitest
tests/e2e/          Playwright: *.spec.ts desktop, *.phone.spec.ts phone, *.reduced.spec.ts reduced motion
.github/workflows/deploy.yml   CI on every push and every Monday; deploys only from main; no retries, on purpose
```

`tests/unit/tokens.test.ts` fails on a colour literal outside `tokens.css`; `theme-color` in `Base.astro` must equal
`--bg`.

## Conventions

- **Identity:** the owner's name is the brand. No "FlameBeast" logo, name or handle in the UI, and
  no YouTube, Twitch or guns.lol links. Contact links are GitHub, LinkedIn and email only.
  `theflamebeast` appears only inside the `github.com/theflamebeast` and `theflamebeast.github.io`
  URLs.
- **Project buttons** (`links` in the project's front matter): the project's own site first, named
  by its domain with no status note (`stashout.io`, `flameburst.net`), then `Architecture` (the same
  label on both case studies). `liveUrl` renders a "Play" button; leave it unset until the game can
  be played. Any new outside host goes on the allowed list in `tests/e2e/guards.spec.ts`.
- **Projects shown are exactly three:** Stashout and FlameBurst as case studies, Server Insight as a
  compact card. Adding one is a design decision for the owner, not an edit.
- **`--ink-live` is a fill, line or glow, never text.** `initLiveAccent` writes it on `<html>` every 200 ms from the ink's hue (saturation 0.6, value 1), on the same clock as the hero's ink; under reduced motion the token keeps its resting value. Dark text on it measures at least 4.5:1 through the whole cycle (a unit test checks 1000 points).
- **The accent `#f06a2a` (ember) is a fill, focus ring or line, never text.** Anything on it is
  dark: `--accent-ink` is `--bg`, 6.52:1 (a unit test reads the token and checks at least 4.5:1).
  White on it is only 3.09:1, so never put white on the accent. Muted text (`#8a93a3`) is 6.5:1 on
  `--bg`.
- **Media rules** (`scripts/media-rules.mjs`, enforced by `import-image.mjs`): nothing AI-generated
  (`Whisk`, `Gemini`) is ever presented as real footage, nothing from a `Technical` folder (admin,
  console, DNS), no `admin-*` or `auth` screens. Beyond what the script can check, **look at every
  image before importing it**: no readable player names (FlameBurst's leaderboard holograms, Stashout's
  leaderboard, which also shows the old handle) and no third-party usernames. Every cover and gallery
  image needs alt text; the schema refuses an empty one.
- **Geist Mono, small and uppercase, is for metadata only** (the hero line, years, stack). Section
  headings are sentence-case Geist Sans. Never the interpunct; separate items with spacing.

### One implementation per thing

| Concern | The only place |
|---|---|
| Fluid simulation | `src/ink/fluid.ts` |
| Mount and teardown of any client script | `onPage` in `src/motion/lifecycle.ts` |
| Smooth scroll and the Lenis instance | `src/motion/scroll.ts` (never a second `new Lenis`) |
| Media queries for motion | `src/motion/prefs.ts` (`REDUCED_MOTION`, `wideQuery`, `isWide`) |
| Project data | the `projects` collection, read only through `loadProjects()` in `src/lib/projects.ts` |
| Site facts | `src/data/site.ts` |
| A case-study diagram's frame, scroll box, caption and SVG styles | `src/components/Diagram.astro`; `NetcodeDiagram` and `NetworkDiagram` hold only their SVG |
| Importing an image into `src/assets` | `scripts/import-image.mjs` (enforces the media rules) |
| A link that may leave the site | `src/components/Link.astro` (`isExternal` in `src/lib/links.ts`): another origin opens in a new tab with `rel="noopener noreferrer"` and a hidden "(opens in a new tab)"; never a bare `<a>` for an outside URL |

## Danger zones

Each one happened; the full stories are in `docs/INTERNALS.md`.

- **Changing a dependency needs npm 11** (`npx -y npm@11.21.1 install ...`): npm 10 crashes on Vitest's optional
  peers. `npm ci` works on npm 10.
- **Never call `npx vitest` directly**: it crashes from a lowercase drive letter. `npm test` runs
  `scripts/vitest.mjs`, which fixes it.
- **Keep the Pages build type on `workflow`.** Switching back to Jekyll would publish `CLAUDE.md` and `docs/` as
  pages.
- **Strip query strings from any credential link** (one carried the owner's email), and check every internal link
  returns 200.
- **`.playwright-mcp/` appears in the repo root** when a session drives a browser from here; it is gitignored.
- **An overflow test can't see overflow on its own**: `html` and `body` clip `overflow-x`. Keep
  `home.phone.spec.ts` lifting the clip and comparing against the configured viewport width.
- **Never stir the ink from Playwright's mouse**; `capture-stills.mjs` dispatches strokes in the page. Move time
  with `page.clock.fastForward`, never `runFor`.
- **The router's view transitions stay `none`** in `global.css` (not `skipTransition()`), and
  `quietSkippedTransitions()` stays in `Base.astro`: Astro never handles the rejection when it skips one.
- **Anything that hides content at load must come back without JS.** The hero holds itself dark until the ink is
  ready; the `hero-static` CSS animation shows it after 2.5 s regardless. Never make that reveal JS-only.
- **Same-page `#` links go through `scroll.ts`'s own `<body>` handler**, which also moves focus to the target. Don't
  switch to Lenis's `anchors` option.
- **While the dots are up the real hero name is transparent**, so a blank dot canvas means no name at all (live for
  a day once). Look at the hero in a screenshot after any change to `dots.ts`.
- **Playwright waits forever on a 404 home page**: a 60 s timeout can mean the build has no `/`.

## Workflow

### Build, test, run

| Command | What it proves |
|---|---|
| `npm ci` | install from the lockfile |
| `npm run dev` | local dev server |
| `npm run check` | `astro check`: types across `.astro` and `.ts` |
| `npm test` | Vitest unit tests, through `scripts/vitest.mjs` (see Danger zones); pass a file path to run one |
| `npm run build` | static build into `dist/` |
| `npm run e2e` | Playwright against `npm run preview` on `:4321`; needs a fresh `dist/` and `npx playwright install chromium` once |
| `npm run verify` | all four above, in order |
| `node scripts/shots.mjs` | the visual gate: 14 screenshots in `shots/` (build first) |
| `CHROME_PATH=<playwright's chromium> npx -y lighthouse@13.6.0 http://localhost:4321/ --form-factor=mobile --only-categories=performance,accessibility --output=json --output-path=shots/lh.json --chrome-flags="--headless=new"` | the Lighthouse gate, against `npm run preview`; repeat for `/work/stashout/`. Not a dependency: `npx` fetches it |

### Done-checklist gates

**Typecheck, Unit, Build, E2E**, plus **Visual** (`node scripts/shots.mjs`, every shot looked at)
and **Lighthouse** (mobile; accessibility at least 95 everywhere, performance at least 90 on the case
studies) for a change to what a page looks like or loads, then the standard tail: Review, Committed,
Pushed, CI (the `deploy` workflow run for that commit), and **Live** (the site returns 200).

Lighthouse on `/` is the exception to 90: headless Chrome renders the ink in software GL (home last scored 76, the
case studies 97 to 100). Judge home by the ink-off number and the audits, not the headline.

```
✅ Typecheck — npm run check, 0 errors
✅ Unit — npm test, 69 passed
✅ Build — npm run build, 4 pages
✅ E2E — npm run e2e, 124 passed (after round 4)
✅ Visual — node scripts/shots.mjs, 14 shots looked at
✅ Lighthouse — mobile: /work/stashout 97 performance, 100 accessibility
✅ Review — Codex review --base <marker>, no findings; marker advanced
✅ Committed — <sha>
✅ Pushed — origin/main
✅ CI — deploy workflow, build job success
✅ Live — https://theflamebeast.github.io/ returns 200
```

### Review

The gate itself is `# The review gate` in `~/.claude/CLAUDE.md`. Local facts:

- The marker in `.claude/last-reviewed` is the sha last reviewed (it began at `50f65ff`, a baseline).
  Codex has reviewed eight times and found every real bug a review caught here (6, all in the first
  four runs); the `# OPEN:` blocks are findings not yet fixed.
- The areas to look hardest at are `src/ink`, `src/motion`, `src/content` and `.github/workflows`.
  High stakes here, for the extra Claude reviewer: anything that can put a phone number, a secret or
  a private project on the public site, and the deploy workflow's permissions.
- Branch `main`, committed straight to it (the `redesign` branch was fast-forwarded into `main` at
  the cutover; nothing triggers on it any more). A push to `main` deploys once the build job passes.
