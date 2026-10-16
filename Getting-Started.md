# Getting Started

This page takes you from nothing to watching your own sessions, then walks you round the building.

## What you need

- **Node.js 24 or newer.** That's the version Agentopolis is tested on (`node -v` to check). There is nothing to
  `npm install`: the project has no dependencies.
- **Claude Code, running on the same machine** as the same user. Agentopolis shows the sessions that are open right
  now.
- **Optional: the [GitHub CLI](https://cli.github.com), signed in** (`gh auth login`). It lights up the street, the
  post room, the CI subway, the deploy rockets and your PR board for the GitHub repo your sessions are working in.
  Without it the tower works and the street stays quiet.
- **Optional: the Orca terminal app.** Clicking a session's floor jumps to its terminal, and the red "needs you" state
  is detected, only when the session runs in an Orca terminal. Everything else works without it.
- Tested on macOS. Linux and Windows (WSL) should work but haven't been tried yet.

## Clone and run

```sh
git clone https://github.com/PorlyBe/agentopolis.git
cd agentopolis
```

**The demo** (an invented office; reads nothing, writes nothing, no network):

```sh
npm run demo            # same as: node server.mjs --demo
```

**Your own sessions:**

```sh
npm start -- --name "Ada"   # same as: node server.mjs --name "Ada"
```

Then open **http://127.0.0.1:4747** and start (or switch to) a Claude Code session in any terminal. Its floor is built
within a couple of seconds, and each subagent it spawns walks in through the lobby.

### Command-line flags

| Flag | Default | What it does |
|---|---|---|
| `--port <n>` | `4747` | The port. The server always listens on `127.0.0.1` only. |
| `--name <you>` | `You` | Your name, shown on the CEO office. |
| `--theme <name>` | `auto` | The tower's skin, holiday or both, e.g. `cyberpunk+halloween`. See [Themes](Themes). |
| `--avatar "<look>"` | the default look | Your character, e.g. `"hair=bun,haircolour=red,suit=navy,skin=3,glasses=round,pet=cat"`. See [Settings](Settings#you). |
| `--demo` | off | The invented office. No transcripts, git, `gh` or network. |
| `--window-min <n>` | `30` | Minutes a running but inactive session keeps its floor (5 to 240). |
| `--lat <n> --lon <n>` | from your time zone | Where the weather comes from, if your time zone isn't one it knows. |

These flags are only **startup defaults**. Anything you change in the ⚙ Settings panel is saved and wins over the flag;
resetting it in the panel goes back to the flag's value. See [Settings](Settings) for the full order.

### npm scripts

| Script | Runs |
|---|---|
| `npm start` | `node server.mjs` (pass flags after `--`, e.g. `npm start -- --port 4800`) |
| `npm run demo` | `node server.mjs --demo` |
| `npm run new-feature <name>` | scaffolds a new tower feature; see [Writing a feature](Writing-a-Feature) |

### Keep it running in the background: `start.sh`

```sh
AGENTOPOLIS_NAME="Ada" ./start.sh
```

`start.sh` starts the server in the background if nothing answers on the port yet (its output goes to `server.log` in
the project folder), waits for it, then opens the page: in an Orca tab if Orca is installed, otherwise in your default
browser. Set `AGENTOPOLIS_PORT` to use another port. To stop it:

```sh
pkill -f agentopolis/server.mjs
```

(That matches a clone in a folder called `agentopolis`; adjust it if you cloned somewhere else.)

## Opening it

Go to **http://127.0.0.1:4747** (or `http://localhost:4747`). The server refuses any other host name, so it can't be
reached from another machine. The header shows **live** with a green dot while the page is getting data, and
**server offline** if the server stops. If no session is open you'll see "No Claude sessions running."

## A tour of the building, bottom to top

![A close-up of two session floors and the café below them](images/gs-closeup.png)

| Level | What's there |
|---|---|
| **Parking garage** | Right at the bottom: a car per session, by model. |
| **Server room** | The lower basement. A rack per background job a session started; a failed job shows red. Hover a rack for details. |
| **Post room** | The basement. One parcel per open PR: drafts caged, ready ones on the rack, approved ones outbound. |
| **Under the street** | The CI subway runs beside the basement, with a metro map of your branches on its wall. |
| **Lobby** | Street level. The door everyone walks in and out of, reception with an LED ticker over it, the seismograph, the punch clock, the mailbox and the newspaper stand outside. |
| **Café and lounge** | One tall floor: the café on the left, games and a TV on the right. Idle agents go here on breaks. |
| **Session floors** | One per open session. The session sits at its own desk; each subagent gets a desk beside it (one per subagent plus a spare, two to eight desks in all). There's a task board on the wall and a plaque with the session's title, branch, context gauge and PR number. |
| **Meeting room** | Above the sessions. A session asking you a question presents at the whiteboard here, and reviews and stand-ups happen here too. |
| **CEO office** | Your penthouse. You sit here; sessions waiting on you queue at your desk, the phone rings for a permission prompt, and a board lists your open PRs. |
| **Roof** | Deploy rockets, the helipad, Friday drinks, the smokestack and the price billboard. |
| **The street** | Either side of the tower: your teammates' buildings, one floor per open PR, on fire when its CI fails. Further back, the skyline. |

The elevator shaft runs up the right-hand side. A second, express car opens beside it when the queue gets long. The
details of each room are on the feature pages: [Work features](Features-Work), [Life](Features-Life),
[GitHub](Features-GitHub), [Outside](Features-Outside), [Seasonal](Features-Seasonal), [Fun](Features-Fun) and
[Always on](Features-Always-On).

## What the colours mean

Each session and subagent has a state, shown as the colour of its bubble, its diamond and the dot in the header chip.
The **?** button in the header shows this list at any time.

![The help popover listing what each colour means](images/gs-colours.png)

| Colour | State | Meaning |
|---|---|---|
| Green | **using a tool** | Running a command, editing, reading. |
| Blue | **thinking** | The model is writing its next step. |
| Purple | **delegating** | Subagents are doing the work. |
| Yellow | **your turn / done** | Finished and waiting for you (a subagent that's done walks out). |
| Orange | **building** | A build or CI run is going. |
| Red | **needs you** | A permission prompt or a question (detected through Orca). |
| Grey | **idle** | Nothing for 5 minutes. |

## Controls

**Moving around**

| Do this | To |
|---|---|
| Drag | Pan. |
| Scroll, or pinch on a trackpad or touch screen | Zoom at the pointer. |
| `+` / `=` and `-` | Zoom in and out. |
| `0` or ⤢ | Fit the tower to the window. |
| Click a header chip | Fly to that session's floor. The 👁 on a chip follows its character. |
| Double-click anyone | Follow them. A "Following … ✕" pill lets you stop. |
| `Esc` | Close panels. |

While you're zoomed in, a small tower map appears so you can see where you are.

**Clicking things**

| Click | What happens |
|---|---|
| A session's character or floor plaque | Jumps to that session's terminal in Orca. |
| Shift-click a session, or click a subagent | Opens the side panel with its live transcript. |
| Your phone or desk note in the CEO office | Opens the first session waiting on you, in Orca. |
| A teammate's building | Opens that PR (or their open PRs) on GitHub in your default browser. |
| Hover almost anything | A tooltip with what it is and what it's doing. |

**Toolbar** (the column at the top right; hover a button to see its label)

| Button | What it does |
|---|---|
| **+ − ⤢** | Zoom in, zoom out, fit. |
| **⏪** | Replay the last hours, sped up. `Space` plays and pauses; `Esc` goes back to live. |
| **🔔** | Your-turn alerts. Click to cycle: sound only, sound and notifications, notifications only, off. |
| **🔇** | Ambient sound: off, low or high (off by default). |
| **📸** | Photo booth: a PNG of the view saved to `~/Downloads`. Shift-click or right-click for a 10-second GIF. |
| **📊** | Today's report card, an image to share. |
| **⚙** | [Settings](Settings). |
| **⬆** | Only when a new version is out: what's new and how to update. See [Updating and Troubleshooting](Updating-and-Troubleshooting). |
| **🎬** | Director mode: a slow auto-pilot camera, for a screen across the room. `D` toggles it too. |

The **Activity** card beside the toolbar lists the latest tool calls, newest first. Click it to expand the full feed.

## Next steps

- Make it yours in [Settings](Settings) and [Themes](Themes).
- See every feature on demand with [Demos](Demos).
- Something not showing? [Updating and Troubleshooting](Updating-and-Troubleshooting).
