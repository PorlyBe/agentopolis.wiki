# Updating and Troubleshooting

## Updating

Agentopolis never updates itself. To get the latest version, go to the folder you cloned and run:

```sh
git pull
```

Then restart the server: stop it (`Ctrl+C`, or `pkill -f agentopolis/server.mjs` if you used `start.sh`) and run
`npm start` or `./start.sh` again. Reload the page afterwards. There is nothing to install, because there are no
dependencies.

If you're on a branch other than `main`, switch back first (`git switch main`), or `git pull` won't bring you the new
version.

## The update notifier

You don't have to remember to look. While the server runs, it checks every 6 hours whether GitHub's `main` has commits
your checkout doesn't. When it does, a **⬆** with the number of new commits appears in the toolbar.

- Click **⬆** to see the new commits (up to the 20 most recent, then "…and N more") and the commands to update.
- **Dismiss until next version** hides the button until `main` moves again. This is remembered per browser.
- `?update=open` in the URL opens the card straight away; `?demo=update` shows it with three made-up commits.

It only tells you: nothing is downloaded or run. The check is one unauthenticated request to the GitHub API (see
[Privacy and Security](Privacy-and-Security#every-outbound-request)). Switch it off, or run it now, under
**⚙ Settings → Updates**. **Check now** works at most once a minute; pressed sooner, it tells you how many seconds
to wait.

### What the status line means

**⚙ Settings → Updates** shows the last result:

| Status | Shown as | What it means |
|---|---|---|
| `checking` | Checking… | The first check since the server started is running. |
| `current` | Up to date with main. | Nothing new. |
| `behind` | *N* new commits on main, see ⬆ in the toolbar. | An update is available. |
| `diverged` | This checkout has commits that aren't on GitHub main, so it can't say what's new. | You have local commits (or your commit isn't on GitHub). |
| `not-git` | Not a git checkout, so there is nothing to compare. | The folder was downloaded, not cloned. |
| `not-official` | This checkout's origin isn't github.com/PorlyBe/agentopolis, so it isn't checked. | A fork or a copy. These are never checked. |
| `error` | Couldn't reach GitHub (rate-limited, HTTP *n*, timed out or offline). It tries again later. | A network problem or GitHub's rate limit. It retries on the next 6-hour round. |
| `off` | Off. | You switched the check off. |

In the demo (`--demo`) the check never runs.

## Troubleshooting

### "Port 4747 is in use (is Agentopolis already running?)"

Agentopolis is probably already running, maybe started by `start.sh` in the background: just open
**http://127.0.0.1:4747**. Otherwise something else holds the port; pick another one with `--port 4800` (or
`AGENTOPOLIS_PORT=4800 ./start.sh`).

### "No Claude sessions running"

- **Only live sessions are shown.** A session needs its Claude Code process to be running. They're found through
  `~/.claude/sessions/` and `~/.claude/projects/`, so run the server as the **same user** as Claude Code, on the same
  machine.
- **Quiet sessions drop off.** A running session with no activity for longer than the window (30 minutes by default)
  loses its floor until it does something again. Raise it under **⚙ Settings → Advanced** or with `--window-min`.
- **Seeing made-up sessions instead of yours?** If the header's chips read "PAYMENTS API", "MOBILE APP" and friends, you started it with
  `--demo` (or `npm run demo`). Use `npm start`.
- A brand-new session gets its floor within a couple of seconds of writing its first transcript line.

### The header says "server offline"

The page can't reach the server. It was stopped, or it crashed: check the terminal you started it in, or
`server.log` if you used `start.sh`. Start it again and the page reconnects by itself.

### The street is empty, or there's no post room, CI or deploys

These need the GitHub CLI:

1. Run `gh auth status`. If you're not signed in, run `gh auth login`.
2. The repo is taken from the `origin` remote of your sessions' working directories, so it must be a GitHub repo
   your account can read.
3. After `gh` was missing or signed out, the server waits about 5 minutes before trying again, so give it a moment
   (or restart the server).

### Clicking a floor says it isn't in an Orca terminal

Jumping to a session's terminal works only for sessions running in Orca. "This session is no longer running" means
its process has exited. Everything else works without Orca.

### Sessions never turn red ("needs you")

A pending permission prompt can't be seen in a transcript, so the red state is detected by reading Orca's terminals.
Outside Orca, a session waiting on a prompt shows its last state instead, and a question it asked you still shows as
"❓ asking you".

### No weather, or the wrong weather

The weather's location comes from your system time zone. If your zone isn't one it knows, there is no weather; start
the server with `--lat <n> --lon <n>` to set a point. Some skins (Underwater, Space station, Blueprint) never show
weather; see [Themes](Themes#sky-and-weather-per-skin).

### The price billboard says it's offline

It refreshes at most once a minute and counts a reading older than ten minutes as offline, for example when you're
offline or the price service is rate-limiting you. Switch it off under **⚙ Settings → Features → Outside & city** if
you don't want it.

### No sound, or no notifications

- Ambient sound is off by default. Click the 🔇 button to choose low or high; browsers only allow sound after you've
  clicked on the page.
- The 🔔 button cycles the your-turn alerts. The browser asks for permission the first time you choose an option with
  notifications; if you blocked them, the toast says so, and you'll need to allow them in the browser's site settings.
  Notifications only appear while the page isn't focused.

### "Settings need a newer Agentopolis server", or "Not saved: …"

The first means the page and the server don't match, usually after a `git pull` without a restart: restart the
server and reload. "Not saved" is followed by the reason, such as a name that's too long or an unknown theme.

### Starting over

- **Settings:** **⚙ Settings → Advanced → Reset all to defaults**, or stop the server and delete
  `~/.agentopolis/settings.json`.
- **All-time records and the ghost annex:** stop the server and delete `~/.agentopolis/records.json` or
  `~/.agentopolis/annex.json`.

### Something else

Open the browser's developer console: every feature logs its errors there by name and carries on without the broken
part. The server logs its errors to its terminal (or `server.log`). When reporting a problem, include both, plus your
OS and `node -v`. Remember that Node 24 or newer is required.
