# grouped-links Specification

## Purpose

Defines unlimited grouped link rendering, default groups, link and group CRUD dialogs, group collapse/expand, drag-and-drop reordering, right-click context menu actions, and undoable mutations implemented in `js/main.js` and `js/store.js`.

## Requirements

### Requirement: Unlimited grouped links display
The `#groups` container SHALL render every group in `state.groups` showing its caret toggle, name, item count, hover/focus-revealed group tools (`+`, `✎`, `✕`), and list of links with favicon/fallback badge, name, and stripped hostname (`hostOf(url)`), plus a `+ group` button.

#### Scenario: Rendering default groups on first run
- **WHEN** `defaultGroups()` initializes a fresh profile
- **THEN** six groups (`daily`, `ai`, `dev`, `labs`, `bug bounty`, `recon & reference`) render with `GitHub`, `Gmail`, and `Claude` pinned and all URLs using `https://`

#### Scenario: Collapsing and expanding a group
- **WHEN** the user clicks a group header button
- **THEN** `g.collapsed` toggles, `aria-expanded` updates, the group's links hide or show, and `groups` persists to storage

### Requirement: Link creation and editing dialog
`openEdit(itemId, defaultGid)` SHALL present a modal dialog allowing users to set `name` (max 60), `url` (required), target `group` (including `+ new group…`, max 40, defaulting to `inbox` when blank), and `pin` status, validating `url` via `normalizeUrl()` before saving.

#### Scenario: Creating a link in a new group
- **WHEN** the user submits a valid URL, selects `+ new group…`, enters a group name, and clicks `save`
- **THEN** the group is created (or reused case-insensitively), the link is appended, `groups` persists, and the UI re-renders

#### Scenario: Rejecting an unsafe or invalid URL
- **WHEN** the user enters `javascript:alert(1)` or an invalid URL in the link dialog and submits
- **THEN** the inline `role="alert"` error displays the `normalizeUrl()` message, focus returns to the URL field, and the dialog stays open without saving

### Requirement: Group creation, renaming, and confirmed deletion
Users SHALL be able to add groups via `+ group`, rename existing groups via `✎` (`askText`, max 40), and delete groups via `✕` only after confirming a `window.confirm` prompt that names the group and its link count.

#### Scenario: Cancelling group deletion
- **WHEN** the user clicks `✕` on a group and cancels the confirmation dialog
- **THEN** the group and all of its links remain intact

#### Scenario: Confirming group deletion with undo
- **WHEN** the user confirms deleting a group with `N` links
- **THEN** the group is removed, `groups` persists, and a 7-second toast offers an `undo` button restoring the exact pre-deletion snapshot

### Requirement: Drag-and-drop link reordering and cross-group moves
Link `<li>` elements SHALL be draggable (`draggable="true"`, anchor `draggable="false"`) to reorder within a group (`drop-before` indicator) or append to another group when dropped on the group section, ignoring drops onto the dragged item itself.

#### Scenario: Moving a link before another link
- **WHEN** the user drags link A and drops it onto link B in the same or another group
- **THEN** link A is removed from its source group, inserted immediately before link B in the destination group, and `groups` persists

#### Scenario: Dropping a link onto a group container
- **WHEN** the user drags a link onto a group section outside any specific item
- **THEN** the link appends to the end of that group

### Requirement: Link context menu actions
Right-clicking a link item SHALL open `#ctx` (`role="menu"`, clamped within viewport bounds with 8px margin) offering `open in new tab`, `edit…`, `pin to top row` / `unpin`, `copy url`, and `delete` (with undo toast), and dismiss on click, scroll, or `Escape`.

#### Scenario: Deleting a link via context menu
- **WHEN** the user right-clicks a link, selects `delete`, and then clicks `undo` in the toast within 7 seconds
- **THEN** the link is initially removed and then restored to its previous group and position

## Dependencies & Testing Notes

- **Dependencies:** `js/main.js` (`render`, `groupEl`, `itemEl`, `moveItem`, `showMenu`, `openEdit`, `mutate`, `addGroup`, `renameGroup`, `deleteGroup`), `js/store.js` (`defaultGroups`, `persist`, `uid`), `js/ui.js` (`favicon`, `askText`, `openDialog`, `copyText`, `toast`), `js/codec.js` (`normalizeUrl`, `hostOf`).
- **Current test coverage:** `test/store.test.mjs` verifies `defaultGroups()` shape and `https?://` URLs. Drag-and-drop, context menu keyboard arrows, undo timing, and `openEdit` have no automated tests yet.
- **Known gap:** Context menu (`#ctx`) focuses the first button on open but does not implement `ArrowDown`/`ArrowUp` roving focus.
