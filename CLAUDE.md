# CLAUDE.md – MicbBeam

Interactive browser simulation of a square 4-microphone array: TDOA hyperbolas, source localisation with uncertainty area, delay-and-sum attenuation map, multichannel scope. Live at https://helmutqualtinger.github.io/MicbBeam/ (GitHub Pages from `main`, root folder).

## Project layout

- `index.html` – the whole app in one file (HTML, CSS, vanilla JS, two `<canvas>`), no build step, no dependencies. Edit only this file for app changes.
- `index_3mics.html`, `index_backup_before_*.html` – frozen older versions; do not edit or fix them.
- `README.md` (English, GitHub default), `README.de.md`, `README.it.md` – keep all three in sync: same sections, same structure, same formulas. UI labels stay in English in all languages.
- `preview.jpg` – 1200×630 link-preview image referenced by absolute URL in the Open Graph / Twitter meta tags of `index.html`.
- Local only, git-ignored: `thread.md`, `thread.html` (conversation export), `thumbnail.jpeg` (2.5 MB original of the preview). Never commit them.

## Code map (`index.html`)

- State: `mics`, `pairs` (6 pairs; first three free, last three derived), `S` (square side, cm), `scale` (px/cm), `ox`/`oy` (view centre in world cm), `source`, `clicked`, `probe` (scope test point), `bandDirty`.
- Delays: `enforce()` keeps τ consistent, `refresh()` updates rulers and hyperbola parameters and calls `compute()` (curves, intersections, info box). `setSide()` changes the spacing.
- Coordinates: world → screen only via `X()`/`Y()`; screen → world always `(px - W/2)/scale + ox` and `-(py - Hh/2)/scale + oy`. Any new conversion must include the pan offset.
- Heavy rasters (`computeAtt()` colour map, `computeBand()` uncertainty area) are recomputed only when `bandDirty` is set; set it whenever an input that affects them changes.
- Physics: `arrAtt()` (delay-and-sum, 1/r weights), `attDb()` (spreading loss), `dbColor()` with `DBMAX`.
- Scope: `drawScope()` runs every frame; signal shapes `cont`, `ctri`, `bell`, `tri` from the `#shape` select.
- Input: `zoomAt()` keeps the point under the pointer fixed (wheel, trackpad pinch = wheel + ctrlKey, touch pinch via pointer map); pointer capture for dragging.
- Constants: `C = 0.0343` cm/µs (343 m/s); τᵢⱼ = tᵢ − tⱼ, positive means mic j hears first.

## Pitfalls (learned the hard way)

- Element ids must be unique. The side panel is `#side`; a slider once shared that id, so its listener sat on the whole panel and every bubbling `input` event changed the mic spacing. Check with `grep -n 'id="NAME"' index.html` before adding ids.
- `input` events from sliders bubble. Attach listeners to the exact element, not to containers.
- Do not use unary minus before `**` (`-(x/s)**2` is a syntax error); write `-((x/s)**2)`.

## Verify changes

1. Syntax check:
   `node -e "const s=require('fs').readFileSync('index.html','utf8');new Function(s.match(/<script>([\s\S]*)<\/script>/)[1]);console.log('ok')"`
2. Real browser check with headless Brave (the user's browser) via the DevTools protocol: start `"/Applications/Brave Browser.app/Contents/MacOS/Brave Browser" --headless=new --remote-debugging-port=PORT --user-data-dir=/tmp/... file:///…/index.html`, drive it with a small Node script (global `WebSocket`, `Runtime.evaluate`, `Input.dispatchMouseEvent`, `Page.captureScreenshot`), look at the screenshot, then stop only that Brave instance (`pkill -f "user-data-dir=/tmp/..."`).
3. Simulate slider changes with `new Event('input', {bubbles: true})` – without `bubbles` the duplicate-id bug above stayed invisible.

## Git and deployment

- Commit messages: imperative subject, short body, footer `Co-Authored-By: Claude Haiku 4.5 <noreply@anthropic.com>` (from the user's commit-push skill).
- Commit locally after a change; push only when the user says so. The repository is public, so pushing publishes immediately.
- After a push, wait for the Pages build (`gh api repos/HelmutQualtinger/MicbBeam/pages/builds/latest`) and check the live page with `curl` before reporting it as live.
- No personal data in committed files (local paths, real name, e-mail). Conversation exports must stay local and be anonymised.

## User preferences for this project

- The user writes German or English – answer in the language of the message.
- Physics explanations: factual, with the formula and a concrete number from the simulation.
