# Deploying WATCHTEC

One static page. No build step, no database, no API keys, no server bill.
Everything in this folder is exactly what gets published.

```
index.html             the whole app (147 KB)
render.yaml            Render Blueprint — static site + all security headers
manifest.webmanifest   installable app metadata
_headers               security headers for Netlify / Cloudflare Pages
netlify.toml           Netlify config
vercel.json            Vercel config
robots.txt             allow indexing
.nojekyll              stops GitHub Pages running Jekyll
README.md              full documentation
```

---

# ⭐ RENDER (recommended)

Render gives static sites away free — global CDN, automatic HTTPS, auto-deploy on every git push,
custom domains included. There are no cold starts for static sites (that only affects their web
services), so the app is instant every time.

## What you need first

Render deploys from a **Git repository** — there is no drag-and-drop. So step one is always:
get these files into a GitHub (or GitLab / Bitbucket) repo.

```bash
cd watchtec-deploy
git init
git add -A
git commit -m "WATCHTEC v3.0.0"
git branch -M main
git remote add origin https://github.com/<your-username>/watchtec.git
git push -u origin main
```

Or on github.com: **New repository → `watchtec` → Create**, then **uploading an existing file → drag
all files in this folder → Commit changes**.

> Keep `render.yaml` at the **root** of the repo, next to `index.html`. Render reads it from there.

## Path A — Blueprint (recommended: headers applied automatically)

1. Sign in at <https://dashboard.render.com>.
2. **New +** → **Blueprint**.
3. Connect your GitHub account and pick the `watchtec` repo → **Connect**.
4. Render reads `render.yaml`, shows a service named **watchtec** → press **Apply**.
5. Wait for the first deploy (about a minute). Your site is live at
   **`https://watchtec.onrender.com`** (or `watchtec-xxxx.onrender.com` if the name is taken).

That's it. `render.yaml` already sets the publish path to the repo root, enables deploy-on-commit,
and installs all nine header rules (CSP, X-Frame-Options, nosniff, Referrer-Policy,
Permissions-Policy, HSTS, and cache policy). Every push to `main` redeploys automatically.

## Path B — Click through the dashboard

1. **New +** → **Static Site** → connect the repo.
2. Settings:
   - **Name:** `watchtec`
   - **Branch:** `main`
   - **Build Command:** *leave completely empty*
   - **Publish Directory:** `.`
3. **Create Static Site.**
4. Then add the headers yourself: **your service → Settings → Headers → Add Header**. Paste these
   nine rules (same values as `render.yaml`):

| Path | Name | Value |
|---|---|---|
| `/*` | Content-Security-Policy | `default-src 'self'; script-src 'self' 'unsafe-inline' https://cdn.jsdelivr.net; style-src 'self' 'unsafe-inline'; img-src https: http: data: blob:; media-src https: http: blob:; connect-src https: http:; frame-src https://archive.org https://*.archive.org; object-src 'none'; base-uri 'none'; form-action 'none'; frame-ancestors 'self'; upgrade-insecure-requests` |
| `/*` | X-Frame-Options | `SAMEORIGIN` |
| `/*` | X-Content-Type-Options | `nosniff` |
| `/*` | Referrer-Policy | `no-referrer` |
| `/*` | Permissions-Policy | `geolocation=(), microphone=(), camera=(), payment=(), usb=()` |
| `/*` | Strict-Transport-Security | `max-age=31536000; includeSubDomains; preload` |
| `/index.html` | Cache-Control | `public, max-age=0, must-revalidate` |
| `/` | Cache-Control | `public, max-age=0, must-revalidate` |
| `/manifest.webmanifest` | Cache-Control | `public, max-age=86400` |

> Path A vs B makes no difference to the site itself — only to who types in the headers.

## Custom domain on Render

1. Service → **Settings → Custom Domains → Add Custom Domain**.
2. Enter `watchtec.co.ke` (and `www.watchtec.co.ke` if you want both).
3. At your DNS provider add what Render shows you — normally:
   - `A` record on `@` → the IP Render displays, **or** `ALIAS`/`ANAME` if your provider supports it
   - `CNAME` on `www` → `watchtec.onrender.com`
4. Render issues and renews the TLS certificate automatically once DNS resolves. Usually live within
   an hour of DNS propagation.

## Render gotchas, handled

- **"Build command is required"** → set it to `echo "static site, nothing to build"`. Nothing else
  changes; there is still nothing to compile.
- **Blank page after deploy** → the Publish Directory is wrong. It must be `.` (a single dot), because
  `index.html` sits at the repo root.
- **Headers not appearing** → you used Path B and skipped step 4, or edited `render.yaml` *after*
  creating the service via the dashboard (dashboard-created services are not managed by the
  blueprint). Re-apply the Blueprint, or add them by hand.
- **Do not add a catch-all rewrite** to `/index.html`. WATCHTEC has no client-side routes, and a
  catch-all would also swallow `manifest.webmanifest`.
- **Static sites do not sleep.** The 15-minute spin-down people complain about applies to Render's
  free *web services*, not static sites.

---

## Test it locally before you push

```bash
cd watchtec-deploy
python3 -m http.server 8080
# open http://localhost:8080
```

---

## After deploy — 5 minute checklist

- [ ] Open the Render URL on a phone. Header, hero and the 2+3 grid fit at 390 px.
- [ ] Live tab → **Load channels** → ~10,000 channels appear.
- [ ] Play a radio station → blue player bar appears, audio starts.
- [ ] Tap a podcast → newest episode plays, dated today.
- [ ] **Settings → Refresh now** → "refreshed just now".
- [ ] **Terms & Conditions** and **Contact** open; `0769 679 217` and the email are tappable.
- [ ] <https://securityheaders.com> against your URL → expect **A** or **A+**.
- [ ] <https://pagespeed.web.dev> → single-file page, so scores are strong.

---

## Updating later

The app refreshes its **data** by itself (auto-update, 1–60 min). To ship a new **version of the app**,
edit `index.html`, `git push`, and Render redeploys in about a minute. Toggle
**Settings → Check for app update** in the app to force a cache-busted reload immediately.

Bump `APP_VERSION` inside `index.html` so the footer shows which build is live.

---

## Other hosts (all still work)

- **Netlify:** drag the folder onto <https://app.netlify.com/drop> — `_headers` applies automatically.
- **Cloudflare Pages:** Workers & Pages → Create → Pages → Upload assets.
- **GitHub Pages:** upload files → Settings → Pages → branch `main` → `/ (root)`.
- **Vercel:** `vercel --prod` (uses `vercel.json`).
- **Any cPanel host:** upload everything to `public_html/`.

---

## Support

**Collins UG** · Nairobi, Kenya
📞 0769 679 217 · ✉️ LEADEX44@GMAIL.COM
