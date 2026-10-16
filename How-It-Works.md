# How It Works

Agentopolis is two plain JavaScript programs with no dependencies and no build step: a Node server that turns
Claude Code's transcripts into a JSON snapshot, and a page that polls that snapshot and draws the tower on a canvas.

```
  ~/.claude/sessions/<pid>.json ─┐
  ~/.claude/projects/**/*.jsonl ─┤                       GET /api/state
  git, gh, orca (read-only)     ─┼──▶ server.mjs ─────── every 1.5 s ──────▶ app/core.js
  Open-Meteo, CoinGecko         ─┘    │                                         │  sync hook
                                      ├─ server/lib/      shared readers        ├─ app/features/*.js   the page around it
                                      ├─ server/features/ session · agent ·     │   (header, side panel, replay, settings…)
                                      │                   snapshot hooks,       └─ app/tower/tower.js  the canvas
                                      │                   routes                     ├─ registry.js → app/tower/features/*.js
                                      └─ server/demo.mjs  (--demo only)              ├─ building.js · people.js · city.js
                                                                                     └─ camera · render · overlay · input
```

## The server

`server.mjs` is a single `node:http` server bound to `127.0.0.1`. Each call to `GET /api/state` builds a fresh
snapshot. Everything slow is cached or happens in the background, so a snapshot costs very little.

### The snapshot pipeline

1. **Which sessions are alive.** Claude Code writes `~/.claude/sessions/<pid>.json` for each running process. The
   server reads those and checks each process still exists (`process.kill(pid, 0)`). Only sessions running now, or
   seen running by this server in the last 20 seconds (so the tower can show them moving out), are looked at.
2. **Find the transcripts.** A session's transcript is `~/.claude/projects/<project>/<session-id>.jsonl`. The server
   first looks in the project folder named after the session's working directory, and otherwise in an index that
   re-lists only the project folders whose modification time changed.
3. **Skip what's off screen.** A session untouched for longer than the inactive window (`--window-min`, 30 minutes by
   default) is skipped, counting its subagents' activity too.
4. **Collect the subagents.** Each session's folder has `subagents/agent-*.jsonl` and
   `subagents/workflows/<run>/agent-*.jsonl`, with a `.meta.json` beside each (type, description, workflow phase).
   A finished subagent stays 45 seconds so it can walk out; one silent for 10 minutes is dropped.
5. **Parse the tail.** For each transcript the server reads only the last 256 KB (up to 4 MB if that holds too
   few lines) and works out the title, working directory, branch, and the **state** from the last message: `tool`
   (with the tool name and a short detail), `thinking`, or `waiting` (the turn ended). The result is cached by the
   file's modification time and size, so an unchanged transcript costs nothing.
6. **Adjust the state.** A session with busy subagents becomes `delegating`; one quiet for 5 minutes becomes `idle`.
   Features can set more: `needs-you` sets `attention` for a pending permission prompt or question, and
   `server-room` sets `building` while a background job runs.
7. **Run the features' hooks** (below) and send the result.

The snapshot carries `now`, `owner`, `theme`, `avatar`, `customThemes`, `floorRules`, `sessions` (each with its
`agents`), `update`, and whatever the features add: `street`, `weather`, `gazette`, `priceBillboard`, `serverRoom` and
so on. Each session and agent also has an `ext` object holding its per-feature data.

With `--demo`, none of this runs: `server/demo.mjs` generates a deterministic, made-up snapshot from the clock, and no
feature, file read, command or network call is loaded.

### `server/features/`: server hooks

Every `.mjs` file in `server/features/` is loaded at start, in alphabetical order, and can export any of:

| Export | When it runs | What it returns |
|---|---|---|
| `session(ctx)` | When a session's transcript changed | Plain JSON, stored as `session.ext[<file name>]`. |
| `agent(ctx)` | When a subagent's transcript changed | Plain JSON, stored as `agent.ext[<file name>]`. |
| `snapshot(snap)` | Once per snapshot, after it's built | Nothing; it edits the snapshot, e.g. adds `snap.street`. |
| `after: ['other']` | | Run this `snapshot()` after those features' (otherwise alphabetical). |
| `serves: ['tower-feature']` | | Skip `snapshot()` while all of those tower features are switched off. |
| `routes: { '/api/<name>/': handler }` | On a request whose path starts with that prefix | The handler answers it. |

`ctx` holds the transcript's file, its `stat`, its parsed tail (`entries`), the session folder, the agent's metadata
and the time. Because `session()` and `agent()` results are cached until the transcript changes, anything
time-based belongs on the client. A hook that throws is logged and skipped; it never takes the server down.

Anything slow (GitHub, the weather, prices, Orca) runs on its own timer in the background, and the `snapshot()` hook
only attaches the latest cached result.

### `server/lib/`: shared helpers

| File | What it does |
|---|---|
| `transcripts.mjs` | Where transcripts live, and the per-snapshot index of each on-screen session's files (`filesOf`, `transcriptsOf`), so features never re-list or re-stat them. `watched()` says whether a page is polling, so background work can pause while nobody looks. |
| `tail.mjs` | Incremental JSONL reading: each caller keeps an offset per file and gets only the lines appended since. Also finds the first line after a given time by bisection. |
| `history.mjs` | Whole-transcript readers for the sessions on screen (task boards, desk props, PR celebrations): each file is read once from the start, then only its new bytes, asynchronously and one file at a time. |
| `crawler.mjs` | One shared crawl of recent transcripts for features that need more than what's on screen: a **week** group (every transcript of sessions touched in the last 7 days) and a **today** group (everything since local midnight). Runs only while a page is asking. |
| `exec.mjs` | The one wrapper for `git` and `gh`: no shell, a timeout, parsed JSON, and a callback when `gh` is missing or signed out. |

### The API

| Route | Method | What it does |
|---|---|---|
| `/api/state` | GET | The snapshot. |
| `/api/settings` | GET | Effective, saved and default settings, plus the options the panel offers. |
| `/api/settings` | POST | Saves a partial update (same-origin only); `null` for a key removes the saved value. |
| `/api/focus` | POST | Switches Orca to a session's terminal (same-origin only). |
| `/api/open` | POST | Opens an `https://github.com/` link in your default browser (same-origin only). |
| `/api/update/check` | POST | Runs the update check now (same-origin only, once a minute). |
| `/api/side-panel/…` | GET | The recent stream of one session or subagent transcript, for the side panel. |
| `/api/replay/?hours=<n>` | GET | A compact timeline of every session and agent over the last hours, for replay. |
| `/api/photo-booth/save` | POST | Saves a PNG or GIF to `~/Downloads` (same-origin only). |
| `/`, `/app/*.js`, `/assets/*` | GET | The page, its modules and its sprites. |

Every request must name `127.0.0.1` or `localhost` as its host. In the demo every API route except `/api/state` and
`/api/settings` answers 404. More on this in [Privacy and Security](Privacy-and-Security).

## The page

`index.html` holds the header, the toolbar column and the help popover, and loads `app/main.js`, which starts the
page features in order and the tower last.

`app/core.js` is the shell. It loads the sprites, fetches `/api/settings` once, then polls `/api/state` every
1.5 seconds (or straight away after a setting changes), and runs every feature's `sync(data)` hook in order with the
new snapshot. Features receive one `api` object with helpers and state: the state colours, `toast()`, `lookOf(id)`
(a stable character per id), `api.params` (query and hash parameters), `api.demo(name)`, `api.openLink(url)`, and
replay's `pauseLive()`, `feed(snapshot)` and `resumeLive()`.

`app/features/` holds the page around the canvas: the header chips and help (`navigator.js`), the Activity card
(`ticker.js`), alerts (`notify.js`), the side panel, replay, the Gazette, the photo booth, the report card, the
soundscape, day and night, the update button and the Settings panel. `app/options.js` is plain data shared with the
server: the skins, holidays, avatar options, feature groups and the validators for custom themes and floor rules.

## The tower

`app/tower/tower.js` wires the tower together and owns the data flow: snapshot, then floor plan, then people. Its
header documents the full plugin API (see [Plugin API](Plugin-API)).

| Module | What it does |
|---|---|
| `tower.js` | Takes each snapshot, plans the floors, updates the people, runs the hooks every frame, and exposes `api.tower` to features. |
| `registry.js` | The list of tower features in start order, the hook table and the `Z` draw-order bands. Features switched off in Settings are skipped here. |
| `building.js` | Geometry and the cached layers. Plans the stack from bottom to top (server room, post room, lobby, café and lounge, one floor per session, meeting room, CEO office, roof) and paints the shell and furniture once, rebuilding only when the floor list changes. Skins swap its palette. |
| `people.js` | Everyone in the building: each session at its desk, its subagents along the floor, breaks on the shared floors, arrivals through the lobby door and leavers out of it. Runs **both elevators**: the glass car beside the floors and the express car beside it (when that feature opens it), with calls going to the nearest car. |
| `city.js` | The sky (real sun and weather), the hazy skyline, the street, and your teammates' buildings with one floor per open PR. |
| `camera.js` | Fit, clamped pan and zoom (up to 8×), eased flights and soft follow, and screen-to-world conversion. |
| `render.js` | The frame, back to front: city, the building's back layer, the people band (people and feature items sorted by `Z`), front furniture, the elevator glass, the street, then the night tint, glows, sky and weather, and finally the world scaled onto the screen. |
| `overlay.js` | Screen-space text that scales with zoom: floor plaques, bubbles over sessions, status diamonds over subagents, PR plates, the CEO's desk note. |
| `input.js` | Drag to pan, wheel, pinch and keys to zoom, hover tooltips and clicks. Features' `hover`, `click` and `dblclick` hooks are asked first. |
| `ceo.js` | You at your desk: who needs you, the ringing phone and the note. |
| `draw.js` | Small drawing helpers shared by features. |

### Tower features

Each file in `app/tower/features/` is a plugin: `export default function init(api, tower)`. It registers on hooks with
`tower.on(name, fn)`: `snapshot` (edit the snapshot before the tower reads it, for demos), `sync`, `layout`, `step`
(every frame), `items` (things to draw, each with a `z`), `glow` (night lights), `post`, `overlay`, `hover`, `click`,
`dblclick`, `leaving` (hold a finished subagent for a detour), `mode` and `plaque`. A hook that throws is logged once
and skipped, so one broken feature never stops the others.

Server and tower features meet through the snapshot: a server feature named `server/features/coffee-machine.mjs`
puts its data in `session.ext['coffee-machine']`, and the tower feature reads it there. To make one, see
[Writing a feature](Writing-a-Feature).

### A frame, in short

```
poll (1.5 s)                          every animation frame
────────────                          ─────────────────────
/api/state                            step(dt)      people walk, ride, sit; features animate
  → page features' sync               items         features push { z, draw }
  → tower: snapshot hooks (edit)      render        city → back layer → people band (by z)
  → plan floors (layout if changed)                 → front → night tint → glow → sky/weather
  → update people → tower sync hooks                → post → scale to screen → overlay
```
