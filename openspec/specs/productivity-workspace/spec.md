# productivity-workspace Specification

## Purpose

Defines the full-screen modal workspace overlay and its productivity tabs (`notes`, `snippets`, `targets`, `ports`, `timer`) implemented in `js/workspace.js`, running locally in the new tab page.

## Requirements

### Requirement: Modal workspace navigation and cleanup
`openWorkspace(tab = "tools")` SHALL mount a full-screen dialog (`role="dialog"`, `aria-modal="true"`, `aria-label="Workspace"`), lock background scrolling (`body.noscroll`), fall back unrecognized tab names to `"tools"`, render `tools`/`notes`/`snippets`/`targets`/`ports`/`timer` tab buttons (`role="tablist"`, `role="tab"`, `aria-selected`), run the active view's `cleanup()` when switching tabs or closing, and dismiss via `close · esc` or `Escape`.

#### Scenario: Switching workspace tabs
- **WHEN** the user opens the workspace and switches from `notes` to `ports`
- **THEN** `notes` flushes any pending debounced write before unmounting, and `ports` mounts and starts checking saved ports

#### Scenario: Unknown tab argument fallback
- **WHEN** `openWorkspace("nonexistent")` is called (e.g., via `tools nonexistent`)
- **THEN** the workspace opens cleanly on the `tools` tab

### Requirement: Debounced autosaved scratchpad notes
The `notes` tab SHALL bind a textarea to `state.notes`, display `saving…` while dirty, debounce persistence to `chrome.storage.local` by 400 ms, reset status to `saved`, and flush unsaved edits synchronously during tab switch or workspace close cleanup.

#### Scenario: Closing workspace before debounce elapses
- **WHEN** the user edits notes and immediately presses `Escape` within 400 ms
- **THEN** the `cleanup` hook flushes `state.notes` to storage so no text is lost

### Requirement: Snippets manager
The `snippets` tab SHALL allow creating, editing, copying, and deleting `{ id, title, body }` entries (title max 60), rejecting empty title or body with a toast, prepending new entries, persisting changes to `snippets`, and displaying `nothing saved yet` when empty.

#### Scenario: Creating and copying a snippet
- **WHEN** the user enters a title and body and clicks `save`
- **THEN** the snippet prepends to the list, persists to storage, and clicking `copy` invokes `copyText(s.body)`

#### Scenario: Submitting an empty snippet
- **WHEN** either title or body is blank on save
- **THEN** nothing is saved and a toast warns `a title and some content are required`

### Requirement: Target status tracker
The `targets` tab SHALL display an explicit authorization notice (`Only track programs and systems you are authorized to test.`), allow adding targets with `name` (max 80) and optional `url` validated via `normalizeUrl()`, updating status across `todo`, `testing`, `reported`, `done`, editing inline notes (max 500), and deleting entries.

#### Scenario: Adding a target with an unsafe URL
- **WHEN** the user enters a valid target name with `javascript:alert(1)` as the optional URL and clicks `add`
- **THEN** `normalizeUrl()` throws, a toast displays the error, and the target is not added

#### Scenario: Rendering a target with a valid URL
- **WHEN** a target has a validated `url`
- **THEN** its name renders as an anchor with `target="_blank"` and `rel="noopener noreferrer"`

### Requirement: Localhost port reachability tracker
The `ports` tab SHALL manage saved `{ id, label, port }` entries (label max 30, integer port `1`–`65535`), probe each saved port with `fetch("http://localhost:<port>/", { mode: "no-cors", cache: "no-store", signal })` using a 1200 ms abort timeout on tab open, `add`, and `recheck`, display `checking`, `up`, or `down` status dots (`role="img"`, `aria-label`), and suppress stale updates after tab unmount via an `alive` flag.

#### Scenario: Rejecting an out-of-range port
- **WHEN** the user enters port `0` or `70000` and clicks `add`
- **THEN** no entry is saved and a toast warns `port must be between 1 and 65535`

#### Scenario: Localhost probe timeout or refusal
- **WHEN** a saved localhost port refuses connection or does not respond within 1200 ms
- **THEN** its dot updates to `down` without throwing an uncaught error

### Requirement: Local focus and break timer
The `timer` tab SHALL display a `role="timer"` countdown (`MM:SS` via `fmtMs()`), `start focus`, `start break`, and `stop` buttons, `focus (min)` (`1`–`180`) and `break (min)` (`1`–`60`) inputs, update every 1000 ms while open (cleaning up `setInterval` on unmount), persist `state.timer`, and state that alerts occur only while a new tab is open.

#### Scenario: Starting and persisting a focus session
- **WHEN** the user clicks `start focus`
- **THEN** `state.timer` persists with `{ mode: "focus", endsAt }`, both the workspace timer and header `#timer` display the countdown, and reopening a new tab resumes the remaining time

## Dependencies & Testing Notes

- **Dependencies:** `js/workspace.js`, `js/store.js`, `js/ui.js`, `js/codec.js` (`fmtMs`, `normalizeUrl`).
- **Network distinction:** `portsView()` performs user-configured **loopback-only** HTTP checks (`http://localhost:<port>/`), not external server calls.
- **Current test coverage:** No automated DOM/browser tests exist for workspace tabs. `fmtMs` and `normalizeUrl` are unit tested in `test/codec.test.mjs`, and `targets`/`ports` backup sanitization is tested in `test/store.test.mjs`.
- **Known gaps:** No `ArrowLeft`/`ArrowRight` keyboard navigation in `.ws-tabs`; no confirmation dialog before deleting snippets, targets, or ports; `portsView()` anchor uses `rel="noopener"` (omits `noreferrer`, acceptable for localhost).
