---
name: verify
description: Check a portfolio change on the real pages with screenshots at desktop and phone width, and on the live site after a push. Use after changing anything a visitor sees or loads, or when asked whether the site looks right.
---

# Verify the site by looking at it

1. `npm run verify` passes. Run it with nothing else heavy going: the pages render WebGL in software.
2. `node scripts/shots.mjs` (it uses the fresh `dist/`), then **open all 14 images** in `shots/`. Pass: the hero name is
   readable, nothing is cut off or overlapping at 390 px, and no image shows a player name or an admin screen.
3. **Load or motion changed:** the Lighthouse command in `CLAUDE.md`. Pass: accessibility at least 95 everywhere,
   performance at least 90 on the case studies.
4. After the push: both CI jobs are green, https://theflamebeast.github.io/ returns 200, and the change is on the live page.
