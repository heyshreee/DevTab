# Proposal

## Why

The `#demo` section on the DevTab landing page (`https://makitdev.github.io/DevTab/#demo`, served from the `gh-pages` branch) currently embeds two MP4 videos (`media/DevTab__H.mp4` at 7.13 MB and `media/DevTab_V.mp4` at 5.69 MB — ~12.8 MB total) plus a separate vertical download link. Replacing those videos with real captured screenshots of the DevTab extension in a responsive sliding carousel lets visitors quickly browse every major feature and theme at crisp resolution with a fraction of the page weight and no separate desktop/mobile video embeds.

## What Changes

- **Replace `#demo` video embeds with a sliding screenshot carousel** in `gh-pages:index.html`, keeping the `#demo` section ID and primary navigation anchor intact.
- **Capture real screenshots** from the actual DevTab extension (`main` branch `newtab.html`, `css/style.css`, `js/*.js`) rendered in a headless browser with realistic sample data (populated via a capture-time `chrome.*` shim — no changes to extension runtime code), covering:
  - Main new tab view (prompt, pinned links, grouped links)
  - Command prompt autocomplete & search suggestions
  - Workspace tabs (`tools`, `notes`, `snippets`, `targets`, `ports`, `timer`)
  - Built-in theme showcase (`github`, `matrix`, `dracula`, `nord`, `amber`, `cyber`)
- **Add carousel UX & accessibility**:
  - Horizontal sliding track with smooth transition animation (instant switch under `prefers-reduced-motion: reduce`)
  - Previous / Next controls, clickable slide tab/dot indicators, active slide counter & caption
  - Keyboard navigation (`ArrowLeft`, `ArrowRight`, `Home`, `End`) and touch/pointer swipe support
  - Responsive layout matching the landing page's existing monospace terminal aesthetic and CSS custom properties across all six themes
  - Explicit image dimensions / aspect ratios, descriptive `alt` text, and lazy loading for off-screen slides
- **Remove legacy video assets** on `gh-pages`: delete `media/DevTab__H.mp4`, `media/DevTab_V.mp4`, and the `Download vertical 9:16 version` link (**BREAKING** removal of the direct `media/DevTab__H.mp4` and `media/DevTab_V.mp4` URLs on GitHub Pages).
- **Out of scope**:
  - Modifying the Chrome extension runtime code on `main` (`manifest.json`, `newtab.html`, `css/`, `js/`).
  - Modifying `main:README.md` (its link to `https://makitdev.github.io/DevTab/#demo` continues to resolve; updating its anchor label from "Watch the demo" can be done separately on `main`).
  - Keeping fallback MP4 embeds or rewriting git history to purge old blobs.

## Capabilities

### New Capabilities

- `demo-screenshot-carousel`: Landing page `#demo` showcase displaying real captured screenshots of the DevTab extension in a responsive, accessible sliding carousel with captions, tab/dot indicators, keyboard and swipe navigation, reduced-motion handling, and optimized media assets (without embedded MP4 video).

### Modified Capabilities

- None (`openspec/specs/` currently contains no specifications).

## Impact

- **Affected branch & files**: `gh-pages` branch only:
  - Modified: `index.html` (CSS, `#demo` HTML markup, inline vanilla JS carousel controller)
  - Added: optimized screenshot image files under `media/` (e.g., `media/screenshots/*.webp` or `media/screenshots/*.png`)
  - Removed: `media/DevTab__H.mp4` (7,128,782 bytes), `media/DevTab_V.mp4` (5,688,957 bytes)
- **Git topology note**: Local `gh-pages` is at `da51fec` (1 commit ahead of `upstream/gh-pages` at `3b8a154`); `origin` does not currently have a `gh-pages` branch. Implementation should operate on `gh-pages` (preferably via `git worktree` so the `main` working tree stays untouched) and must not commit extension source files onto `gh-pages`.
- **Dependencies**: None added to the landing page (remains single-file HTML/CSS/vanilla JS with zero external runtime dependencies). Screenshot capture runs once at authoring/update time using local tooling.
- **External references**: `main:README.md` line 29 points to `https://makitdev.github.io/DevTab/#demo`, which remains valid. Direct links to `media/DevTab__H.mp4` or `media/DevTab_V.mp4` will return 404 after deployment.
