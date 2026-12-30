# website-deployment Specification

## Purpose

Defines the architecture, runtime behavior, and deployment separation of the DevTab GitHub Pages website hosted on the standalone `gh-pages` branch (`https://makitdev.github.io/DevTab/`), distinct from the extension source on `main`.

## Requirements

### Requirement: Strict branch separation between extension and website
The marketing/demo site SHALL reside exclusively on the standalone `gh-pages` branch (`index.html`, `icons/`, `media/`, `.nojekyll`, `LICENSE`, `.gitignore`, `skills-lock.json`) and MUST NOT be merged into `main` or bundle extension source files (`manifest.json`, `newtab.html`, `css/`, `js/`).

#### Scenario: Inspecting branch file trees
- **WHEN** listing tracked files on `gh-pages` vs `main`
- **THEN** `gh-pages` contains only static site assets with `.nojekyll` while `main` contains only extension source, tests, scripts, docs, and `devtab.gif`

### Requirement: Self-contained single-file landing page
`gh-pages:index.html` SHALL operate as a zero-build, single-file HTML/CSS/vanilla JS page providing an interactive local hero prompt demo, the `#demo` showcase section, command manual, interactive workspace preview (`tools` live, other tabs example data), privacy section, six-theme switcher persisted in `localStorage["devtab-theme"]`, unpacked install guide, and architecture overview.

#### Scenario: Offline-friendly interactive demos
- **WHEN** a visitor runs hero prompt commands (`sha256`, `b64`, `jwt`, `ts`, `theme`, `help`) or uses the JSON/regex workspace mock on the website
- **THEN** all computations execute locally in the browser with no backend server

### Requirement: Distinct website GitHub star count fetch
Unlike the Chrome extension (which makes zero external API calls), `gh-pages:index.html` SHALL fetch `https://api.github.com/repos/makitdev/DevTab` on load, on visibility change, and every 5 minutes while `document.visibilityState === "visible"`, gracefully displaying `unavailable` if the request fails before any count has loaded.

#### Scenario: GitHub API unavailable or rate-limited
- **WHEN** the star count fetch fails on initial load
- **THEN** `#star-count` displays `unavailable`, updates `aria-label`, sets an explanatory `title`, and logs the error without breaking page interactivity

### Requirement: Manual GitHub Pages branch deployment
Because no automated GitHub Pages deployment workflow exists in `.github/workflows/`, `gh-pages` SHALL be updated directly via reviewed commits on `gh-pages` without modifying `main` deployment settings, deleting/overwriting `gh-pages` history, or pushing unapproved changes.

#### Scenario: Preserving branch topology during specification work
- **WHEN** generating specs or preparing website updates
- **THEN** `origin` (`heyshreee/DevTab`, no `gh-pages` branch) and `upstream` (`makitdev/DevTab`, `upstream/gh-pages` at `3b8a154`) remain unmodified until explicitly approved by the maintainer

## Dependencies & Testing Notes

- **Observed branch state at audit time:**
  - Local `gh-pages` is at `a0dea08` (`2` commits ahead of `upstream/gh-pages` at `3b8a154`): `da51fec` (`chore: ignore .zip archives`) and `a0dea08` (`feat(demo): replace video demo with sliding extension screenshots` — 9 WebP screenshots under `media/screenshots/` totaling 279.3 KB replacing the deleted 12.8 MB MP4 videos).
  - Active OpenSpec change `replace-demo-video-with-screenshots` documents that `#demo` carousel transition and remains preserved separately in `openspec/changes/`.
- **Known gaps:**
  - `main:README.md` line 29 still says `Watch the demo on the project website` (URL `#demo` remains valid).
  - `gh-pages:index.html` uses slightly different hex tokens for `cyber` and `--muted` than extension `css/style.css`.
  - No automated CI check runs on `gh-pages` pushes (HTML/link/image validation is manual or done via ad-hoc headless browser checks).
