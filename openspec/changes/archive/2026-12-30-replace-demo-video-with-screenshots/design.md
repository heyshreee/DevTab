# Design

## Context

See `proposal.md` for motivation and scope. Relevant observed constraints from inspecting the repository:

- **`gh-pages` branch**: Served at `https://makitdev.github.io/DevTab/`. Currently at local commit `da51fec` (1 commit ahead of `upstream/gh-pages` at `3b8a154`); `origin` has no `gh-pages` branch. Contains a single self-contained `index.html` with inline `<style>` and inline vanilla `<script>` (IIFE, `"use strict"`), `icons/`, `LICENSE`, `.nojekyll`, `.gitignore`, `skills-lock.json`, and `media/{DevTab__H.mp4,DevTab_V.mp4}`.
- **Landing page styling**: Uses 6 CSS themes via `html[data-theme="<name>"]` (`github`, `matrix`, `dracula`, `nord`, `amber`, `cyber`) with custom properties `--bg`, `--surface`, `--line`, `--text`, `--muted`, `--accent`, `--danger`, `--warning`, `--on-accent`, monospace font stack, `section#demo` with `.sec-head` / `.sec-body`, and `@media (prefers-reduced-motion: reduce)` already suppressing animations and transitions globally.
- **Extension source on `main`**: Vanilla ES modules with zero build step (`newtab.html`, `css/style.css`, `js/*.js`). There are only 5 `chrome.*` API call sites across the entire extension (`js/store.js`: `chrome.storage.local.get/set`, `js/main.js`: `chrome.storage.local.clear` and `chrome.topSites.get`, `js/ui.js`: `chrome.runtime.getURL`).
- **Local environment**: Node `v24.19.0`, Google Chrome, and Microsoft Edge are all installed locally, enabling scriptable headless browser screenshot capture without adding npm dependencies to the repository.

## Goals / Non-Goals

**Goals:**
- Capture authentic, crisp, reproducible screenshots directly from the real `main` branch extension UI using synthetic sample data.
- Replace the two MP4 video embeds (~12.8 MB) in `gh-pages:index.html` with a single-file, zero-dependency horizontal sliding carousel styled with existing landing page tokens.
- Keep `main` and `gh-pages` strictly separated (no extension files committed to `gh-pages`, no landing-page files committed to `main`).
- Support keyboard, button, indicator, and touch/pointer swipe navigation with full accessibility and reduced-motion compliance.

**Non-Goals:**
- Auto-playing slideshow timer (terminal text is denser than marketing photos and should stay still while read).
- Embedding a live interactive iframe copy of the extension inside `#demo` (the hero and `#workspace` sections already provide live interactive widgets).
- Modifying extension source files on `main` or adding a build toolchain / bundler / external CDN libraries to `gh-pages`.
- Rewriting git history on `gh-pages` to purge old MP4 blobs.

## Decisions

### 1. Isolate `gh-pages` edits with `git worktree`
- **Decision**: During implementation, mount `gh-pages` in a temporary sibling worktree (e.g., `git worktree add ../devtab-gh-pages gh-pages`), make all `gh-pages` edits and commits there, verify, and remove the worktree afterward.
- **Rationale**: The main workspace stays on `main` with its untracked `openspec/` planning files undisturbed, and `main` extension code can be served read-only from the primary workspace while writing captured screenshots directly into the `gh-pages` worktree.
- **Alternative considered**: Checking out `gh-pages` in the primary workspace. Rejected because `openspec/` is untracked and switching branches risks cluttering or losing context between `main` source files and `gh-pages`.

### 2. Capture authentic screenshots via headless Chrome CDP + capture-only `chrome.*` shim
- **Decision**: Write a one-off Node 24 capture script (in scratch space, not committed to `gh-pages` or `main` unless requested later) that serves the `main` extension files over `http://127.0.0.1:<ephemeral-port>`, drives headless Google Chrome via CDP over WebSocket, injects a `Page.addScriptToEvaluateOnNewDocument` shim implementing only the 5 used `chrome.*` APIs backed by an in-memory seed object, and captures each state with `Page.captureScreenshot` (`format: "webp"`, `quality: 86`).
- **Rationale**:
  - Avoids touching extension runtime code.
  - Deterministically pre-seeds realistic synthetic data for `notes`, `snippets`, `targets`, `ports`, `timer`, pinned/grouped links, and each theme.
  - Returns clean letter/symbol fallback favicons (by making the shimmed `chrome.runtime.getURL` return an invalid/blank URL or letting `ui.js`'s error fallback render crisp letter badges, or providing tiny inline SVG data URLs) so zero broken image icons appear.
  - Directly outputs compressed WebP screenshots at 16:9 (`1280×720` viewport, matching `#groups`'s 3-column layout and avoiding oversized files).
- **Alternative considered**: Loading `--load-extension` in headless Chrome. Rejected because seeding internal `chrome.storage.local` state and forcing deterministic clock/timer/suggestions states is more fragile across Chrome headless versions than injecting a 20-line shim for 5 API calls.
- **Alternative considered**: Rebuilding mock UI screenshots in HTML/CSS on the landing page. Rejected because the user asked for real captured screenshots of the actual extension.

### 3. Slide deck composition (9 curated WebP slides)
- **Decision**: Capture 9 slides under `media/screenshots/`:
  1. `01-newtab.webp` — Main new tab (`github` theme: prompt, pinned row, 6 default link groups)
  2. `02-prompt.webp` — Command prompt autocomplete dropdown (e.g., query typed into `#cmd` showing `#suggest` listbox open with fuzzy matches)
  3. `03-workspace-tools.webp` — Workspace `tools` tab (populated example JSON / JWT / hash / regex inputs so outputs are visible)
  4. `04-workspace-notes.webp` — Workspace `notes` tab (realistic scratchpad markdown notes)
  5. `05-workspace-snippets.webp` — Workspace `snippets` tab (realistic shell / recon commands)
  6. `06-workspace-targets.webp` — Workspace `targets` tab (synthetic `*.example.test` entries across `todo`, `testing`, `reported`, `done`)
  7. `07-workspace-ports.webp` — Workspace `ports` tab (saved localhost services showing status rows)
  8. `08-workspace-timer.webp` — Workspace `timer` tab (active focus countdown display)
  9. `09-themes.webp` — All 6 built-in themes (`github`, `matrix`, `dracula`, `nord`, `amber`, `cyber`) stitched into a crisp 3×2 comparison grid captured from the real extension UI via an offscreen HTML canvas page rendered by the same headless Chrome session.
- **Rationale**: Covers every view the user selected in a compact 9-slide deck. Target total asset weight: ~400–900 KB combined (a >90% reduction from 12.8 MB of MP4 video).
- **Alternative considered**: Adding 6 separate full-size theme slides (14 total). Rejected because it bloats the tab/dot strip and creates repetitive slides when a crisp 3×2 real-capture comparison grid shows all 6 themes at a glance.

### 4. Pure CSS + vanilla JS horizontal sliding carousel in `gh-pages:index.html`
- **Decision**: Structure `#demo` as a terminal-framed carousel matching `.terminal` and `.ws` aesthetics:
  - Container: `<div class="carousel" role="region" aria-roledescription="carousel" aria-label="DevTab extension screenshots" tabindex="0">`
  - Top bar (`.carousel-bar`): monospace title / active caption label + counter (`01 / 09`) + compact prev/next buttons (`.carousel-nav-btn`).
  - Viewport (`.carousel-viewport`): `overflow: hidden; aspect-ratio: 16 / 9; touch-action: pan-y;`
  - Track (`.carousel-track`): `display: flex; transition: transform .35s cubic-bezier(.22, 1, .36, 1); will-change: transform;` translated by `translateX(-${index * 100}%)`.
  - Each slide (`.carousel-slide`): `flex: 0 0 100%; margin: 0;` containing `<img src="media/screenshots/..." width="1280" height="720" alt="..." loading="eager|lazy" decoding="async">`.
  - Bottom selector strip (`.carousel-tabs`, `role="tablist"`): scrollable row of short labeled buttons (`new tab`, `prompt`, `tools`, `notes`, `snippets`, `targets`, `ports`, `timer`, `themes`) styled identically to `.ws-tab`, doubling as visual progress indicators and jump controls.
  - Caption bar (`.carousel-caption`, `aria-live="polite"`): one concise line describing what is shown in the active screenshot.
  - State updates toggle `aria-hidden` on inactive slides (and keep `aria-selected` / `tabindex` updated on selector buttons).
  - Pointer swipe listens to `pointerdown` / `pointermove` / `pointerup` / `pointercancel`; horizontal displacement `>= 45px` (with `|dx| > |dy| * 1.2`) triggers next/prev; vertical drags fall through cleanly to native scroll because of `touch-action: pan-y`.
  - Keyboard listener on the carousel handles `ArrowLeft`, `ArrowRight`, `Home`, `End` when focus is within `.carousel`.
  - Reduced motion is handled natively by the existing `@media (prefers-reduced-motion: reduce)` rule in `index.html`, plus an explicit `.carousel-track { transition: none; }` guard for clarity.
- **Rationale**: Reuses the landing page's existing visual grammar (`.terminal`, `.ws-tabs`, `.ws-tab`, border/token palette) so the new `#demo` feels native rather than bolted on. No external libraries, no layout shift, smooth 60fps transform animation.
- **Alternative considered**: CSS `scroll-snap` horizontal gallery. Considered, but explicit `translateX` track makes button/keyboard/indicator sync, exact wrap-around, and consistent cross-browser swipe feel easier to control with zero scrollbar clutter on desktop.

### 5. Asset & HTML cleanup
- **Decision**:
  - Replace `.demo-video`, `.demo-video-desktop`, `.demo-video-mobile`, and `.demo-formats` CSS rules and their `@media (max-width:760px)` overrides with `.carousel*` rules.
  - Remove `<video>` elements and `<div class="demo-formats">` link from `#demo`.
  - Delete `media/DevTab__H.mp4` and `media/DevTab_V.mp4` from `gh-pages`.
  - Leave `main:README.md` untouched in this change (anchor `#demo` remains valid).

## Risks / Trade-offs

- **[Risk] Font availability during headless screenshot capture** → Chrome on Windows may not have `JetBrains Mono` installed; it falls back cleanly to `Cascadia Code`, `Fira Code`, or `Consolas` (matching `css/style.css`'s own stack). Capture script will verify `document.fonts.ready` and inspect screenshots visually after capture.
- **[Risk] Favicon images failing in offline local server** → `ui.js` calls `chrome.runtime.getURL("/_favicon/...")`. The capture shim should omit broken remote fetches and let `ui.js`'s fallback badge render cleanly (or intercept favicon URLs with a local SVG/colored initial fallback), verified visually on every slide.
- **[Risk] `gh-pages` branch divergence (`origin` vs `upstream`)** → Local `gh-pages` is at `da51fec` (1 commit ahead of `upstream/gh-pages` at `3b8a154`), and `origin` does not have `gh-pages`. Implementation must confirm with the user before pushing to `upstream` or `origin` (keep changes committed locally on `gh-pages` until push is approved).
- **[Risk] Stale direct links to `media/DevTab__H.mp4` / `media/DevTab_V.mp4`** → Documented as a **BREAKING** asset removal in `proposal.md`; user explicitly chose removal.
- **[Risk] Text readability on 1280×720 screenshots on narrow mobile screens** → Keep crisp `1280×720` native captures (optionally `2×` DPR rendered at 1280×720 logical and encoded cleanly to WebP) and let users pinch-zoom or tap/open the image directly if desired; avoid cramming tiny text by keeping the UI clean and concise.
- **[Risk] `index.html` single-file size** → Adding ~100–140 lines of inline CSS/JS keeps `index.html` tiny (~35–40 KB uncompressed) while remaining zero-request and easy to maintain.

## Migration / Verification Plan

1. Create a temporary `git worktree` for `gh-pages`.
2. Run the capture script against `main` extension files and save the 9 WebP screenshots into `<gh-pages-worktree>/media/screenshots/`.
3. Visually inspect each generated screenshot (confirming zero broken icons, zero clipped content, accurate themes, readable typography, no sensitive data).
4. Delete `media/DevTab__H.mp4` and `media/DevTab_V.mp4` from the `gh-pages` worktree.
5. Update `<gh-pages-worktree>/index.html` to replace the video CSS/HTML with the sliding screenshot carousel and inline vanilla JS controller.
6. Verify locally via a static HTTP server + headless Chrome checks at desktop (`1280×800`) and mobile (`375×812`) viewports:
   - `#demo` contains no `<video>` or `.mp4` references
   - All 9 screenshot `<img>` elements load with `naturalWidth > 0`
   - Next/prev buttons, wrap-around, tab indicators, keyboard arrows, and swipe update slide index, counter, caption, and `transform`
   - Zero horizontal page overflow at desktop and mobile widths
   - All 6 landing page themes render the carousel chrome coherently
   - `prefers-reduced-motion: reduce` disables track transition
7. Review `git status` and `git diff --stat` on `gh-pages`, commit cleanly on `gh-pages`, remove the temporary worktree, and wait for user approval before pushing.
