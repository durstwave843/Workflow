# Homebox Inbox Triage Tool — Claude Code Prompt

## Overview

Build a self-contained single-page HTML/CSS/JS application: a keyboard-driven slideshow triage tool for Homebox (the self-hosted inventory app at `sysadminsmedia/homebox`). The app lets the user rapidly process items sitting in a designated INBOX location — viewing each item’s photo and metadata, assigning tags and/or a destination location via keyboard shortcuts, then advancing to the next item.

-----

## ⚙️ CONFIG — Fill These In Before Running

At the top of the generated file, define a `CONFIG` block as plain JS constants. The user will edit these directly:

```js
// ============================================================
//  USER CONFIG — edit before use
// ============================================================
const CONFIG = {
  // Full base URL of your Homebox instance, no trailing slash
  // Local example:  "http://192.168.1.50:7745"
  // Tunnel example: "https://homebox.yourdomain.com"
  HOMEBOX_BASE_URL: "http://YOUR_HOMEBOX_HOST:PORT",

  // Homebox account credentials (used to obtain a JWT via POST /api/v1/users/login)
  USERNAME: "your@email.com",
  PASSWORD: "yourpassword",

  // Exact name of the location that acts as your inbox queue
  // The app will look up its UUID from GET /api/v1/locations
  INBOX_LOCATION_NAME: "INBOX",

  // How many items to pre-fetch per page from the API
  // (GET /api/v1/items?locations=UUID&pageSize=N)
  PAGE_SIZE: 50,

  // Optional: delay in ms between consecutive PUT calls to avoid
  // SQLite concurrency issues (see Issue #669 in hay-kot/homebox)
  PUT_DELAY_MS: 150,
};
// ============================================================
```

-----

## Functional Requirements

### Authentication

- On load, call `POST {CONFIG.HOMEBOX_BASE_URL}/api/v1/users/login` with `{ username, password }`.
- Store the returned Bearer token in memory (never localStorage — this runs locally).
- Attach `Authorization: Bearer {token}` to every subsequent API call.

### Bootstrap

After login, in parallel:

1. `GET /api/v1/locations` — fetch all locations, cache as `{ name → id }` and `{ id → name }` maps.
1. `GET /api/v1/labels` — fetch all labels, cache as `{ name → id }` and `{ id → name }` maps.
1. Find the UUID of `CONFIG.INBOX_LOCATION_NAME` from the location list.
1. `GET /api/v1/items?locations={INBOX_UUID}&pageSize={PAGE_SIZE}&page=1` — load the initial queue.

If the INBOX location is not found, show a clear error: “No location named ‘{CONFIG.INBOX_LOCATION_NAME}’ found. Check your CONFIG.”

### Item Queue

- Hold items in a local array as the working queue.
- Track `currentIndex` (starts at 0).
- When `currentIndex` reaches the last loaded item, attempt to fetch the next page if `total > loaded`.
- When all items are processed, show a “✓ Inbox empty” completion screen.

### Per-Item Display (the Slideshow Card)

For the current item:

1. `GET /api/v1/items/{id}` — fetch full details.
1. `GET /api/v1/items/{id}/attachments` — fetch attachments; display the first photo-type attachment as the hero image. If no photo, show a placeholder icon.
1. Show:
- Item name (large)
- Current location name (resolved from UUID)
- Current labels/tags (as chips)
- Description (if any)
- Asset ID
- Queue progress: “Item 3 of 17”

### Tag Assignment

- Display a tag picker panel (visible or toggleable).
- List all labels from the cached label list as clickable chips.
- Clicking a chip toggles it on/off for the current item (does not save yet — save happens on Advance or explicit Save).
- Allow creating a new label on-the-fly: type a name → `POST /api/v1/labels` → add to cache and auto-select it.

### Location Assignment

- Display a location picker panel.
- List all locations as a scrollable list or searchable dropdown (filter-as-you-type).
- Clicking a location selects it as the destination (replaces the current pending locationId).
- Default pending location = current item’s location (so advancing without change is a no-op on location).

### Saving

When the user advances to the next item (via keyboard or button):

1. Build the update payload: start with the full `ItemOut` object fetched earlier.
1. Overwrite `locationId` with the selected destination location UUID.
1. Overwrite `labelIds` with the array of selected label UUIDs.
1. `PUT /api/v1/items/{id}` with the complete payload (Homebox requires all scalar fields — do not send a partial body).
1. Respect `CONFIG.PUT_DELAY_MS` before loading the next item.
1. Show a brief inline success toast (“Saved ✓”) or error message if the PUT fails.

### Keyboard Shortcuts

|Key           |Action                                               |
|--------------|-----------------------------------------------------|
|`→` or `Space`|Save current + advance to next item                  |
|`←`           |Go back to previous item (re-display, do not re-save)|
|`S`           |Save current item without advancing                  |
|`T`           |Focus the tag search/filter input                    |
|`L`           |Focus the location search/filter input               |
|`Esc`         |Dismiss any open picker panel                        |
|`?`           |Toggle keyboard shortcut help overlay                |

Show a persistent, subtle keyboard shortcut legend at the bottom of the UI.

### Skip / Defer

Add a “Skip →” button (also mapped to `X` key) that advances without saving any changes — leaves the item untouched in the queue and removes it from the local working list only (so it won’t reappear until the page is refreshed).

-----

## UI / Aesthetic Direction

This is a utilitarian triage tool — think **industrial/utilitarian dark theme** with strong typographic hierarchy. NOT generic purple-gradient AI aesthetic. Specific direction:

- **Background**: near-black `#0e0e0e` with a very subtle `#1a1a1a` card surface.
- **Accent**: a single punchy amber/yellow `#f5a623` for active states, selected chips, and progress.
- **Typography**: use `JetBrains Mono` (Google Fonts) for the item name and meta — it fits the inventory/cataloging context. Body text in `DM Sans`.
- **Layout**: two-column on desktop — left column is the item card (photo + metadata), right column is the pickers (tags + location). Single column stacked on mobile.
- **Photo**: large, fills the left card with `object-fit: cover`. No decorative chrome around it — the image bleeds to the card edges.
- **Progress bar**: thin amber bar across the very top of the page showing queue completion percentage.
- **Transitions**: when advancing, the item card slides out left and new one slides in from right (CSS transition, ~200ms). Snappy, not bouncy.
- **Tag chips**: dark pill shape, amber border on selected. Hover shows slight glow.
- **Location list**: compact monospace list, amber highlight on selected row, filter input at top.

-----

## File Structure

Generate a **single self-contained `homebox-triage.html` file**. All CSS and JS inline. No build step, no npm, no bundler. Must work by opening the file directly in a browser (or serving it from the Pi with `python3 -m http.server`).

Import only from CDN:

- Google Fonts: JetBrains Mono, DM Sans
- No frameworks (vanilla JS only — no React, no Vue)

-----

## API Reference Summary (from sysadminsmedia/homebox OpenAPI spec)

```
POST   /api/v1/users/login          { username, password } → { token }
GET    /api/v1/locations            → [{ id, name, ... }]
GET    /api/v1/labels               → [{ id, name, color, ... }]
POST   /api/v1/labels               { name, color, description } → { id, name }
GET    /api/v1/items                ?locations[]=UUID&pageSize=N&page=N → { items: [...], total, page, pageSize }
GET    /api/v1/items/{id}           → ItemOut (full object including locationId, labelIds, etc.)
GET    /api/v1/items/{id}/attachments → [{ id, type, fileName, ... }]
PUT    /api/v1/items/{id}           ItemUpdate (full body, all scalar fields required) → ItemOut
```

Attachment photo URL pattern (for displaying images):

```
GET {HOMEBOX_BASE_URL}/api/v1/items/{itemId}/attachments/{attachmentId}
```

with Bearer token in the Authorization header. Fetch the image as a blob and convert to an object URL for display since the endpoint requires auth.

-----

## Error Handling

- Login failure: show a styled error card with the HTTP status and message. Do not proceed.
- 401 on any subsequent call: show “Session expired — reload the page.”
- PUT failure on save: show inline error on the card, allow retry. Do not advance.
- Empty INBOX: show a friendly “Nothing in your inbox” state with a refresh button.
- Network error: show connection error with the attempted URL (helps debug tunnel vs. local access).

-----

## Notes for Claude Code

- The Homebox PUT endpoint requires **all scalar fields** from the ItemOut object — do not construct a minimal payload. GET first, spread all fields, then overwrite only `locationId` and `labelIds`.
- The `labelIds` field in the PUT body is an array of UUIDs.
- Attachment images require the Bearer token — fetch as blob + `URL.createObjectURL()`.
- Add `PUT_DELAY_MS` between saves to avoid SQLite concurrency issues documented in hay-kot/homebox Issue #669.
- The INBOX location must be resolved by name → UUID at startup using `GET /api/v1/locations`; the UUID is not known in advance.
- The active fork is `sysadminsmedia/homebox` (v0.24.x). The API is stable and matches the original `hay-kot/homebox` spec.
