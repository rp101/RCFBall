# Rotary Club Pick'em

A static pick'em bracket for a 3-game weekly slate, with an editable
member roster (name, per-game pick as free text, and total points).
No build step, no dependencies, no backend — it's one self-contained
`index.html`.

## Files

```
.
├── index.html     # the whole app (HTML + CSS + JS)
├── render.yaml     # Render static site config
└── README.md
```

## Run it locally

Just open `index.html` in a browser, or serve it:

```bash
python3 -m http.server 8000
# visit http://localhost:8000
```

## Deploy to GitHub Pages

1. Create a new GitHub repo and push these files to the `main` branch:

   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```

2. In the repo on GitHub: **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Under **Branch**, choose `main` and folder `/ (root)`, then **Save**.
5. GitHub will publish the site at:
   `https://<your-username>.github.io/<your-repo>/`
   (first deploy can take a minute or two).

## Deploy to Render

**Option A — dashboard (no config file needed):**
1. Push this repo to GitHub (see steps above).
2. In Render: **New → Static Site**, connect the repo.
3. Build command: leave blank.
4. Publish directory: `.` (repo root).
5. Click **Create Static Site**.

**Option B — using `render.yaml` (included in this folder):**
1. Push this repo to GitHub with `render.yaml` at the root.
2. In Render: **New → Blueprint**, connect the repo. Render will read
   `render.yaml` and set the static site up automatically.

Either way, Render gives you a live URL like `https://rotary-club-pickem.onrender.com`.

## Editing the matchups

Games 1, 2, and 3 are editable, but locked by default — only someone who
knows the webmaster password can unlock editing. Everything else on the
page (the roster, Export CSV, Email buttons) is always open to everyone
and unaffected by this lock.

1. Click **🔒 Webmaster Edit** above the games.
2. Enter the password (default: `51861306`).
3. Click any team's abbreviation, name, or record to edit it in place.
   Press Enter (or click elsewhere) to confirm an edit.
4. Click **🔓 Lock Matchups** to lock it again, or just reload the page —
   the *lock* always resets to locked on a fresh page load, but any saved
   matchup edits stick around (see Persistence below).
5. While unlocked, a **Reset to defaults** link appears, which restores
   the original Chiefs/Bills, 49ers/Rams, Eagles/Cowboys matchups and
   clears the saved edits.

**To change the password**, open `index.html` and edit this line near
the top of the `<script>` block:

```js
const WEBMASTER_PASSWORD = '51861306';
```

Important: this is a simple client-side check, not real security — since
the whole page (password included) is sent as plain text to the browser,
anyone who views the page source can find it. It's meant to stop casual
visitors from editing the matchups, not a determined snoop.

### Persistence (and its limits)

Matchup edits are automatically saved to the browser's `localStorage` as
you type (while unlocked), and reloaded automatically the next time the
page loads. This means:

- **Edits survive a reload on the same browser/device.** Refresh the
  page, close and reopen the tab, even restart the browser — the
  webmaster's last saved matchups will still be there.
- **Edits do *not* sync to other visitors, devices, or browsers.**
  There's no server or database behind this site, so there's no way for
  one person's edit to instantly appear for everyone else. If the
  webmaster edits on their laptop, someone opening the same URL on their
  phone (or a different browser) will still see whatever was last saved
  *in that browser* — which, if it's never been edited there, is just
  the original defaults.
- **This applies the same way whether the page is linked to from a Wix
  site or hosted directly** — embedding it in Wix doesn't change how
  `localStorage` works.
- If you need every visitor everywhere to see the same live update
  automatically, that requires a real backend/database, which is outside
  what a static, no-build site like this can do.



## Pool Roster

- **Member** — free-text name field. Click **+ Add Member** for as many
  rows as you need.
- **Game 1 / Game 2 / Game 3** — free-text fields for each member's pick
  (not tied to the team names above — type whatever you'd like).
- **Total Points** — a number field for tracking each member's running
  score.
- Each row has a small **×** to remove that member.

None of this is saved between visits — the roster lives only in the
browser tab's memory, so refreshing the page clears it. Use **Export CSV**
or **Email Roster** (below) whenever you want a saved snapshot.

## Exporting picks to CSV

The **Export CSV** button downloads a `pickem-picks-YYYY-MM-DD.csv` file
with one row per member per game:

```
Date,Time,Member Name,Game Bracket,Game Selection,Total Points
```

- **Date / Time** — when the export was generated.
- **Game Bracket** — "Game 1", "Game 2", or "Game 3".
- **Game Selection** — whatever text that member typed for that game.
- **Total Points** — that member's current point total, repeated on each
  of their three rows.

## Emailing the roster

There are two **Email** buttons, since Outlook works differently depending
on whether someone uses the desktop app or the web version — a plain
`mailto:` link only ever reaches a native desktop app (if one's even set
as the operating system's default), never Outlook on the web.

**Email (Desktop App)** — uses a standard `mailto:` link. Opens whatever
mail app is set as the default on that device: Outlook desktop, Apple
Mail, Thunderbird, etc. Both are addressed to `Johncurtinsr@att.net`
with the subject "Rotary Club Pick'em - Roster Export" and the roster
data in the body.

**Email (Outlook Web)** — opens Outlook on the web
(`outlook.office.com`) in a new tab using Microsoft's own compose deep
link, pre-filled the same way. If the person isn't already signed into
a Microsoft 365 account in that browser, Microsoft will prompt them to
sign in first, then land on the pre-filled compose window.

Both buttons share the same reliability safeguards:

- Triggered via a real link click/new-tab open (not a script redirect),
  which browsers handle more consistently.
- The full roster is also copied to your clipboard every time, so if a
  draft doesn't open the way you expect, you can paste the data into
  any webmail instead.
- If the roster is long enough to risk hitting a URL length limit, the
  draft body is trimmed with a note — your clipboard still gets the
  complete, untrimmed version.
- A status line appears under the roster after clicking, telling you
  what happened.

Two things neither button can fix, because they're outside what a
webpage can control:

- **Both only draft the email — you still click Send yourself.**
  Browsers don't allow a page to silently send email on your behalf,
  both for security and so you always get to review it first.
- **Email (Desktop App) needs a default mail app configured on the
  device.** Some Windows/Linux setups have no default mail app at all
  (only webmail in a browser tab) — in that case nothing will open no
  matter what a webpage does, which is exactly why the clipboard
  fallback and **Email (Outlook Web)** option exist.

To change the recipient address, search for `Johncurtinsr@att.net` in
`index.html`'s `<script>` block and replace it (it appears once, used by
both buttons).

## Customizing

- **Roster starting rows:** search for `addMember()` near the bottom of
  the `<script>` block — currently seeded with 3 blank rows.
- **Colors / fonts:** all defined as CSS custom properties at the top of
  the `<style>` block (`:root { ... }`).
