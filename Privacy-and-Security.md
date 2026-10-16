# Privacy and Security

Agentopolis is built to be a window, not a participant. It reads what Claude Code already writes to disk, draws it,
and keeps everything on your machine. This page lists exactly what it reads, what it writes, what it runs and every
request it sends out, so you can check for yourself.

## In short

- It listens on `127.0.0.1` only and refuses requests for any other host name.
- It **only reads** your transcripts and never writes anything under `~/.claude`.
- It installs no hooks, changes no Claude Code settings and runs no agents.
- It runs `git` and `gh` with read-only commands only, and never writes to GitHub.
- Apart from GitHub, it makes two kinds of outbound request, neither carrying anything about you: the weather and the
  price billboard.
- `--demo` reads nothing, writes nothing and makes no network calls at all.

## Local only

The server binds to `127.0.0.1`, so other machines on your network can't connect to it. It also checks the `Host`
header of every request and answers `403 forbidden` unless it is `127.0.0.1` or `localhost`. That stops a web page
from reaching the server through a DNS-rebinding trick (a hostile domain made to point at your own machine).

Requests that change something must also come from the Agentopolis page itself. These check the browser's
`Sec-Fetch-Site` header and refuse anything that isn't `same-origin`, so another website you have open can't call
them:

| Route | What it does |
|---|---|
| `POST /api/settings` | Saves what you change in the ⚙ panel. |
| `POST /api/focus` | Switches Orca to a session's terminal. |
| `POST /api/open` | Opens a link in your default browser. |
| `POST /api/update/check` | Runs the update check now (at most once a minute). |
| `POST /api/photo-booth/save` | Saves a photo-booth PNG or GIF (checked to really be one, 25 MB at most). |

## What it reads

| What | Where | Why |
|---|---|---|
| Which Claude Code processes are running | `~/.claude/sessions/*.json` | Only sessions whose process is alive get a floor. |
| Session transcripts | `~/.claude/projects/**/*.jsonl` | What each session is doing: its state, tool calls, title, branch. |
| Subagent and workflow transcripts | the `subagents/` folder beside each session's transcript | The subagents on each floor. |
| Your git repos | the working directories your sessions are in | Read-only commands, see below. |

Transcripts are opened for reading only. Most features read just the end of a file; a few (such as the task boards
and the day's totals) read whole transcripts, in the background, a little at a time.

## What it writes

These are the only files Agentopolis writes. Under `--demo` it writes none of them, and its settings last only until
the server stops.

| File | What's in it |
|---|---|
| `~/.agentopolis/settings.json` | What you set in the ⚙ panel. Only the page can change it. |
| `~/.agentopolis/records.json` | The hall of records' all-time bests. |
| `~/.agentopolis/annex.json` | Today's closed sessions for the ghost annex: title, branch, worktree and tool-call count. |
| `$TMPDIR/agent-office-achievements-<port>.json` | Today's medals. |
| `$TMPDIR/agent-office-gazette-<port>.json` | The Gazette's day so far. |
| `~/Downloads/agent-office-<date-time>.png` or `.gif` | A photo-booth picture, only when you take one. On macOS the file is then shown in Finder. |
| `server.log` in the project folder | Only when you start it with `start.sh`. |

The page also keeps a few small conveniences in your browser's local storage, such as your alert and sound choices,
the last Settings tab, director mode and a dismissed update.

## Commands it runs

Every command is run directly (never through a shell), with fixed arguments.

| Command | Used for |
|---|---|
| `git` | Read-only: `remote get-url`, `rev-parse`, `symbolic-ref`, `merge-base`, `diff --shortstat`, `log`, `for-each-ref`, `rev-list --count`, `worktree list` and `status --no-optional-locks`. |
| `gh` | Read-only: `pr list`, `pr checks`, `run list`, `repo view` and `gh api` GET requests (your user, the repo's events, releases and contributor stats). Results are cached and calls are spaced out (the street, for example, makes one call per 20-second tick). |
| `ps` | Reads a session process's environment to find its Orca terminal. |
| `orca` | Read-only listing and screen reading, to spot a pending permission prompt; and `terminal switch` when you click a session. |
| `open` / `xdg-open` | Opens a GitHub link in your default browser, from `/api/open`. |

Background work that only matters while you're looking (the GitHub calls, the Orca checks) pauses when no page is
open.

## Every outbound request

| To | When | What it sends |
|---|---|---|
| **GitHub, through `gh`** | While a page is open and `gh` is signed in, for the repo your sessions work in. | Read-only API calls made by `gh` with your own login. Nothing is ever written. |
| **`api.github.com`** (update check) | Every 6 hours, and when you press **Check now**. | One unauthenticated request comparing your checkout's commit with `main`, with the user agent `agentopolis-update-check`. No token, no cookies. |
| **Open-Meteo** (`api.open-meteo.com`) | At most every 15 minutes, for the weather and today's sunrise and sunset. | A rounded latitude and longitude. |
| **CoinGecko** (`api.coingecko.com`) | At most once a minute, for the roof's price billboard. | A plain request for the top ten coins. No key, nothing about you. |

**The weather's location** comes from your system time zone, mapped to a city in that zone. There is no IP
geolocation. If you'd rather choose the point yourself, start the server with `--lat <n> --lon <n>` (or set
`AGENT_OFFICE_LAT` and `AGENT_OFFICE_LON`). If your time zone isn't on the list and you set nothing, no weather
request is made.

**The update check is skipped** under `--demo`, when the folder isn't a git clone, when its `origin` isn't
`github.com/PorlyBe/agentopolis` (so forks and copies stay quiet), and when you switch it off in
**⚙ Settings → Updates** (`"updateCheck": false`).

The page itself loads nothing from the internet: its scripts, sprites and fonts are all served by your local server.

## `/api/open`: links only to GitHub

The page runs inside a browser tab, but links to PRs and CI runs are opened in your default browser through the
server. To keep that from being abused, `/api/open`:

- accepts only `POST` requests from the page itself (`Sec-Fetch-Site: same-origin`),
- accepts only `https://github.com/...` URLs (anything else gets `400 only https://github.com links`), and
- passes the URL as a single argument to `open` (macOS), `xdg-open` (Linux) or the Windows URL handler, never
  through a shell.

## What switching a feature off stops

In **⚙ Settings → Features**, switching a feature off stops its part of the page from starting at all. For the
features that have server-side work, it also skips that work on each snapshot, as long as every tower feature it
feeds is off. For example:

| Switch off | And the server stops |
|---|---|
| `price-billboard` | Calling CoinGecko at all. |
| `ghost-annex` | Recording closed sessions, so `annex.json` is left alone. |
| `ivy-wear` | Running `git log` for the repo's age. |
| `work-signals` | Reading whole transcripts for task lists. |
| `memory-archive`, `security-desk`, `test-lab`, `courtroom`, and others | The per-snapshot work that only that feature uses. |

Some data is shared by several parts of the tower and keeps being gathered whatever you switch: the GitHub street
(used by the street, the post room, CI and your PR board) and the weather. To stop GitHub calls entirely, sign `gh`
out or don't install it; to stop update checks, switch them off under **Updates**.

## Clicking a session

Clicking a session's floor asks Orca to switch to that session's terminal. The server only accepts a well-formed
session id, checks that session's process is still running, and finds its terminal from that process's environment.
It never types into a terminal.
