# Directory

Directory sources in **Settings › Directory** look up people by name or number for dial-field autocomplete, incoming caller ID, and contact import ([[Contacts and call log]]).

![Directory search](https://raw.githubusercontent.com/HSMM/MacroSIP/main/docs/screenshots/light/directory-search.png?v=1)

## Sources

Add a source with **+** and verify it with **Test**. Drag rows to reorder search priority; sources with **On** turned off are skipped during search and sync. Removing a source with **−** keeps previously imported contacts (and deletes the Google OAuth token from the Keychain).

| Type | Fields and behavior |
|---|---|
| **LDAP** | **Server** (`ldap://` or `ldaps://`), **Use StartTLS** (ignored for `ldaps://`), **Base DN**, **Bind DN** (empty for anonymous bind), **Password** (Keychain `com.hsmm.macrosip`), and **Search filter** (default `(\|(cn=*%s*)(telephoneNumber=*%s*))`, `%s` = query). |
| **URL (CSV or JSON)** | `http://`, `https://`, or `file://` **URL**, **Format** (`CSV` or `JSON`, detected from extension), and **Refresh every** (`Hour`, `6 hours`, `Day`, `Week`). CSV needs a header row, `,` / `;` / tab delimiters, and UTF-8 or Windows-1251; JSON needs an object array (or wrapper object). Recognized fields: `name`, `first name`, `last name`, `number` / `phone` / `telephone` / `extension`, `mobile` / `cell`, `email` / `mail`, `organization` / `company` (case, spaces, `_`, `-` ignored); numberless rows are skipped. |
| **macOS Contacts** | Local Mac address book. Permission is requested only on **Allow access**; if denied, status shows **Access denied** with **Open System Settings…**. |
| **Google Contacts** | Browser OAuth 2.0 + PKCE (local loopback) for read-only People API access. Token stored in Keychain (`com.hsmm.macrosip.google`), revocable in your Google Account. Builds without a Desktop OAuth client ID show `"Google sign-in is not configured in this build"`. |

## Modes and merge rules

- **Search only** queries sources live for dial-field suggestions and incoming caller ID without saving entries to disk.
- **Import into Contacts** creates and updates cards via **Import now** and on schedule (the chosen interval for URL feeds; daily for LDAP, Google Contacts, and authorized macOS Contacts).

Imports match existing contacts by normalized digits without creating duplicates:
- Cards created by the **same source** follow the directory on refresh: name, organization, email, and photo update, and new numbers are added.
- Cards you created or edited manually keep their existing data and receive only missing fields (empty organization or email, missing photo, new numbers).
- Notes, favorite status, and preferred calling account stay untouched (newly created cards get the note `Imported from <Source>`).

## Dial-field suggestions and caller lookup

- **Dial-field autocomplete.** With **Search directories from the number field** on (default), search runs after **Minimum characters** (`1–5`, default `2`, including digits) and a `300 ms` pause, fetching up to **Results per source** (`1–10`, default `5`) within `3 s`. Local contacts sort first and hide matching directory numbers. Click to fill the number, press `Return` to call, or `Escape` to close (`Escape` again clears the field).
- **Incoming caller lookup.** With **Look up names of incoming callers** enabled (default), search-only sources are queried for up to `1 s` while the call rings (imported cards match locally by digits). A match supplies the caller name when the SIP display name is empty or repeats the number, and is recorded in the call log.

## Statuses and errors

| Status | Meaning |
|---|---|
| **Connected** / **Synced … ago** | Last **Test**, search, or import succeeded (last fetch for URL feeds). |
| **Sign in required** | Google token missing or revoked; search skips the source until you click **Sign In…** and re-authorize. |
| **Access denied** | macOS Contacts permission denied (**System Settings › Privacy & Security › Contacts**). |
| **Off** | **On** toggle is switched off. |
| Error message | Timeout, network/HTTP error, invalid `Bind DN` or password, malformed CSV/JSON, or `"Google sign-in is not configured in this build"`. Failed sources pause for `60 s` before retrying ([[Troubleshooting]]). |

Other pages: [[Home]] · [[Главная]] (Русский)
