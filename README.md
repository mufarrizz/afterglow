# After Glow: Farewell Party 2026–27

A single-page website for the farewell party. Guests can ask questions or leave suggestions for the hosts, and can apply to perform. Hosts (admins) can reply to messages and view performance applications.

Works on phone and desktop. Everything lives in one file: `index.html`.

## Features

- **Venue card**: FTV Lounge Exotica Arcade, linking to Google Maps.
- **Messages**
  - Anyone can post a message tagged as a **Question** or **Suggestion**.
  - Name is **optional**. Leaving it blank posts as "Anonymous".
  - The form states clearly that all messages are public.
  - Admins can reply, and replies show publicly under the message.
- **Apply to Perform**
  - Requires name, what they want to perform, and phone number.
  - Applications are **private** and only visible to logged-in admins. The form says so.
- **Admin login**
  - Hidden behind a tiny unlabeled dot at the very bottom of the page.
  - Three admin accounts: Mufarriz, Farhan, Prabal, each with a unique 6-digit code.
  - Wrong codes always show "Invalid code".
  - Logged-in admins get reply boxes on messages and an extra **Applications** tab.

## Files

| File | Purpose |
|------|---------|
| `index.html` | The whole site (HTML, CSS, JavaScript) |
| `README.md` | This file |

## Admin codes

The codes are stored in the `ADMIN_CODES` object near the top of the `<script>` section in `index.html`:

```js
const ADMIN_CODES = {
  "XXXXXX": "Mufarriz",
  "XXXXXX": "Farhan",
  "XXXXXX": "Prabal"
};
```

To change a code, edit the number in quotes. Don't commit the real codes to a public repository.

## Common edits

| To change | Where |
|-----------|-------|
| Site name | `<title>`, the `<h1 class="title">` heading, and the footer |
| Venue name | `.venue-name` element |
| Venue link | `href` on the `.venue-card` link |
| Colors | CSS variables at the top of the `<style>` block (`--gold-1`, `--gold-2`, `--ink`, etc.) |
| Fonts | Google Fonts link in `<head>` (Cormorant Garamond for the heading, Inter for body text) |

## How data is stored

Messages and applications are saved with the `window.storage` API (shared mode), so everyone who opens the site sees the same messages. Keys used:

- `msg:<id>` for public messages (and their replies)
- `app:<id>` for performance applications

**Important:** `window.storage` is provided by Claude's artifact environment. It will work when the site is opened as a Claude artifact, but **not** if you copy `index.html` to ordinary hosting (GitHub Pages, Netlify, etc.). There, the page loads but sending and loading messages will fail. To host elsewhere, replace the `window.storage` calls with a real backend or database (Firebase, Supabase, etc.).

## Security notes

- Admin codes are checked in the browser, so anyone who views the page source can read them. That's fine for a casual event, but it isn't real security.
- Applications and messages are stored in shared storage. The page code only shows applications to admins, but this protection also lives in the browser.
- For stronger protection, move code checking and application storage to a server.
- User-submitted text is HTML-escaped before display to prevent script injection.

## Browser support

Any modern browser (Chrome, Safari, Firefox, Edge) on phone or desktop.
