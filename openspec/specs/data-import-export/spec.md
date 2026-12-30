# data-import-export Specification

## Purpose

Defines JSON backup export, file import flow, schema validation, size/count caps, URL safety filtering, settings clamping, and error handling implemented in `js/main.js` and `js/store.js`.

## Requirements

### Requirement: JSON backup export format
`exportData()` (triggered by Settings `export backup` or prompt `export`) SHALL serialize `{ app: "devtab", version: 1, data: { groups, settings, notes, snippets, targets, ports } }` as pretty-printed JSON (`2` spaces), trigger a client-side download named `devtab-backup-YYYY-MM-DD.json`, and revoke the temporary object URL after 1000 ms. `timer` is intentionally excluded from backups.

#### Scenario: Exporting user data
- **WHEN** the user clicks `export backup` or runs `export`
- **THEN** a valid JSON file downloads locally containing `app: "devtab"`, `version: 1`, and the six data keys without making any network request

### Requirement: Strict backup validation and resource caps
`sanitizeImport(raw)` SHALL reject any input unless `raw && raw.app === "devtab" && raw.data && typeof raw.data === "object"`, regenerate fresh IDs for imported items, enforce collection caps (`100` groups, `2000` items/group, `500` snippets, `500` targets, `100` ports), and truncate string fields (`name` 40/60, `url`/`notes` 500, `notes` pad `200000`, `snippet.title` 60, `snippet.body` `20000`, `target.name` 80, `port.label` 30, `user` 20).

#### Scenario: Rejecting malformed or foreign JSON
- **WHEN** `sanitizeImport()` receives `null`, `{}`, `{ app: "other", data: {} }`, or `{ app: "devtab" }`
- **THEN** it throws `Error("this is not a DevTab backup")` and leaves current state untouched

#### Scenario: Oversized collection payload
- **WHEN** an import contains more than 100 groups or more than 2000 items in a group
- **THEN** excess entries are truncated via `.slice(0, max)` before saving

### Requirement: URL filtering and field sanitization on import
`sanitizeImport()` SHALL run every link URL through `normalizeUrl()` and silently drop any link with an unusable or non-`http(s)` scheme; SHALL strip invalid target URLs to `""` while preserving the target's name/notes; SHALL drop ports outside integers `1`–`65535`; SHALL fall back invalid `status`, `theme`, `density`, and empty sanitized `user` values to defaults; and SHALL clamp `focusMin` to `[1, 180]` and `breakMin` to `[1, 60]`.

#### Scenario: Dropping malicious URLs in backup
- **WHEN** an imported backup contains `javascript:alert(1)`, `data:text/html,...`, `file:///etc/passwd`, and `https://safe.example.com`
- **THEN** only `https://safe.example.com/` survives in the imported group

#### Scenario: Clamping invalid settings and target statuses
- **WHEN** an imported backup specifies `theme: "unknown"`, `density: "huge"`, `user: "!@#$"`, `focusMin: -999`, `breakMin: 9999`, and `status: "invalid"`
- **THEN** defaults apply for `theme`, `density`, `user`, and `status` (`"todo"`), while `focusMin` clamps to `1` and `breakMin` clamps to `60`

### Requirement: Confirmed replacement and failure feedback
`importFile(e)` SHALL clear `e.target.value` so the same file can be re-selected, parse and sanitize BEFORE asking `window.confirm("Replace everything in DevTab with this backup?")`, persist all keys, re-apply settings and re-render on confirm, and catch JSON/validation errors to show an `import failed: <message>` toast (7 s) without mutating state.

#### Scenario: Invalid JSON file upload
- **WHEN** the user selects a corrupt JSON file
- **THEN** `window.confirm` is never shown, current data is unchanged, and an `import failed:` toast displays the error

## Dependencies & Testing Notes

- **Dependencies:** `js/store.js` (`sanitizeImport`, `THEMES`, `DENSITIES`, `STATUSES`, `DEFAULT_SETTINGS`, `uid`), `js/codec.js` (`normalizeUrl`, `hostOf`), `js/main.js` (`exportData`, `importFile`), `js/ui.js` (`toast`).
- **Current test coverage:** `test/store.test.mjs` has 5 passing tests covering valid backups, invalid backup rejection, malicious URL dropping, invalid settings fallback/clamping, and target/port validation. `exportData()` and `importFile()` UI flow are untested automatically.
- **Known gaps:** `sanitizeImport()` ignores `raw.version` (no future schema version check/migration); `importFile()` does not report dropped links/ports count to the user; `importFile()` calls `await persist()` which overwrites `timer` with the existing in-memory `state.timer` cleanly, though `timer` is not part of `data`.
