# Tasks

## 1. Worktree Setup

- [x] 1.1 Create an isolated `git worktree` for the local `gh-pages` branch (keeping the primary workspace on `main` with untracked `openspec/` untouched) and verify `git -C <worktree> status` shows branch `gh-pages` cleanly at `da51fec` (or current `gh-pages` HEAD).

## 2. Capture Real Extension Screenshots

- [x] 2.1 Build a capture-only Node 24 script (in scratch space, not committed) that serves the `main` branch extension over `127.0.0.1` and drives headless Google Chrome via CDP with a `chrome.*` shim implementing the 5 API call sites (`storage.local.{get,set,clear}`, `topSites.get`, `runtime.getURL`) backed by synthetic sample data; verify the script runs cleanly with zero console errors or network failures.
- [x] 2.2 Capture the 8 primary 16:9 (`1280×720`) WebP screenshots into `<worktree>/media/screenshots/` — `01-newtab.webp`, `02-prompt.webp`, `03-workspace-tools.webp`, `04-workspace-notes.webp`, `05-workspace-snippets.webp`, `06-workspace-targets.webp`, `07-workspace-ports.webp`, `08-workspace-timer.webp` — and verify each file exists with crisp dimensions and synthetic-only content.
- [x] 2.3 Capture the 6 built-in themes (`github`, `matrix`, `dracula`, `nord`, `amber`, `cyber`) from the real extension UI and compose them into `<worktree>/media/screenshots/09-themes.webp` (3×2 comparison grid at `1280×720`); verify all 6 theme labels and palettes render legibly.
- [x] 2.4 Visually inspect all 9 WebP screenshots (checking for broken icons, clipped text, overlapping dropdowns, or sensitive data) and confirm total size of `media/screenshots/*.webp` is substantially smaller than the 12.8 MB MP4 videos.

## 3. Replace Video Assets and Build Sliding Carousel on `gh-pages`

- [x] 3.1 Delete `media/DevTab__H.mp4` and `media/DevTab_V.mp4` from the `gh-pages` worktree and verify neither `.mp4` file remains in `<worktree>/media/`.
- [x] 3.2 Update `<worktree>/index.html` CSS to remove legacy `.demo-video*` and `.demo-formats` rules (including mobile overrides) and add responsive, theme-token-driven `.carousel*` styles supporting horizontal sliding transitions and `prefers-reduced-motion: reduce`; verify CSS parses cleanly and matches existing site typography and borders.
- [x] 3.3 Replace the `<video>` elements and vertical download link inside `section#demo` of `<worktree>/index.html` with the accessible sliding carousel markup (`role="region"`, `aria-roledescription="carousel"`, prev/next controls, `01 / 09` counter, 9 `<figure>` slides with explicit `width="1280" height="720"`, descriptive `alt` text, `loading="eager"` on slide 1 and `loading="lazy"` on slides 2–9, labeled tab/dot selector strip, and `aria-live="polite"` caption bar) while keeping `#demo` intact; verify zero `<video>` tags or `.mp4` references remain in `index.html`.
- [x] 3.4 Add inline vanilla JS inside the existing IIFE in `<worktree>/index.html` handling slide switching with wrap-around, active tab/dot & `aria-hidden`/`aria-selected` sync, caption & counter updates, keyboard navigation (`ArrowLeft`, `ArrowRight`, `Home`, `End`), and horizontal pointer swipe (`touch-action: pan-y` preserving vertical scroll); verify no autoplay timer exists and no external dependencies were added.

## 4. Integration Verification & Commit

- [x] 4.1 Serve `<worktree>` over a local static HTTP server and run automated headless Chrome checks at desktop (`1280×800`) and mobile (`375×812`) viewports verifying: all 9 images load (`naturalWidth > 0`), `#demo` has no `<video>`/`mp4`, next/prev wrap-around and tab jump update counter/caption/transform, keyboard arrows work when focused, simulated horizontal swipe advances slides while vertical drag does not, no horizontal page overflow occurs, `prefers-reduced-motion: reduce` disables track transition, and console has zero errors from local assets.
- [x] 4.2 Capture verification screenshots of the rendered `#demo` carousel on desktop (at least two themes, e.g., `github` and `cyber`) and mobile (`375px`), and visually inspect layout, contrast, alignment, and slide transition framing.
- [x] 4.3 Verify `git -C <worktree> status` and `git -C <worktree> diff --stat` show only `index.html`, new `media/screenshots/*.webp`, and deleted `media/DevTab__H.mp4` and `media/DevTab_V.mp4` (no extension files, no scratch scripts, no zips), commit cleanly on `gh-pages`, and remove the temporary `git worktree`.

## Workflow follow-up

- Confirm with the user whether to push the updated `gh-pages` branch to `upstream/gh-pages` (and/or `origin`).
- Optionally open a separate change or PR on `main` to update the `README.md` line 29 anchor text (`Watch the demo on the project website`) if desired.
- Archive this OpenSpec change after verification and review are complete.
