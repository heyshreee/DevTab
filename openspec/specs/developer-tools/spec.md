# developer-tools Specification

## Purpose

Defines all offline developer and security utilities in the workspace `tools` tab (`js/workspace.js`) and their pure, unit-tested implementations in `js/codec.js`.

## Requirements

### Requirement: Encoding and decoding utilities
The `tools` tab SHALL provide an `encode / decode` card supporting `Base64` (UTF-8 aware, accepting standard and URL-safe alphabets with or without padding), `URL` (`encodeURIComponent` / `decodeURIComponent` treating `+` as space), `Hex` (stripping `0x`, `\x`, whitespace, `,`, `:`, `-`), and `HTML entities` (named `&amp;`, `&lt;`, `&gt;`, `&quot;`, `&apos;`, `&nbsp;`, plus decimal/hex code points), with an `output → input` swap button and `copy output`.

#### Scenario: Valid round-trip conversion
- **WHEN** the user encodes Unicode text with Base64, URL, Hex, or HTML entities and decodes the result
- **THEN** the original string is recovered (or Latin-1 fallback when decoded bytes are invalid UTF-8)

#### Scenario: Invalid encoded input
- **WHEN** the user attempts to decode invalid Base64, odd-length/non-hex input, or malformed percent-encoding
- **THEN** the output clears and `role="status"` displays a clear error message without throwing an uncaught exception

### Requirement: JWT decode-only inspection
The `jwt decoder` card SHALL parse 2- or 3-part dot-separated JWT tokens via `jwtDecode()` and display formatted `header`, `payload`, optional `iat`/`nbf`/`exp` timestamps (marking `exp` as `expired` or `not expired` relative to local system time), and MUST explicitly state that the token is decoded only and its signature is NOT verified.

#### Scenario: Decoding a well-formed JWT
- **WHEN** the user pastes a valid `header.payload.signature` token
- **THEN** decoded JSON for header and payload renders via `textContent`, timestamps display when numeric, and the notice `decoded only. The signature is not verified.` appears

#### Scenario: Malformed JWT input
- **WHEN** the user enters fewer than 2 or more than 3 dot-separated parts or invalid Base64URL JSON
- **THEN** an inline error reports the structural or JSON failure

### Requirement: Hash generation utility
The `hashes` card SHALL compute `MD5` (compact RFC 1321 JS implementation), `SHA-1`, `SHA-256`, and `SHA-512` (via WebCrypto `crypto.subtle.digest`) live on input with per-row copy buttons and sequence-guarded async updates so stale digests cannot overwrite newer keystrokes.

#### Scenario: Computing hashes for text
- **WHEN** the user types `abc` into the hashes input
- **THEN** `MD5` outputs `900150983cd24fb0d6963f7d28e17f72` and `SHA-256` outputs `ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad`

#### Scenario: Rapid typing race safety
- **WHEN** a slower earlier WebCrypto digest resolves after a newer input event
- **THEN** the stale result is discarded via sequence comparison (`mine !== seq`)

#### Scenario: Cryptographic suitability caveat
- **WHEN** documenting or exposing `MD5` and `SHA-1` outputs
- **THEN** DevTab MUST treat them strictly as checksum/learning utilities, not collision-resistant or password-hashing primitives

### Requirement: Timestamp conversion
The `timestamp` card SHALL accept Unix seconds, Unix milliseconds (auto-detected when `|n| >= 1e11`), or date strings via `describeTime()`, output `unix (s)`, `unix (ms)`, `ISO 8601`, `UTC`, and `local` rows with copy buttons, and provide a `now` button.

#### Scenario: Auto-detecting milliseconds vs seconds
- **WHEN** the user enters `1700000000` or `1700000000000`
- **THEN** both resolve to `2023-11-14T22:13:20.000Z`

#### Scenario: Invalid date input
- **WHEN** the user enters an unparseable string
- **THEN** an inline error displays `unrecognised date or timestamp`

### Requirement: JSON formatter, minifier, and validator
The `json` card SHALL support `format` (2-space indent), `minify`, `validate`, and `copy`, reporting parse failures inline via `role="status"` without destroying the input text.

#### Scenario: Formatting valid JSON
- **WHEN** the user enters valid JSON and clicks `format`
- **THEN** the input pretty-prints with 2-space indentation and `role="status"` shows `formatted`

#### Scenario: Preserving invalid JSON on error
- **WHEN** the user clicks `format`, `minify`, or `validate` on malformed JSON
- **THEN** the input text remains intact and the `SyntaxError` message renders in `.err`

### Requirement: Regular expression tester
The `regex` card SHALL evaluate patterns via `runRegex(pattern, flags, text, cap = 500)`, automatically appending the `g` flag if omitted, returning match indices, texts, capture groups, and named groups, displaying up to 50 matches in the DOM, and returning compilation errors cleanly without crashing.

#### Scenario: Invalid regex or empty match safety
- **WHEN** the user enters an invalid pattern `(` or a zero-width pattern `a*`
- **THEN** invalid syntax shows the error message and zero-width patterns terminate cleanly at the match cap without hanging in an infinite loop

### Requirement: Random string generator
The `random string` card SHALL generate strings using `crypto.getRandomValues` with rejection sampling (`randomString()`) to avoid modulo bias across selectable charsets (`a-z`, `A-Z`, `0-9` checked by default; `symbols` unchecked), clamping UI length to `[4, 256]`.

#### Scenario: Empty charset selection
- **WHEN** all charset checkboxes are unchecked and the user clicks `generate`
- **THEN** `randomString()` throws and displays `pick at least one character set`

## Dependencies & Testing Notes

- **Dependencies:** `js/codec.js` (zero DOM / `chrome.*` dependencies), `js/workspace.js`, `js/ui.js`.
- **Current test coverage:** `test/codec.test.mjs` has 14 passing tests covering MD5 RFC 1321 vectors/boundaries, SHA-256, Base64, Hex, HTML entities, URL codec, JWT decode, timestamps, JSON helpers, regex runner, and random strings. `SHA-1` and `SHA-512` vectors, invalid UTF-8 fallback, and UI cards are not yet automated-tested.
- **Known gaps:** `randomString()` does not validate `len` bounds internally (clamping happens only in `workspace.js`); `runRegex()` runs synchronously on the main thread (ReDoS risk on pathological patterns); `hashCard()` has no `try/catch` if `crypto.subtle.digest` fails in non-secure contexts.
