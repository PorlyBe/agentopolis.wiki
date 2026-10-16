# Outside and city features

These three features dress up the sky and the skyline around the tower: the other repos your sessions work in stand
as distant towers, a blimp tows the day's Gazette headline across the sky, and a billboard on the roof shows live
crypto prices. They live under ⚙ Settings → Features → **Outside & city** (see [Settings](Settings)), and each one has
a `?demo=` that plays it with invented data (see [Demos](Demos)). The price billboard is the only feature in
Agentopolis that calls a non-GitHub service on its own behalf; switching it off stops that call entirely.

| Feature | What it shows | Demo |
|---|---|---|
| [🏙 Skyline towers](#-skyline-towers) | Other repos your live sessions work in, as distant towers with a lit window per session | `?demo=skylinetowers` |
| [🎈 Blimp](#-blimp) | An airship towing a banner with today's Gazette headline | `?demo=blimp` |
| [📈 Price billboard](#-price-billboard) | A lit roof billboard cycling through the top ten coins by market cap | `?demo=pricebillboard` |

---

## 🏙 Skyline towers

![Skyline towers: distant towers with repo signs on their roofs, behind the street](images/skyline-towers.png)

**What you see.** Behind the street, between the street buildings and the far skyline, up to **six** dim towers stand
in for the *other* git repos your live sessions are working in (the repo the street belongs to is left out). Each has a
rooftop sign with the repo's name, for example `recipe-box` or `trail-map`, and **one lit window per session** working
there. A window blinks while its session is busy (running a tool, thinking, delegating or building) and stays steadily
lit otherwise. The towers move with a little parallax as you pan, and at night their lit windows shine through the
dark, unless something nearer stands in front.

Each tower's width and height come from a hash of the repo name, so a repo always gets the same tower; it grows by
10 px per session in it. Some towers get a roof box or an antenna with a blinking red light. Colours follow the skin
(classic, cyberpunk, synthwave, space station, underwater, steampunk and candy have their own; the others use
classic's). When the sign is too small to read at your zoom it shows a blur of letters instead of the name.

**What triggers it.** A live session (one whose Claude Code process is still running) with a working directory. The
server groups live sessions by repo and keeps the six with the most sessions.

**Interaction.**
- **Hover** a tower (or its sign) for the full repo name and every session in it, with its state. The window nearest
  the pointer is shown in bold.
- **Click** to open that session in its terminal, or the first session in the tower if you didn't click a window.

**Demo.** `?demo=skylinetowers` invents six repos (`acme/recipe-box`, `acme/pixel-quest`, `acme/garden-planner`,
`acme/photo-gallery`, `acme/trail-map`, `acme/blog`) and spreads the sessions over them. It doesn't move the
camera; zoom out or pan left to see them.

**Network and commands.** No network calls and no GitHub calls. For each live session's working directory the server
runs `git remote get-url origin` once (falling back to the repo folder's name from `git rev-parse --git-common-dir`
when there is no remote) and caches the answer. Switching the feature off stops the snapshot work and the drawing; a
lookup already cached stays cached until the server restarts.

---

## 🎈 Blimp

![The Gazette blimp towing today's headline](images/blimp.png)

**What you see.** An airship drifts across the sky above the street, behind the tower and in front of the far skyline,
towing a banner with today's [Gazette](Features-Always-On#-gazette) headline (`KICKER: Title`, for example
`MERGE DAY: 8 PRs land on main`). A headline too long for the banner scrolls. The blimp flies at about 60% of the
tower's height and bobs a few pixels.

It moves at 6 world px per second and turns around at the edge of town, or on its own every **3 to 6 minutes**. A turn
takes 3.2 s and the envelope visibly swings round. The tail fins, livery stripes, gondola windows and propeller are
animated; at night the nav lights blink red and green, a white tail strobe flashes and the banner is lit. The
steampunk skin flies a brass dirigible instead of the white one. The tower hides the blimp whenever it passes behind.

**What triggers it.** It is always flying while the feature is on. With no Gazette printed yet the banner reads
"THE AGENTOPOLIS GAZETTE — read all about it".

**Interaction.**
- **Hover** for the headline.
- **Click** to open the Gazette broadsheet; if there is no paper yet you get a toast with the headline instead.

**Demo.** `?demo=blimp` invents an `EXTRA` headline if none is printed, starts the blimp near the tower heading left,
turns it every 25 s, and flies the camera to it (unless the URL has `?towerzoom=`).

**Network.** None. The headline comes from the snapshot's `gazette`, which the server already builds from data it has
(see [How it works](How-It-Works)). Switching the blimp off only stops the drawing.

---

## 📈 Price billboard

![The price billboard on the roof terrace](images/price-billboard.png)

**What you see.** A billboard on tall legs on the tower's own roof, above the terrace, headed **TOP 10 CRYPTO · LIVE**.
It shows one coin at a time: its symbol in the coin's colour, rank and name, the price in USD, a ▲ or ▼ with the
24-hour change (green up, red down, grey flat) and a sparkline of the last day. It flips to the next coin every **6 s**
with a short slide, and a row of dots along the bottom shows where it is in the list. Two lamps on arms light the board
at night and the screen glows green.

**What triggers it.** Data from the server, refreshed at most **once a minute**. If the last good reading is older than
**10 minutes** the board counts as offline: the screen shows "— offline", dims, and a red light blinks.

**Interaction.** **Hover** for all ten coins at once, with price, change and the time of the reading (or, when offline,
the time of the last price).

**Demo.** `?demo=pricebillboard` invents ten coins with gently moving prices and sparklines. It doesn't move the
camera; the billboard is on the roof, so try `?demo=pricebillboard&towerzoom=4.5&towerat=11&towerx=110`
(the roof's floor index depends on how many sessions are on screen).

**Network.** One plain `GET` to the public CoinGecko `/coins/markets` endpoint (top ten by market cap, USD, with
sparklines): no key, no cookies, nothing about you. It is made only while a page is polling and at most once a minute,
with an 8 s timeout. **Switching the billboard off stops the call entirely**: the server skips the feature's snapshot
step whenever the tower feature is off. The [Privacy and Security](Privacy-and-Security) page lists every outbound
request.

**Notes.** The prices are for fun; they're cached for a minute and can lag the market.
