# Writing a feature

Agentopolis is a plain Node server and a canvas page with no dependencies and no build step, and most of it is
plugins: a floor, a gadget, a bit of office life. This tutorial takes you from an idea to a working, switchable feature
with a demo, following the project's `CONTRIBUTING.md`. As a running example we'll build a **coffee machine**. The
full reference for every hook and helper is the [Plugin API](Plugin-API); how the server, snapshot and page connect is
in [How it works](How-It-Works).

You need Node 24 and a clone of the project. Nothing to install.

---

## 1. Scaffold it

```sh
npm run new-feature coffee-machine                # a tower (client) plugin
npm run new-feature coffee-machine -- --server    # plus a server plugin that reads transcripts
```

The name must be lower-case words joined by hyphens (`coffee-machine`, not `CoffeeMachine`). The script
(`scripts/new-feature.mjs`):

- copies `app/tower/features/_example.js` to `app/tower/features/coffee-machine.js`, with a header to fill in and its
  two constants set: `NAME = 'coffee-machine'` and `DEMO = 'coffeemachine'`;
- with `--server`, copies `server/features/_example.mjs.example` to `server/features/coffee-machine.mjs`;
- **registers** the plugin in `app/tower/registry.js`: an `import coffeeMachine from './features/coffee-machine.js'`
  after the last feature import, and `['coffee-machine', coffeeMachine]` at the end of `FEATURES`.

It refuses to overwrite a file that exists, to register a name that is already registered, and to reuse a `?demo=` name
another feature already answers to. If it can't find the imports or `FEATURES` in `registry.js` it stops and asks you
to register by hand.

The copy works straight away: it's a sticky note on every session floor's back wall showing the transcript's tool-call
count. Change it into your idea.

```sh
npm run demo
# then open http://127.0.0.1:4747/?demo=coffeemachine
```

---

## 2. Find a free spot

The building is crowded. Open the demo, zoom in to where you want to draw, and check that nothing else lives there
before you pick your coordinates. If two features fight over a wall, the newer one moves.

Two URL parameters help: `?towerzoom=<z>&towerat=<floor index>` starts on a close-up of a floor (add `&towerx=<x>` to
move sideways), and `?towerzoom=min` shows the whole street. Coordinates are world pixels: `x = 0` is the tower's left
wall (the interior starts at `IX`, 8), `y = 0` is street level, and **up is negative**. Read geometry fresh every time
(`tower.floorOf(id)`, `tower.desk(id)`, `tower.cafe`…): floors move whenever sessions come and go.

---

## 3. Draw it

A tower plugin is `export default function init(api, tower)` that registers hooks with `tower.on(name, fn)`:

- `snapshot` to fake data for your demo, `sync` to keep your own state per session,
- `items` to draw in world pixels at a z band (`Z.WALL`, `Z.FLOOR`, `Z.FRONT`…), `glow` to light things at night,
- `overlay` for text, so it stays sharp at every zoom,
- `hover` to return a tooltip, `click` to act (return `true` to consume it).

The example file uses each of these once, with comments. A sketch of the coffee machine on the café counter:

```js
// coffee-machine: a machine on the café counter that brews while any session is thinking. ?demo=coffeemachine.
import { R } from '../draw.js'

export default function init(api, tower) {
  const { Z } = tower
  const demo = api.demo('coffeemachine')
  let brewing = false

  tower.on('snapshot', snap => { if (demo) snap.sessions[0] && (snap.sessions[0].state = 'thinking') })
  tower.on('sync', snap => { brewing = snap.sessions.some(s => s.state === 'thinking') })

  const spot = () => { const c = tower.cafe; return c && { x: c.counter.x + 50, y: c.counter.y - 10, w: 8, h: 10 } }

  tower.on('items', (out, now) => {
    const r = spot(); if (!r) return
    out.push({ z: Z.FRONT + 1, draw: c => {
      R(c, '#2a2c33', r.x, r.y, r.w, r.h)
      if (brewing && Math.floor(now / 300) % 2) R(c, '#c8a46a', r.x + 3, r.y - 3, 2, 2)   // steam
    } })
  })

  tower.on('hover', w => {
    const r = spot()
    if (r && w.x >= r.x && w.x <= r.x + r.w && w.y >= r.y && w.y <= r.y + r.h)
      return `<div class="t">☕ Coffee machine</div><div class="m">${brewing ? 'brewing' : 'idle'}</div>`
  })
}
```

Style rules from `CONTRIBUTING.md`:

- **No dependencies.** No npm packages and no build step; the browser loads `app/` as plain ES modules.
- **Pixel art.** Draw with `fillRect` in whole world pixels (`R()` from `draw.js` does that). Text goes in `overlay`.
- **Few comments.** One header comment per file says what the feature shows, what data drives it and its `?demo=`. In
  the code, comment only what the code can't say.
- **Keep geometry fresh.** Read rects every frame; don't cache them.
- **Fail small.** A throwing hook is logged and skipped. Guard against missing data (`snap.x?.y`) rather than assuming
  it's there.

---

## 4. Add server data (optional)

If your feature needs something from the transcripts, write a server plugin (`--server` gave you one). Its default
export can have `session(ctx)`, `agent(ctx)`, `snapshot(snap)` and `routes`:

- What `session(ctx)` returns shows up on the client as `session.ext['coffee-machine']` (keyed by the file name);
  `agent(ctx)` likewise on each subagent. `ctx.entries` is the parsed tail of the transcript. Results are cached until
  the transcript changes, so keep anything time-based on the client.
- `snapshot(snap)` can add a cross-session total or a feed to the whole snapshot.
- If `snapshot()` does real work for one tower feature only, declare `serves: ['coffee-machine']` so the server skips
  it while the feature is switched off.

The helpers in `server/lib/` (incremental JSONL reading, the shared transcript crawl, read-only `git` and `gh`) are
listed on the [Plugin API](Plugin-API#helpers-in-serverlib) page.

**Server plugins do not run under `--demo`.** If your plugin adds data, add matching invented data to
`server/demo.mjs` too, so the demo shows it.

---

## 5. Give it a demo

Every feature gets a `?demo=<name>`, using the feature name without hyphens (`coffee-machine` → `coffeemachine`). A
demo makes the feature happen right now, with invented data, so a reviewer can see it without waiting for the real
event:

- Read it with `api.demo('coffeemachine')`. If a feature is renamed, or its demo had another name, keep the old one
  working as an alias: `api.demo('waitingline', 'waitline')`.
- Fake the data in the `snapshot` hook, which runs before the tower reads each poll. That way the rest of your code
  can't tell demo data from real data.
- Fly the camera to it (`tower.flyTo`) unless the URL already has `?towerzoom=`:

  ```js
  if (demo && !flown && !api.params.get('towerzoom')) { flown = true; setTimeout(() => tower.flyTo('cafe', 5), 600) }
  ```

- It must work both on `npm run demo` and on a real server.

See [Demos](Demos) for the demos that ship.

---

## 6. Give it a switch

To give your feature an on/off switch in ⚙ Settings → Features, add it with a one-line description to
`FEATURE_GROUPS` in `app/options.js`, in the group it belongs to (`work`, `life`, `github`, `outside`, `fun` or
`seasonal`):

```js
{ id: 'life', label: 'Office life', features: [
  // …
  ['coffee-machine', 'The café coffee machine brews while a session is thinking'],
] },
```

It then shows under the Features tab, and the server accepts it in `disabled`. A switched-off feature isn't started
(the tower skips every name in the saved `disabled` list), and it comes back after **Apply & reload**. A feature missing
from `FEATURE_GROUPS` always runs and has no toggle (see [Always on](Features-Always-On)).

**Any feature that makes a network call needs a toggle**, and its server plugin should declare `serves:` so switching
it off stops the call entirely.

---

## 7. Test it

There is no test suite. You check a feature by looking at it:

```sh
node server.mjs --demo --port 4800 &
node tools/shot.mjs "http://127.0.0.1:4800/?demo=coffeemachine" shot.png 6000 1500 1000
```

`tools/shot.mjs <url> <out.png> [waitMs] [width] [height]` screenshots the page in headless Chrome and prints its
console errors. **A plugin is done when your files print none.** For close-ups add
`?towerzoom=<z>&towerat=<floor index>` (and `&towerx=<x>`); for the whole street use `?towerzoom=min`. Check both
`--demo` and a real server with a session running. Stop the demo server when you're done.

---

## 8. The privacy rules

These are not negotiable, because people run this against their own work:

- **`~/.claude` is read-only.** Read transcripts and session files there. Never write, move or delete anything under it.
- **No network calls without saying so.** A new outbound request needs a line in the README's Privacy section and in
  your PR description, and a switch to turn it off. GitHub goes through `gh` without a shell, and only with read
  commands.
- **`--demo` invents everything.** Demo data never comes from the machine. Invent repo names (`acme/skyline`), logins
  (`alice-dev`, `bob-builds`) and titles. No real names, companies, repos, ticket ids or home paths in code, demos, docs
  or screenshots.
- **The user's name comes from `--name`** (`snap.owner`, `api.owner`). Don't hard-code one.
- **Escape** anything from a transcript or GitHub before it goes into HTML (`api.esc`).

See [Privacy and Security](Privacy-and-Security) for what the shipped features read and send.

---

## Checklist

- [ ] `npm run new-feature <name>` (with `-- --server` if it needs transcript data)
- [ ] Picked a free spot in the demo; geometry read fresh every frame
- [ ] Header comment: what it shows, what drives it, its `?demo=`
- [ ] `?demo=<name>` fakes the data in `snapshot` and flies the camera there (unless `?towerzoom=`)
- [ ] Invented data in `server/demo.mjs` if the server plugin adds any
- [ ] An entry in `FEATURE_GROUPS` (required if it touches the network), `serves:` on its server plugin
- [ ] `tools/shot.mjs` shows no console errors, on `--demo` and on a real server
- [ ] Nothing written under `~/.claude`; anything from a transcript escaped with `api.esc`
