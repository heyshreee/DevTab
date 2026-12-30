# command-prompt Specification

## Purpose

Defines the keyboard-first `#prompt` / `#cmd` input, live `#suggest` listbox, fuzzy ranking, Tab completion, URL detection, Google fallback, and built-in command dispatch implemented in `js/main.js` and `js/codec.js`.

## Requirements

### Requirement: Suggestion listbox and keyboard navigation
The prompt SHALL render suggestions in `#suggest` (`role="listbox"`, `role="option"`, `aria-selected`) on input and focus, hide them on blur, support `ArrowDown`/`ArrowUp` wrap-around selection, mouse hover selection, `mousedown` execution, and `Escape` to clear input and blur (stopping propagation).

#### Scenario: Navigating and running a suggestion
- **WHEN** the user types a query into `#cmd`, presses `ArrowDown`, and presses `Enter`
- **THEN** the highlighted suggestion runs, `#cmd` clears and blurs, and `#suggest` hides

#### Scenario: Clearing the prompt with Escape
- **WHEN** `#cmd` is focused with text and the user presses `Escape`
- **THEN** `#cmd` clears and blurs without closing an unrelated background state

### Requirement: Fuzzy matching and ranking
`rank(query, limit = 8)` SHALL score each saved link using `Math.max(fuzzyScore(q, name), fuzzyScore(q, hostOf(url)) * 0.8)`, exclude scores `<= 0`, sort descending, and cap results at 8 items. `fuzzyScore()` SHALL rank contiguous substrings above scattered subsequences and earlier matches above later ones.

#### Scenario: Matching by name and hostname
- **WHEN** the user types `gh` or a partial hostname
- **THEN** matching saved links appear ordered by highest score with `host · group` subtitle metadata

#### Scenario: Non-matching or empty query
- **WHEN** the query is empty/whitespace or matches no link (`fuzzyScore() === -1`)
- **THEN** `rank()` returns an empty list (and non-empty queries still offer the Google fallback)

### Requirement: Tab completion for saved links
Pressing `Tab` while a link suggestion with a `fill` property is highlighted SHALL replace `#cmd.value` with `fill`, prevent focus leaving `#cmd`, and refresh suggestions.

#### Scenario: Completing a shortcut name
- **WHEN** a saved link suggestion (such as `GitHub`) is selected and the user presses `Tab`
- **THEN** `#cmd` populates with `GitHub` and suggestions refresh immediately

### Requirement: Built-in command dispatch
The prompt SHALL recognize commands `help`, `settings`, `docs`, `export`, `top`, `rain`, `tools [tab]`, `notes`, `snippets`, `targets`, `ports`, `timer`, `theme [name]`, `add <url> [name...]`, and `rm <name>`, matching the first whitespace-delimited token case-insensitively. Commands declaring `usage` SHALL own the suggestion list exclusively.

#### Scenario: Adding a link via prompt
- **WHEN** the user executes `add example.com My Docs`
- **THEN** `normalizeUrl()` validates the URL token matching `LOOKS_LIKE_URL`, appends the link to the `inbox` group (creating it if absent), persists `groups`, and shows a confirmation toast

#### Scenario: Invalid add or unknown theme
- **WHEN** the user runs `add javascript:alert(1)` or `theme unknown`
- **THEN** no link is added or theme changed, and an informative error or usage toast is shown

#### Scenario: Removing the best matching link
- **WHEN** the user runs `rm <name>` and a link matches
- **THEN** the highest-ranked link is removed immediately with a 7-second undo toast (no confirmation dialog); if no link matches, a toast reports `no shortcut matches “<name>”`

### Requirement: Direct URL detection and Google search fallback
When input is not a search engine shortcut, CVE lookup, or command with `usage`, input matching `LOOKS_LIKE_URL` SHALL prepend an `open <value>` suggestion validated via `normalizeUrl()`, and every non-empty query SHALL append a `search Google for “<value>”` fallback.

#### Scenario: Typing a bare domain or localhost address
- **WHEN** the user types `localhost:3000` or `example.com`
- **THEN** `open localhost:3000` (or `open example.com`) appears first and navigates via `normalizeUrl()` on submit

#### Scenario: Prefixing with open
- **WHEN** the user types `open <query>`
- **THEN** `suggestions()` ranks saved links using the remainder argument `<query>`

## Dependencies & Testing Notes

- **Dependencies:** `js/main.js` (`COMMANDS`, `rank`, `suggestions`, `initPrompt`), `js/codec.js` (`fuzzyScore`, `hostOf`, `normalizeUrl`), `js/workspace.js` (`openWorkspace`), `js/store.js`.
- **Current test coverage:** `test/codec.test.mjs` covers `fuzzyScore`, `hostOf`, and `normalizeUrl`. `suggestions()`, `rank()`, `COMMANDS`, and Tab/Arrow/Escape UI interactions have no automated tests yet.
- **Known gap:** `rm <name>` deletes without confirmation (unlike `deleteGroup()`), relying on the 7 s undo toast.
