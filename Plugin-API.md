# Plugin API

Almost everything you see in Agentopolis is a plugin. This page is the reference for the three plugin surfaces: **tower
plugins** that draw in the building (`app/tower/features/*.js`), **page features** that add DOM around it
(`app/features/*.js`), and **server features** that add data to the snapshot (`server/features/*.mjs`). For a
step-by-step walk-through, start with [Writing a feature](Writing-a-Feature); for how the pieces connect, see
[How it works](How-It-Works). The comment at the top of `app/tower/tower.js` is the canonical reference for the tower
API, and this page follows it.

```
~/.claude (read-only) ─▶ server.mjs ─▶ server/features/*.mjs ─▶ /api/state ─▶ app/core.js ─▶ app/tower/tower.js ─▶ app/tower/features/*.js
                         builds one snapshot   add data to it      polled 1.5 s   page features   draws the tower     draw on it
```

| Surface | Where | Entry point | Registered in |
|---|---|---|---|
| Tower plugin | `app/tower/features/<name>.js` | `export default function init(api, tower)` | `FEATURES` in `app/tower/registry.js` |
| Page feature | `app/features/<name>.js` | `export default function init(api)` | the `start([...])` list in `app/main.js` |
| Server feature | `server/features/<name>.mjs` | `export default { session, agent, snapshot, routes, serves, after }` | loaded automatically (every `*.mjs` in the folder) |

---

## The page API (`app/core.js`)

`app/core.js` is the app shell: it loads the sprites, polls `/api/state` every 1.5 s, and starts each feature in order
with the same `api` object. Page features in `app/features/` only talk through it; the tower is itself started as the
last page feature and adds `api.tower`.

| Member | What it is |
|---|---|
| `api.sessions` | The sessions of the latest snapshot. |
| `api.owner` | Your name (`snap.owner`, from `--name` or ⚙ Settings). Never hard-code one. |
| `api.settings` | `GET /api/settings` as it was at startup: `{ effective, saved, defaults, options }`. `effective.disabled` lists the switched-off features. |
| `api.params` | The page's query **and** hash parameters together (`?demo=x` and `#demo=x` both count), read fresh on each call. |
| `api.demo(...names)` | `true` if any of these `?demo=` names is on, e.g. `api.demo('waitingline', 'waitline')`. |
| `api.toast(msg, ms = 2500)` | A toast. Toasts queue, so one feature's message never wipes another's; they're muted during a replay. |
| `api.openLink(url)` | Opens a GitHub link in your default browser via the server's `/api/open` (which accepts only `https://github.com/` URLs). |
| `api.refresh()` | Poll now (e.g. after a setting changed). |
| `api.live`, `api.lastSnapshot` | Whether live data is showing (false during a replay), and the latest live snapshot. |
| `api.pauseLive()`, `api.resumeLive()`, `api.feed(data)` | Replay control: stop polling, push snapshots of the same shape yourself, go back to live. |
| `api.on('sync', fn)` | After each poll (or replayed snapshot), in feature order; earlier features may adjust the snapshot before later ones see it. |
| `api.on('live', fn)` | Replay paused (`false`) or resumed (`true`) live data. |
| `api.reserveBottom` | Pixels at the bottom of the view that the room should keep clear (the replay bar). |
| `api.header`, `api.hud`, `api.view` | The header element, the HUD element, and the on-screen canvas. |
| Helpers | `api.esc` (HTML-escape), `api.hash` (a stable 32-bit hash), `api.lookOf(id)` (a character look), `api.toolLabel(tool)` (`'⌘ shell'`, `'✎ editing'`…), `api.ago(ms)`, `api.COLORS` (state colours), `api.img`, `api.load`, `api.charSheet(palette, hue)`. |

Polling: `poll()` fetches `/api/state` with `cache: 'no-store'`, calls `sync`, and schedules itself again 1.5 s later
(at once if `api.refresh()` was called mid-poll). The header shows `live` or `server offline`.

Features also hang small handles on `api` for each other, for example `api.gazette.open(paper)`,
`api.soundscape` (`{ level(), ctx, out, duck }`), `api.theme` (the current skin), `api.openPanel(session, agentId)`,
`api.daylight` and `api.wear` (a list of painters that draw on characters). Check that a handle exists before using it
(`api.gazette?.open(...)`): the feature that provides it may be switched off.

---

## The tower API (`api.tower`)

A tower plugin is `export default function init(api, tower)`, where `tower === api.tower`. It registers hooks with
`tower.on(name, fn)`. A hook that throws is logged once per distinct message and skipped, so one bug never stops the
frame.

### Coordinates

World pixels. `x = 0` is the tower's left outer wall; the interior runs `tower.interior.x0..x1` (8..488). The street
door is in that left wall and the street furniture stands left of it (`x < 0`). The elevator shafts are right of the
tower: the main car's, then the express car's. `y = 0` is street level and the lobby floor; **up is negative**. A
floor's people stand on `f.y`; `f.top` is its ceiling. Rects are `{ x, y, w, h }` with `y` their top.

Everything moves when sessions come and go: **read geometry every frame (or on `layout`), never cache it.**

### Hooks

| Hook | Signature | When |
|---|---|---|
| `snapshot` | `(data)` | Before the tower reads a snapshot. Edit it in place: this is where demos fake data. |
| `sync` | `(snapshot)` | After the tower took the snapshot (floors and people already updated). |
| `layout` | `(floors)` | The floor plan changed (a session came or went, desks grew). |
| `step` | `(dt, now)` | Every frame while the tower is shown, after people moved. `dt` in seconds, `now = performance.now()`. |
| `items` | `(out, now, ctx)` | Push `{ z, draw(c, now) }` to draw in world pixels. `c` is pre-transformed and save/restore is done for you. `ctx = { now, view: { x0, y0, x1, y1 }, sun: { n, hour, gloom, kind, … } }`, where `sun.n` is night from 0 to 1. |
| `glow` | `(c, now, n, ctx)` | The night pass: `c` is in `'lighter'` mode; draw lamp and LED glows, scaled by `n` yourself. |
| `post` | `(c, now, ctx)` | After the whole world (sky, weather), untinted, before scaling to the screen. |
| `overlay` | `(c, now, ctx)` | Screen space (CSS px), after the built-in labels. Put text here so it stays sharp at every zoom. |
| `click`, `dblclick` | `(w, person, m)` | `w` = world point, `person` = the hit person or `null`, `m = { sx, sy, cx, cy }`. Runs before the built-in click; **return `true` to consume it.** |
| `hover` | `(w, person, m)` | Return an HTML string (a tooltip) or `true` (pointer only) to claim the hover; nothing to pass it on. |
| `leaving` | `(person, done)` | A finished subagent is about to walk out. Return `true` to hold it, steer it with `sendTo`, then call `done()` (it then walks out; automatically after 60 s). |
| `mode` | `(active)` | Once, with `true`, after every feature has started (the tower is now on screen). |
| `plaque` | `(c, f, b)` | A session floor's plaque text is being painted (screen space). `b = { x, y, w, h, fs, k, right }`: paint at its right end, right-aligned to `b.right`, and return the px you used (the name gets the rest). |

`hover`, `click`, `dblclick` and `leaving` are asked in feature order and stop at the first hook that returns
something truthy; the others run every registered hook.

### Z bands (`tower.Z`)

Items draw back to front by `z`:

| Band | Constant | What goes there |
|---|---|---|
| `z < 0` | `Z.BEHIND` (-100) | Behind the tower: after the skyline and the street, under the building. |
| `0..99` | `Z.WALL` (10), `Z.FLOOR` (50) | On the back wall or the floor, in front of the furniture layer, behind people. |
| `100..199` | `Z.SEATED` (120, you at 125), `Z.STAND` (130), `Z.WALK` (140), `Z.RIDE` (150) | Among people. |
| `200..299` | `Z.FRONT` (200) | In front of the front furniture (reception, tables, the CEO desk). |
| `300..399` | `Z.OUTSIDE` (300) | Outdoors in front (street traffic), after the city's live layer. |
| `400+` | `Z.TOP` (400) | After the weather, never tinted (fireworks, confetti). |

Everything below `Z.TOP` is dimmed by the night tint; relight it in `glow`.

### Geometry

| Member | Returns |
|---|---|
| `tower.floors` | `[{ id, kind, sessionId, session, n, y, top, x0, x1, hue, desks, open? }]`, bottom to top. `kind` is `'server' \| 'post' \| 'lobby' \| 'cafe' \| 'session' \| 'meeting' \| 'ceo' \| 'roof'`. |
| `tower.floor(id)`, `tower.floorOf(sessionId)` | One floor (shared floors have ids like `'lobby'`, `'cafe'`, `'meeting'`, `'ceo'`). |
| `tower.desk(sessionId)` | The session floor's desk geometry (`deskGeo()` in `building.js`): `{ floor, seat, chair, desk, monitor, top (desk-top slot), floorSlot, wall (task board), banner (workflow bunting strip), agents: [{ k, seat, chair, desk, monitor, top }] }`. |
| `tower.plaque(floor)` | The floor's name plaque, set into the slab under it (`y = f.y`, left end `x = 0`, front layer: draw on it at `Z.FRONT`). |
| `tower.ceo` / `tower.slots` | The CEO office (`ceoSlots()` in `building.js`): `{ floor, seat, window, fame, trophies, desk, inbox, gazette, phone, note }`. |
| `tower.lobby` | `{ floor, door, inside, outside, mailbox, newsBox, awning, wall, reception }` |
| `tower.cafe` | `{ floor, spots, cafe: { x0, x1 }, lounge: { x0, x1 }, counter, menu, table, tv }` |
| `tower.meeting` | `{ floor, seats, board, whiteboard, screen, table }` |
| `tower.roof` | `{ floor, deck, x0, x1, spots }` |
| `tower.facade` | `{ ticker (inside the lobby, over reception), wall }` |
| `tower.street` | `{ sidewalk, road, curb, ground, door, outside, buildings, extent }`; `buildings` are the engineers' buildings (`{ e, x0, w, h, floors, fire }`). |
| `tower.spots` | Break spots: `{ id, floor, x, face, pose, anim, activity }`. |
| `tower.interior`, `tower.bounds` | `{ x0, x1 }`, and the tower's overall bounds. |

The lobby, café, meeting, roof and facade members come from `geometry(floors)` in `building.js`, which the tower
recomputes on every reflow; `building.js` also exports constants such as `IX` (the interior's left edge), `BW`
(the building width) and `SHAFT`. `tower.city.backdrop` is a list of painters `(c, view, now, n)` drawn between the far
skyline and the street, and `tower.city.buildingAt(x, y)` hit-tests the street buildings.

### People

| Member | What it does |
|---|---|
| `tower.people` | Person views: `{ id, key, kind 'session'\|'agent', session, x, y, floor (null while riding), seated, atDesk, walking, dir, face, state, activity, leaving, steered, onBreak, riding, look, data, slot }`. |
| `tower.person(id)` | One person view, or `null`. |
| `tower.sendTo(id, floorId, x, opts)` | Walk someone somewhere, riding the elevator if needed. `opts`: `face 'left'\|'right'\|'up'\|'down'`, `pose 'stand'\|'sit'`, `anim 'type'\|'read'`, `activity`, `then(p)`, `exit` (keep walking if their session leaves the crowd meanwhile). It takes them off breaks; they stay until `tower.release(id)` sends them home (or out). Returns falsy if it couldn't. |
| `tower.release(id)` | Send a steered person back. |
| `tower.liftLoad(floorId)` | Riders in the main car plus people queued for a lift on that floor. When steering several people, send them **a few at a time while it is high (> 3)** so the car isn't swamped. |
| `tower.spawn({ id?, look? \| draw(c, p, now)?, from 'door'\|'street' \| floor + x, z? })` | Add your own walker (an **npc**): `{ x, y, floor, walking, dir, gone, go(floor, x, opts), pose(opts), leave(then), remove() }`. It uses the same elevator and walking, but isn't in `tower.people` and isn't hit by the built-in click (hit-test it yourself). `look` defaults to `api.lookOf(id)`. |
| `tower.car`, `tower.xcar` | The main and express elevator cars' state. |

### Camera and helpers

| Member | What it does |
|---|---|
| `tower.flyTo(floorId \| { x, y }, zoom?)` | An eased flight. |
| `tower.follow(personId \| null, zoom?)`, `tower.following` | Follow someone, or stop. |
| `tower.fit()`, `tower.fitZoom()`, `tower.zoom`, `tower.cam` | Fit the tower, its fit zoom, the current zoom and the raw camera `{ cx, cy, zoom, auto }`. |
| `tower.worldToScreen(x, y)`, `tower.screenToWorld(sx, sy)` | Convert points (`{ x, y }`). |
| `tower.canvas`, `tower.world` | The on-screen canvas, and the unscaled world canvas of the last frame. |
| `tower.font(px, weight)`, `tower.fitText(t, maxPx, font)`, `tower.MONO` | Overlay text helpers. |
| `tower.bubble(sx, sy, text, color, fs?)`, `tower.tip(html)` | A speech bubble, and the tooltip. |
| `tower.focusSession(session)` | Open the session in its terminal (toasts if it isn't running). |
| `tower.snapshot`, `tower.active` | The current snapshot, and whether the tower is on screen. |

### Floors coming and going

- `tower.setOpen(floorId, k)` squeezes a floor to `k` (0..1) of its height (`f.open = k`; the floors above slide with
  it); `null` restores it.
- `tower.hide(sessionId, on)` drops a floor from the plan.
- `tower.vacate(sessionId, on)` takes its people out of the crowd; people steered with `sendTo` keep walking until
  released, then leave.

### Drawing helpers (`app/tower/draw.js`)

`R(c, col, x, y, w = 1, h = 1)` fills a whole-pixel rect, `inR(w, r, pad)` tests a point in a rect, `rnd(k)` is a
deterministic 0..1 noise, plus `easeInOut`, `textW` and `pixText` for pixel-font text.

### Registration and switching off

`app/tower/registry.js` imports every feature and lists it in `FEATURES` (start order matters: earlier features'
`snapshot` and `sync` run first). At startup, `startFeatures()` skips every name in `api.settings.effective.disabled`;
a switched-off feature comes back on a reload. Only names in `FEATURE_GROUPS` in `app/options.js` can be switched off;
anything missing there always runs (see [Always on](Features-Always-On)).

---

## Example: a tower plugin

`app/tower/features/_example.js` uses the common hooks once each. It puts a sticky note with the transcript's tool-call
count on every session floor's back wall. It is not registered, so it never runs; `npm run new-feature` copies it.

```js
import { IX } from '../building.js'
import { R } from '../draw.js'

const NAME = 'example'   // session.ext[NAME] comes from server/features/<NAME>.mjs (the file name is the key)
const DEMO = 'example'   // ?demo=<DEMO> plays this feature with invented data
const NOTE = { dx: 214, w: 14, h: 12 }   // where on the floor: x is IX + dx, pick a free spot

export default function init(api, tower) {
  const { Z, font } = tower
  const params = api.params
  const demo = api.demo(DEMO)
  const notes = new Map()   // session id -> { calls, title, bump }
  let flown = false

  // snapshot: a demo edits the data in place here, so the rest of the feature can't tell invented data from real data
  tower.on('snapshot', snap => {
    if (!demo) return
    for (const [i, s] of snap.sessions.entries()) {
      s.ext ??= {}
      s.ext[NAME] = { calls: 40 + i * 17 + Math.floor(Date.now() / 4000) % 9 }
    }
  })

  // sync: keep what you draw from in your own state, keyed by session id; drop sessions that left
  tower.on('sync', snap => {
    const live = new Set()
    for (const s of snap.sessions) {
      const ext = s.ext?.[NAME]; if (!ext) continue
      live.add(s.id)
      const prev = notes.get(s.id)
      notes.set(s.id, { calls: ext.calls, title: s.title, session: s, bump: prev && prev.calls !== ext.calls ? performance.now() : prev?.bump || 0 })
    }
    for (const id of notes.keys()) if (!live.has(id)) notes.delete(id)
    // a demo flies the camera to its feature once (?towerzoom= means someone chose a view)
    if (demo && !flown && notes.size && !params.get('towerzoom')) {
      flown = true
      setTimeout(() => { const r = rectOf(notes.keys().next().value); if (r) tower.flyTo({ x: r.x, y: r.y + 20 }, 6) }, 600)
    }
  })

  // geometry, read fresh every time it is needed
  const rectOf = id => { const f = tower.floorOf(id); return f && { x: IX + NOTE.dx, y: f.top + 10, w: NOTE.w, h: NOTE.h } }
  const inR = (w, r) => r && w.x >= r.x && w.x <= r.x + r.w && w.y >= r.y && w.y <= r.y + r.h

  // items: world pixels; Z.WALL sits on the back wall behind people
  tower.on('items', (out, now) => {
    for (const [id, n] of notes) {
      const r = rectOf(id); if (!r) continue
      const lift = now - n.bump < 400 ? 1 : 0   // a small hop when the number changes
      out.push({ z: Z.WALL, draw: c => {
        R(c, 'rgba(0,0,0,.18)', r.x + 1, r.y + 1 - lift, r.w, r.h)
        R(c, '#f7e27a', r.x, r.y - lift, r.w, r.h); R(c, '#e8cf5a', r.x, r.y - lift, r.w, 2)
      } })
    }
  })

  // glow: the night pass, scale by n
  tower.on('glow', (c, now, n) => {
    if (n < 0.05) return
    for (const id of notes.keys()) { const r = rectOf(id); if (r) R(c, `rgba(255,230,140,${0.25 * n})`, r.x - 2, r.y - 2, r.w + 4, r.h + 4) }
  })

  // overlay: screen space, so text stays sharp at every zoom
  tower.on('overlay', c => {
    if (tower.zoom < 3) return
    c.textAlign = 'center'; c.textBaseline = 'middle'; c.font = font(Math.round(tower.zoom * 3.2), 700); c.fillStyle = '#4a3a10'
    for (const [id, n] of notes) { const r = rectOf(id); if (!r) continue; const s = tower.worldToScreen(r.x + r.w / 2, r.y + r.h / 2 + 1); c.fillText(String(n.calls), s.x, s.y) }
    c.textAlign = 'left'
  })

  // hover: an HTML string (escape data with api.esc), true for a pointer only, or nothing
  tower.on('hover', w => {
    for (const [id, n] of notes) if (inR(w, rectOf(id))) return `<div class="t">${api.esc(n.title)}</div><div class="m">${n.calls} tool calls in the transcript</div>`
  })

  // click: return true to consume it
  tower.on('click', w => {
    for (const [id, n] of notes) if (inR(w, rectOf(id))) { tower.focusSession(n.session); return true }
    return false
  })
}
```

(Slightly trimmed from the file; the original also draws ruled lines on the note.)

---

## Server features (`server/features/*.mjs`)

Every `*.mjs` in `server/features/` is loaded at startup (a file ending in `.mjs.example` is not). Its default export
may have any of these, all optional:

| Key | What it does |
|---|---|
| `session(ctx)` | Return plain JSON; it lands on the client as `session.ext['<file name>']`. |
| `agent(ctx)` | The same for each subagent: `agent.ext['<file name>']`. |
| `snapshot(snap)` | Edit the whole snapshot after it is built (a cross-session total, a feed, a top-level key such as `snap.priceBillboard`). |
| `after: ['other', …]` | Run this `snapshot()` after those features' (the default order is alphabetical). |
| `serves: ['tower-feature', …]` | Skip `snapshot()` while **all** of those tower features are switched off in the settings. Use it whenever the snapshot step does real work, and always when it makes a network call. |
| `routes: { '/api/<name>/…': (req, res, url) => void }` | HTTP routes, matched by path prefix. |

`ctx` is `{ kind ('session' \| 'agent'), id, file, stat, entries (the parsed tail of the transcript, one object per JSONL line), sessionDir, meta?, workflow?, now }`.

**Results are cached until the transcript changes**, so leave anything time-based to the client. `serves` affects only
`snapshot()`; `session()` and `agent()` results are cheap and cached either way.

A session in the snapshot carries `id, title, cwd, branch, worktree, running, endedAt, lastActivity, state, tool,
detail, agents, ext`; an agent carries `id, type, description, phase, workflow, workflowRun, state, tool, detail,
lastActivity, ext`. States are `tool`, `thinking`, `waiting`, `done`, `delegating`, `building`, `attention` and `idle`.

**Rules.** Read `~/.claude`, never write under it. No network calls unless the README's Privacy section says so.
None of this runs under `--demo`: add matching invented data to `server/demo.mjs` so the demo shows your feature.

### Example: a server feature

`server/features/_example.mjs.example`, which feeds the sticky notes above:

```js
const NAME = 'example'   // the file name: session.ext[NAME] on the client

// ctx.entries: the parsed tail of the transcript, one object per JSONL line
function session(ctx) {
  let calls = 0
  for (const e of ctx.entries) {
    const content = e.message?.content
    if (Array.isArray(content)) for (const b of content) if (b?.type === 'tool_use') calls++
  }
  return { calls }
}

function snapshot(snap) {
  snap[NAME] = { calls: snap.sessions.reduce((n, s) => n + (s.ext?.[NAME]?.calls || 0), 0) }
}

const routes = {
  [`/api/${NAME}`]: (req, res) => {
    res.writeHead(200, { 'content-type': 'application/json' })
    res.end(JSON.stringify({ ok: true }))
  },
}

export default { session, snapshot, routes }
```

A feature that only serves one tower feature declares it, for example the price billboard's
`export default { serves: ['price-billboard'], snapshot }`, so switching the billboard off stops its request entirely.

### Helpers in `server/lib/`

| Module | Exports |
|---|---|
| `exec.mjs` | `run(cmd, args, opts)` → `{ err, out, stderr }` (no shell); `git(cwd, args, opts)` → stdout or `null`; `gh(args, opts, onDown)` → parsed JSON or `null`, calling `onDown()` when `gh` is missing or signed out; `rootOf(cwd)` (the main checkout of a worktree's repo); `mainRoot(sessions)` (the checkout most running sessions work in). Read-only commands only. |
| `tail.mjs` | Incremental JSONL reading: `tailState(start, extra)` (a per-file reader state), `readSync(s, file, size, onLine)` / `readAsync(…)` (only the lines appended since the last read), `tsOf(line, last)` (a line's timestamp), `seekSince(fh, size, since)` (bisect to a time), `own(str)` (copy a string you keep long-term so it doesn't pin its line), `CHUNK`. |
| `transcripts.mjs` | `PROJECTS` (the projects folder), `midnight(t)`, `filesOf(id)` and `transcriptsOf(id)` (the transcripts the server already listed and stat'ed for a session and its agents this snapshot), `watched()` (is a page polling? background timers skip their work when not), `sweep(map)` (drop states for transcripts that are gone). |
| `history.mjs` | Whole-transcript readers for the sessions on screen: `subscribe({ files, main, open, line })`, `want(t)` (queue a read; true once the first read is done), `progress(files)`. Each file is read once from byte 0, then only appended bytes, asynchronously. |
| `crawler.mjs` | One shared asynchronous crawl of recent transcripts: `week` (every transcript of sessions touched in the last 7 days, from byte 0) and `today` (since local midnight, entered by bisection). Each group has `subscribe({ files, open(entry, stat, ctx), line(state, line, ctx), after?, onDay? })` and `poke(now)`; `listed()` is the latest listing. Crawls run only when a snapshot pokes them, so nothing is read while no page is open. |

---

## Page features (`app/features/*.js`)

A page feature is `export default function init(api)` (it may be `async`). It adds DOM around the tower (a toolbar
button, a card, a dialog) and listens with `api.on('sync', …)`. Add it to the `start([...])` list in `app/main.js`;
order matters, because `sync` runs in that order and an earlier feature can adjust the snapshot (`notify` marks a
session as needing you for `?demo=attention` before the tower reads it). Page features have no on/off switch; see
[Always on](Features-Always-On) for the ones that ship.
