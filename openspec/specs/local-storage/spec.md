# local-storage Specification

## Purpose

Defines DevTab's client-side state model, `chrome.storage.local` persistence keys, default data hydration, partial/full writes, and full reset behavior implemented in `js/store.js` and `js/main.js`.

## Requirements

### Requirement: Storage keys and local-only state schema
DevTab SHALL store all user state exclusively in `chrome.storage.local` under the seven keys `groups`, `settings`, `notes`, `snippets`, `targets`, `ports`, and `timer`, with zero use of `chrome.storage.sync`, `localStorage`, `sessionStorage`, or remote databases.

#### Scenario: Default settings schema
- **WHEN** no saved `settings` object exists in `chrome.storage.local`
- **THEN** `DEFAULT_SETTINGS` provides `{ user: "dev", theme: "github", density: "comfortable", newTab: false, rain: false, focusMin: 25, breakMin: 5 }`

#### Scenario: Active timer shape
- **WHEN** a timer is running and persisted
- **THEN** `timer` stores `{ mode, endsAt }` with a numeric epoch millisecond `endsAt`; non-numeric or missing values hydrate as `null`

### Requirement: First-run hydration and type guards
`loadState()` SHALL fetch all seven keys in a single `chrome.storage.local.get(KEYS)` call, populate `defaultGroups()` and persist `"groups"` when `saved.groups` is not an array, merge saved `settings` over `DEFAULT_SETTINGS`, coerce `notes` to `string` (default `""`), coerce `snippets`/`targets`/`ports` to arrays (default `[]`), and validate `timer.endsAt` is a `number`.

#### Scenario: Missing or corrupted collection types
- **WHEN** `saved.notes` is non-string or `saved.snippets` is not an array
- **THEN** `loadState()` falls back to `""` and `[]` respectively instead of crashing the UI

#### Scenario: Returning user preserves empty groups
- **WHEN** `saved.groups` is an empty array `[]` (user deleted all groups)
- **THEN** `Array.isArray(saved.groups)` is `true`, so `defaultGroups()` is NOT re-seeded

### Requirement: Scoped persistence and full reset
`persist(...keys)` SHALL write only the requested keys to `chrome.storage.local.set(out)` (or all seven keys when called with no arguments). `resetAll()` SHALL require `window.confirm`, call `chrome.storage.local.clear()`, and reload the page to restore defaults.

#### Scenario: Partial key persistence
- **WHEN** notes autosaves via `persist("notes")`
- **THEN** only the `notes` key is written to `chrome.storage.local`

#### Scenario: Cancelling vs confirming reset
- **WHEN** the user triggers `reset all` in Settings and cancels `window.confirm`
- **THEN** `chrome.storage.local.clear()` is not called and existing data remains untouched

## Dependencies & Testing Notes

- **Dependencies:** `js/store.js`, `js/main.js` (`resetAll`, `importFile`, `mutate`, `setSetting`, `tick`), `js/workspace.js`, Chrome `storage` permission.
- **Current test coverage:** `test/store.test.mjs` verifies `defaultGroups()` and `sanitizeImport()`. `loadState()` and `persist()` have no mocked unit tests yet.
- **Known gaps:**
  - `persist()` does not catch rejected promises (e.g., quota exhaustion) or notify the user via toast.
  - `loadState()` merges `saved.settings` without re-validating field types/ranges (unlike `sanitizeImport()`).
  - No schema migration logic exists beyond default fallbacks and `app: "devtab"` backup checks.
