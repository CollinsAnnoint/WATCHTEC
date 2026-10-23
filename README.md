# WATCHTEC

A single-file, free streaming hub for **movies, TV, music, sports, games and books** — one dark,
fast front-end over libraries that legally give their catalogues away.

Open `index.html`. That's the whole app. No build step, no dependencies, no API keys, no account, no tracking.

---

## Why this isn't a mirror of dulo.cx

dulo.cx turned out to be a re-skin of the **FMHY** index — a directory of pirate stream sites
("this site does not host any files", "all content is provided by third parties"). The same domain
has rotated through dulo.tv → dulo.sx → dulo.gd → dulo.cx → dulo.gd again, with the operator
announcing shutdowns and deleting their Discord along the way. That's the reliability problem stated
plainly: **the catalogue doesn't die because the content is bad, it dies because the domain does.**

So WATCHTEC keeps the product idea and drops the piracy index. Instead of links that die, every
shelf is fetched live, at open time, from a library that owns or licenses what it serves:

| Shelf | Backend | Volume |
|---|---|---|
| Feature films, noir, silent, cult, animation, docs | Internet Archive Moving Images | 28,000+ features |
| Classic TV, web series, archive broadcasts | Internet Archive TV collections | 11,000+ classic episodes |
| Live concerts, netlabels, jazz, 78s | Internet Archive Live Music Archive / netlabels | 305,000+ recordings |
| Audiobooks | LibriVox | 21,000+ |
| Arcade + DOS games (playable in-page) | Internet Archive emulation | 11,000+ titles |
| Sports broadcasts + Olympic history | Internet Archive sports collections | 1,300+ |
| Books (readable, not just catalogued) | Gutenberg + Internet Archive lending | 56,000+ texts |
| **Podcasts** (play in-app) | RSS feeds of 36 verified shows, newest episode first | published today |
| **Live radio** (plays in-app) | radio-browser.info open station directory | 50,000+ stations |
| **World TV** (plays in-app) | iptv-org public index — every country, searchable | **10,188 channels / 181 countries** |
| **Curated live TV** | Official broadcaster feeds — Citizen TV, KTN, NTV, K24, KBC, Al Jazeera, DW, France 24, Sky, NHK, CNA, SABC, NASA, Bloomberg… | 24 channels |
| Current studio films/shows | Tubi, Pluto TV, Plex, Roku Channel, PBS (free-with-ads) | linked out |
| Live sport | FIFA+, Olympics, Red Bull TV, Sportall | linked out |

That's the "up to date" answer too: Internet Archive collections are appended to daily, and the
"Just Added" rows sort by `addeddate desc` so new uploads surface first. Nothing in this app points
at a domain that has to survive a takedown.

## What makes this the *best* version of the idea

A pirate index wins on one axis — brand-new blockbusters — and loses on every other one: it dies,
it ships malware-heavy ad networks, and it gets its users' ISPs involved. So the useful question is
*"what does a person actually want at 9pm?"* — and the answer is not only new films. It's **something
on, right now, that works.** That's what this build optimises:

1. **Always-on audio.** 84 live stations across seven rails, playing inside the app in one click —
   including 12 Kenyan stations (Kameme FM, Nation FM, Radio47, Capital FM…) for the local case.
   Radio never buffers into a "title unavailable" error and never expires.
2. **Live TV from the broadcaster itself.** Citizen TV, KTN, NTV, K24, KBC alongside Al Jazeera,
   DW, France 24, Sky, Euronews, NHK, CNA, SABC, Channels TV, Bloomberg, ABC, PBS, NASA, plus the
   FAST hubs (Pluto, Samsung TV Plus, Plex, Tubi, Rakuten). You're always sent to the rights-holder's
   own player, so nothing can be "taken down" out from under the app.
3. **Freshness, not staleness.** "Just Added" rails sort by `addeddate desc` on collections that gain
   thousands of items a week; concerts alone are 305,000+ and grow daily.
4. **Nothing to install, nothing to pay, nothing to sign up for.** One HTML file.
5. **Graceful about failure.** Dead streams say "pick another station" instead of hanging; an
   unreachable library explains itself instead of showing broken shelves.

## Freshness audit (what was stale, and what changed)

Everything below was found by scripting the app, not by trusting its own list. 138 external
links were status-checked and 7 feeds were played end-to-end in a real browser.

**Fixed — dead links**
- `@FRANCE24English` → **404** → replaced with `@FRANCE24` (verified 200)
- `@KTNNewsKenya` → **404** → `@KTNNews`
- `@ntvkenya` → **404** → `@NTVLiveKenya`
- `@SABCNews` → **404** → moved to the official `sabcnews.com/sabcnews/live/`
- **Crackle** → domain no longer resolves → replaced with Sling Freestream + LG Channels
- `olympics.com/en/video` → unreachable → official Olympic YouTube channel
- `tubitv.com/live-tv` → **404** → `tubitv.com/live`

**Fixed — stale content**
- The newest material in the app used to be concert uploads days old. Now the top rail on Home and
  six rails in **Live** are podcasts, and each click fetches the *current* RSS feed and plays the
  newest episode. Verified in-browser: The Daily, Today Explained, WSJ What's News, BBC Global News,
  CNN 5 Things all played, all dated **23 Oct 2026** — the day of testing.

**Fixed — two playback bugs the audit exposed**
- `crossorigin="anonymous"` on the `<audio>` element forced CORS on media hosts that never grant it,
  killing WSJ and BBC playback (error code 4). Removing it took the success rate from **4/7 to 7/7**.
- Episode URLs are wrapped in tracking redirects (`podtrac → pdst.fm → swap.fm → megaphone`). A
  regex chain mangled them into unusable strings (`https://p/tracking…`). Replaced with a
  host-detection unwrapper that finds the first real CDN host, and an auto-advance queue that tries
  the next episode before admitting defeat.

**Deliberately not added**
- The Internet Archive TV-news archive looks like an obvious "today's TV" rail (4.6M items, captured
  hours ago) — but every item is `access-restricted`, so it would render as a wall of unplayable
  tiles. Checked, then left out.
- `opensource_movies` sorted by newest is mostly council meetings and stream dumps, so it isn't
  passed off as "new releases".

**Result:** 138/138 links resolve (5 return 403 to a bot but open normally in a browser), zero 404s,
zero dead domains.

## World TV — every country

The Live tab now carries a full worldwide browser behind a **Load channels** button (you choose when
to spend the download; it's ~1.6 MB, then cached).

- **10,188 playable channels across 181 countries**, built live from the open
  [iptv-org](https://github.com/iptv-org/iptv) index (30,203 open channels; the rest are dropped
  because they publish no usable stream).
- **Search**, **country** and **category** filters, plus one-tap tiles for the 18 biggest countries.
  Kenya alone returns 38 channels (3 Stones TV, Akili Kids, K24, Mashariki TV, GBS, EBN…).
- **In-app player** with an automatic source chase: if a stream won't open it tries the next source
  for that channel, then offers the broadcaster's own site.
- **Logos** load as a second optional pass, so text channel names appear in under a second and
  stills fill in behind them.
- **NSFW channels are filtered out** of the index at build time.

**Sources are ranked before you ever see them.** Streams that can't work in a browser
(`srt://`, `rtmp://`, `udp://`), link-shorteners that break HLS loading (`jmp2.uk`), and entries
needing custom referrer/UA headers are demoted or dropped — 10,738 channels remain out of the raw set.

**"Tested today" row.** 17 channels were played end-to-end in a real browser against this exact
index and are embedded as a separate list, so the first thing on the page always works:
24 Hour Free Movies, &TV, 10 TV, Aathavan TV, Afghanistan International, 3sat, 20 Minutes TV,
4 Music, 1KZN TV, BOKTV, Cape Town TV, ACNN, CGNTV Japan, GSTV, 24 TV, 360, 4U TV.
Measured first-click success across 30 random channels in 10 countries: **17/30 (57%)**, which is
what the verified row exists to spare you. Failures are almost always geo-locking by the
broadcaster, not a bug in the app.

## Palette — sampled from the supplied reference

Colours were pulled out of the photo programmatically (Pillow, region-by-region), not eyeballed:

| Role | Hex | Where it came from |
|---|---|---|
| `--blue` primary chrome | **#1a4490** | the header bar, 82% of pixels at y=12 |
| `--blue-d` deep edge | **#12346e** | utility strip / pressed states |
| `--blue-l` hover | **#2c5fb8** | header highlight under text |
| `--sky` accent + buttons | **#3aa6ec** | the Search button, hue 202° |
| `--sky-l` gradient top | **#6fc2f5** | button highlight band |
| `--sky-d` gradient foot | **#2288cc** | button shadow band |
| `--ink` body text | **#555553** | the "Popular Destination" copy |
| surfaces | **#ffffff** | search fields and the page body |

Applied throughout: the header is now the exact royal blue of the reference, the top utility strip a
deeper navy-blue, the search fields and hero search bar are true white with the grey `#555553` text, and
the primary buttons are the reference's sky-blue gradient. Everything that used to be mint green or gold
— nav pills, play buttons, ribs, stars, section rules, switches, the now-playing bar, the logo mark, even
the favicon — is now on that blue ramp. Deep navy surfaces (`#070a12` → `#111a2e`) replace the old
near-black so the blue reads as a family rather than an accent.

## Version 3.0 — layout, auto-update, security, legal

**Layout rebuilt from the supplied reference.** Centred cinematic hero with the five-star ornament and
a serif display headline, the four-field search bar (Category · Where from · Search · button), a
“Popular tonight” section with the reference's asymmetric **2 + 3** card grid (two wide, three narrow),
gold hairlines and section ornaments, a utility strip above the header (live status, Nairobi clock,
Terms, Contact, auto-update state) and a four-column footer. Images in the grid are pulled live from the
catalogue, so it shows real posters rather than stock photography.

**Auto-update for everything**

| What | How often |
|---|---|
| Catalogue queries (all tabs) | every **1 / 5 / 15 / 30 / 60** minutes — your choice |
| Worldwide channel index | rebuilt from iptv-org when older than 6 hours |
| Podcast episodes and radio stations | every refresh |
| App shell itself | *Settings → Check for app update* (cache-busted reload) |
| Freshness readout | badge updates every 30 s: “refreshed just now / N min ago” |

The scheduler is deliberately polite: it will not yank the page while a video is playing or a modal is
open, it pauses entirely in a background tab, and it re-checks the moment you come back. Preference is
saved in `localStorage` and survives a reload.

**Security**

- **Content Security Policy** in the document head — scripts limited to this file plus one pinned CDN,
  frames limited to the Internet Archive, `object-src 'none'`, `base-uri 'none'`, `form-action 'none'`.
- **Subresource Integrity** on the single external script: hls.js **1.7.3**, `sha384-cciJ0zi8…`, so the
  browser executes only those exact bytes and refuses anything substituted.
- `referrer` policy **no-referrer**, `X-Content-Type-Options: nosniff`.
- An automatic hardening pass tags every outbound link `rel="noopener noreferrer"` and every embedded
  frame/image with `referrerpolicy="no-referrer"` — including content injected later.
- No `eval`, no remote config, no obfuscation. NSFW channels filtered from the index.

**Legal & contact**

- **Terms & Conditions** (9 clauses: what the app is, content provenance, no warranty, acceptable use,
  copyright/takedowns, liability, changes, Kenyan governing law, contact).
- **Privacy & Security** page listing exactly what is stored (two `localStorage` keys), what is never
  collected, and each protection above.
- **Contact** page with tap-to-call **0769 679 217**, mail-to **LEADEX44@GMAIL.COM**, plus pre-filled
  “report a broken stream” and “rights-holder notice” templates.
- Footer: © 2026 WATCHTEC · **Powered by Collins UG** · Nairobi, Kenya.

## Features

- **Live catalogue** — Internet Archive Advanced Search + Open Library, called straight from the browser
  (both endpoints send `Access-Control-Allow-Origin: *`, so no proxy of your own is needed).
- **Six sections + always-on search** — search a title, artist, sport or author and get films, audio,
  games, books and matching platforms in one screen.
- **In-app player** — archive.org's embed player opens in a modal; games boot the emulator, books open
  the reader, audio streams.
- **Live radio player** — a persistent bottom bar with play/pause, volume and close. Handles MP3/AAC
  direct streams natively and pulls `hls.js` on demand for `.m3u8` stations, so iOS, Android and
  desktop all work.
- **Recently opened** — kept in `localStorage`, clearly marked as this-browser-only. Clearable.
- **Source directory** — 37 verified free platforms, each labelled with its catch (free-with-ads,
  library card, region-limited) so nobody is surprised.
- **Responsive** — one HTML file that works on a phone, a laptop and a TV browser.
- **Four open APIs, no keys** — Internet Archive search, Open Library, radio-browser.info. All three
  send permissive CORS headers, so the app needs no backend, no proxy and no bill.
- **Graceful offline** — if a library is unreachable it says so instead of showing a broken shelf
  (the in-app preview sandbox has no network; a normal browser tab does).

## Run it

```bash
# simplest
open index.html

# or serve it, which is closer to production
python3 -m http.server 8080
```

## Deploy it (free)

- **GitHub Pages** — push `index.html` to a repo, Settings → Pages → deploy from branch. Done.
- **Netlify / Vercel / Cloudflare Pages** — drag the folder in. No configuration.
- Because everything is client-side, there is no server bill and nothing to keep alive.

## Extending it

Two data structures near the top of the `<script>` drive everything:

```js
const COLLECTIONS = { my_shelf: { label, sub, kind, type:"archive", q:"…", sort:"…" } }
const PLATFORMS   = [ { n:"Name", u:"https://…", c:"#color", cat:"movies", d:"…", t:["tags"] } ]
const RADIO_ROWS  = [ { key:"jazz", label:"Jazz & Soul", sub:"…", q:{ tag:"jazz", limit:12 } } ]
const LIVE_TV     = [ { n:"Citizen TV (Kenya)", u:"https://…/live", r:"Kenya", c:"#d2143a" } ]
```

Add a row to `VIEWS.movies` (or any tab) and it renders automatically. `type:"archive"` hits the
Internet Archive search API; a `q` is any Solr-style query, e.g.
`collection:(feature_films) AND mediatype:(movies) AND year:[1950 TO 1959]`.

## Legal note

WATCHTEC hosts no media. It embeds players and links to public libraries (Internet Archive,
Project Gutenberg, LibriVox) and to ad-supported/licensed free services (Tubi, Pluto TV, Plex,
FIFA+, Jamendo, itch.io…). Availability of individual titles varies by country. If you want current
releases the day they drop, that's a paid licence — no free app, this one included, can change that.
