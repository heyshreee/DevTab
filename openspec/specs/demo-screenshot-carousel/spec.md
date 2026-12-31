# demo-screenshot-carousel Specification

## Purpose

Defines the observable behavior of the `#demo` showcase section on the DevTab landing page (`gh-pages`), replacing embedded MP4 videos with an accessible, responsive sliding screenshot carousel of the real extension UI.

## Requirements

### Requirement: Legacy demo videos are replaced while preserving the section anchor
The landing page SHALL remove the embedded desktop and mobile MP4 `<video>` players, the vertical video download link, and the `media/DevTab__H.mp4` and `media/DevTab_V.mp4` assets from the `gh-pages` branch, while keeping the `#demo` section identifier intact so existing links to `/#demo` resolve directly to the screenshot showcase.

#### Scenario: Visiting the demo anchor
- **WHEN** a visitor navigates to `https://makitdev.github.io/DevTab/#demo`
- **THEN** the page scrolls to the `#demo` section displaying the screenshot carousel and contains no `<video>` element or MP4 download link

#### Scenario: Removing legacy MP4 files
- **WHEN** inspecting the `gh-pages` branch tree after the change
- **THEN** neither `media/DevTab__H.mp4` nor `media/DevTab_V.mp4` exists in the repository tree

### Requirement: Showcase displays authentic DevTab extension screenshots
The carousel SHALL present real captured screenshots of the DevTab extension covering the main new tab, prompt autocomplete/search, all six workspace tabs (`tools`, `notes`, `snippets`, `targets`, `ports`, `timer`), and all six built-in themes (`github`, `matrix`, `dracula`, `nord`, `amber`, `cyber`).

#### Scenario: Inspecting slide coverage
- **WHEN** a visitor steps through all slides in the carousel
- **THEN** the slides cover the main new tab, prompt autocomplete/search, `tools`, `notes`, `snippets`, `targets`, `ports`, `timer`, and all six built-in themes

### Requirement: Screenshot data safety and visual integrity
Captured screenshots SHALL contain only synthetic example data with no personal bookmarks, credentials, or sensitive information, and SHALL render without broken icon placeholders.

#### Scenario: Screenshot data integrity
- **WHEN** a visitor views any captured screenshot
- **THEN** every icon, label, and text element renders cleanly with zero broken images and no private or sensitive user data

### Requirement: Sliding navigation controls and slide indicators
The carousel SHALL render a horizontal sliding track that moves between slides smoothly and SHALL provide previous/next controls, a pause/play toggle for automatic sliding, clickable slide selector indicators labeled by view, a live slide caption, and a numeric slide counter (e.g., `1 / 9`). Navigation SHALL wrap cleanly from the last slide to the first and from the first slide to the last. The carousel SHALL auto-advance every 4.5 seconds by default, pause automatically on pointer hover, keyboard focus inside the carousel, or when the page is hidden, reset the interval on manual navigation, suppress live-region announcements while auto-playing (`aria-live="off"`), and start paused when `prefers-reduced-motion: reduce` is enabled.

#### Scenario: Advancing automatically with pause support
- **WHEN** the page loads with reduced motion disabled and the visitor is not hovering, focusing, or manually pausing the carousel
- **THEN** the carousel advances automatically to the next slide every 4.5 seconds, wraps cleanly from the last slide to the first, and pauses when the visitor clicks Pause, hovers the carousel, moves focus inside it, or hides the tab

#### Scenario: Advancing with next and previous buttons
- **WHEN** the visitor is on slide 1 and activates the Next control
- **THEN** the sliding track advances to slide 2, updates the active indicator, updates the caption, and updates the counter to `2 / N`

#### Scenario: Wrapping around boundaries
- **WHEN** the visitor is on slide 1 and activates the Previous control
- **THEN** the carousel wraps cleanly to the last slide (`N / N`) and updates the indicator and caption

#### Scenario: Jumping directly to a slide
- **WHEN** the visitor clicks the indicator for a specific view (such as `tools` or `themes`)
- **THEN** the carousel slides directly to that screenshot and updates the active state and caption

### Requirement: Keyboard and touch swipe navigation
When keyboard focus is inside the carousel region, the carousel SHALL respond to `ArrowRight`, `ArrowLeft`, `Home`, and `End` keys to advance, go back, jump to the first slide, or jump to the last slide. On touch or pointer-drag devices, a deliberate horizontal swipe across the slide viewport SHALL move to the adjacent slide without blocking normal vertical page scrolling.

#### Scenario: Navigating by keyboard
- **WHEN** focus is inside the carousel and the visitor presses `ArrowRight`, `ArrowLeft`, `Home`, or `End`
- **THEN** the carousel moves to the next, previous, first, or last slide respectively and prevents unintended horizontal scrolling

#### Scenario: Navigating by horizontal swipe
- **WHEN** a visitor swipes horizontally beyond the drag threshold on the slide viewport
- **THEN** the carousel transitions one slide in the swipe direction

#### Scenario: Preserving vertical page scroll
- **WHEN** a visitor drags predominantly vertically on the slide viewport on a mobile screen
- **THEN** the page scrolls vertically without changing the active slide

### Requirement: Accessibility and reduced-motion support
The carousel SHALL expose appropriate carousel and slide ARIA semantics, provide descriptive `alt` text for every screenshot, maintain visible focus indicators, announce slide caption/counter changes politely, and respect `prefers-reduced-motion: reduce` by switching slides immediately without animated sliding motion.

#### Scenario: Reduced motion preference enabled
- **WHEN** the user's system prefers reduced motion (`prefers-reduced-motion: reduce`)
- **THEN** changing slides updates the visible slide immediately without a sliding transition animation

#### Scenario: Assistive technology inspection
- **WHEN** the carousel is inspected with a screen reader or accessibility tree
- **THEN** the container identifies itself as a carousel region, each control has an accessible name, inactive slides are not accidentally announced as active, and every image has meaningful `alt` text

### Requirement: Responsive layout, theme consistency, and optimized assets
The carousel SHALL fit cleanly within desktop and mobile viewports without introducing horizontal page overflow, SHALL use the landing page's existing CSS theme tokens so it adapts across all six site themes, SHALL define explicit image dimensions and aspect ratios to prevent layout shift, SHALL lazy-load non-initial slide images, and SHALL run with zero external runtime dependencies.

#### Scenario: Viewing on mobile and desktop viewports
- **WHEN** the page is viewed at narrow mobile width (e.g., 375px) or desktop width (e.g., 1280px)
- **THEN** the screenshot viewport scales proportionally, controls remain reachable and usable, and the document has no horizontal overflow

#### Scenario: Switching landing page themes
- **WHEN** a visitor switches the landing page theme between `github`, `matrix`, `dracula`, `nord`, `amber`, and `cyber`
- **THEN** the carousel chrome, borders, controls, and active indicators update to match the selected theme tokens

#### Scenario: Initial load efficiency
- **WHEN** the landing page loads initially
- **THEN** only the first slide image loads eagerly, subsequent slides use lazy loading, and total screenshot payload is substantially smaller than the replaced 12.8 MB MP4 videos
