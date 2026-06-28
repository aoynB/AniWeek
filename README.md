# AniWeek — Weekly Anime Schedule

A beautiful, AniList-powered weekly anime schedule viewer. See every episode airing this week and know at a glance which shows are on your list.

![AniWeek Preview](preview.png)

## Features

- 📅 **Full week view** — browse Mon–Sun with a single click
- 🔄 **AniList sync** — logs in with OAuth, marks shows already on your list
- 🎯 **Filter by your list** — toggle to see only shows you're watching
- 🌐 **Guest mode** — browse the schedule without logging in
- 📱 **Fully responsive** — works great on mobile
- ⚡ **No backend needed** — pure HTML/CSS/JS, host anywhere

---

## Setup (5 minutes)

### 1. Create an AniList API App

1. Go to [https://anilist.co/settings/developer](https://anilist.co/settings/developer)
2. Click **Create new client**
3. Name: `AniWeek` (or anything you like)
4. Redirect URL: `https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/`
   - Use your exact GitHub Pages URL
   - For local testing also add: `http://localhost:5500/` or `http://127.0.0.1:5500/`
5. Click **Save** — note your **Client ID**

### 2. Add your Client ID to the site

Open `index.html` and find this line near the top of the `<script>`:

```js
const CLIENT_ID   = ''; // ← paste your AniList Client ID here
const REDIRECT_URI = window.location.origin + window.location.pathname;
```

Replace the empty string with your Client ID:

```js
const CLIENT_ID = '12345'; // your actual ID
```

### 3. Deploy to GitHub Pages

```bash
git init
git add index.html README.md
git commit -m "Initial commit"
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git
git push -u origin main
```

Then in your repo: **Settings → Pages → Source: main branch / root**.

Your site will be live at `https://YOUR-USERNAME.github.io/YOUR-REPO/`

---

## Local Development

Just open `index.html` in a browser — no build step needed.

For OAuth to work locally you'll need a local server (Live Server extension in VS Code works great). Add `http://127.0.0.1:5500/` as an additional redirect URL in your AniList app settings.

---

## How It Works

- Uses the **AniList GraphQL API** (free, no key needed for public data)
- OAuth2 implicit flow — your access token is stored in `localStorage`
- Fetches all 7 days of the current week in parallel on load
- Matches airing show IDs against your AniList media list

---

## Tech Stack

- Plain HTML, CSS, JavaScript — zero dependencies, zero build tools
- [AniList GraphQL API](https://anilist.gitbook.io/anilist-apiv2-docs/)
- Google Fonts (Space Grotesk + Noto Sans JP)

---

## License

MIT — do whatever you like with it.
