# Office life

The **Office life** group (⚙ Settings → Features → *Office life*) is what makes the tower feel inhabited rather than just instrumented: floors are built and moved out, the characters queue at your desk, go to lunch and stand-up, wear what they are working on, and the building itself ages. Most of these features read only your local Claude Code transcripts; the two that shell out (`git`, `gh`) are called out below. Every feature here can be switched off on its own in [Settings](Settings); a switched-off feature does not start in the page (it comes back on reload). On the server, a feature's per-transcript parsing always runs, while its snapshot-wide work is skipped only when the feature declares that it serves that toggle — each section says which applies. Every feature has a `?demo=` name that plays it with invented data; see [Demos](Demos). For how features are built, see [Plugin API](Plugin-API).

| Feature | What it shows | Demo |
|---|---|---|
| [Express elevator](#-express-elevator) | A second glass car opens when the lift queue gets long | `expresselevator` |
| [Ghost annex](#-ghost-annex) | Today's closed sessions haunt a see-through wing at night | `ghostannex` |
| [Ivy & wear](#-ivy--wear) | Ivy on long-running floors, plaque shine/patina, a weathered base | `ivywear` |
| [Readable monitors](#-readable-monitors) | Zoomed in, monitors show the live command, file or diff line | `readablemonitors` |
| [Floor sounds](#-floor-sounds) | Zoomed in, you hear that floor | `floorsounds` |
| [Cat chaos](#-cat-chaos) | A stray cat makes mischief on floors idle 10+ minutes | `catchaos` |
| [Move in / out](#-move-in--out) | Floors are built and moved out instead of popping | `moveinout` |
| [Waiting line](#-waiting-line) | Sessions waiting on you queue at your desk | `waitingline` (or `waitline`) |
| [Walkabout](#-walkabout) | You walk to a floor when you send it a prompt | `walkabout` |
| [Milestone cake](#-milestone-cake) | A cake at 100, 500, 1000… tool calls in a day | `milestonecake` |
| [Time clock](#-time-clock) | A punch clock with each session's hours; a late shift | `timeclock` |
| [Stand-up](#-stand-up) | A daily stand-up in the meeting room at 10:00 | `standup` |
| [Lunch rush](#-lunch-rush) | Idle characters go to the café 12:00–13:00 | `lunchrush` |
| [Screensaver](#-screensaver) | The office dims after 30 minutes without a prompt from you | `screensaver` |
| [Lost & found](#-lost--found) | A crate per worktree nobody works in | `lostfound` |
| [Hall of records](#-hall-of-records) | A trophy case of all-time bests | `hallofrecords` |
| [Window heatmap](#-window-heatmap) | At night the windows chart today's tool calls by hour | `windowheatmap` |
| [Parking garage](#-parking-garage) | A car per session, by model, puffing with token rate | `parkinggarage` |
| [Uniforms](#-uniforms) | Hats follow the language being edited | `uniforms` |
| [Wardrobe](#-wardrobe) | Outfits follow the model | `wardrobe` |

---

## 🛗 Express elevator

**What you see.** A second glass car in its own shaft, right of the main elevator. Closed, it sits dark in the lobby with a chain across its doors and an unlit **EXPRESS** sign on the machine room at the top. Open, its lights fade up, the sign glows amber (with a warm halo at night) and the landing lamps on each floor turn amber, green where the car is standing.

**Trigger.** It opens when 4 or more people are queued for the lift, or anyone has waited more than 8 s. While open, the elevator dispatcher sends each floor's call to whichever car is nearer. Once the line has stayed short (under 3 waiting and nobody past 6 s) for a quiet minute — and it has been open at least 20 s — it finishes its riders, parks in the lobby and goes dark.

**Interact.** Hover the express shaft: *open — calls go to the nearest car*, *closing* or *closed until the line gets long*, with the waiting and aboard counts.

**Demo.** `?demo=expresselevator` sends everyone to the café and back on a loop (they stay 28 s, then a new wave about 100 s later) and shortens the quiet minute to 20 s.

**Network / off.** None; purely client-side. Off: one car serves every call.

## 👻 Ghost annex

![Ghost annex at night](images/ghost-annex.png)

**What you see.** A translucent side wing hung off the tower's left wall, joined by a glass bridge at café level. Each session that closed earlier today gets a ghost floor, level with the tower's floors from the café up: a faded plaque with its title, a dim desk, a dead monitor and a see-through sitter with a wispy hem. Up to 8 ghosts are drawn, newest lowest; the rest are summarised as **+N earlier** on the annex roof. If the refactor crane is working on a floor, that floor and the one above stay an open steel bay so its jib swings clear. The ink colour follows the theme.

**When.** Fully visible at night, faint in the evening, hidden by day. A small **ANNEX** sign by the café is always there; hovering it reveals the wing for a while in daylight.

**Trigger.** The server remembers every session it saw running today. When one is no longer running (and its Claude process is gone), it becomes a ghost with: title, branch, when it opened (the transcript's first timestamp), when it closed, its total tool calls, its last tool, the state it was in and how many subagents it had. A session that is resumed comes back to life and leaves the annex. The list resets at local midnight and keeps at most 24 ghosts.

**Interact.** Hover the ANNEX sign (count, and a peek by day); hover a ghost floor for title, branch, open → close times and duration, tool calls, last tool and its state when it closed; hover **+N earlier** for the older ones. Zoomed in (≥ 3×) a ghost floor also shows *closed HH:MM*, its duration and state.

**Demo.** `?demo=ghostannex` fakes ten ghosts, keeps the wing showing and flies there. Add `&time=23:00` to see it at night.

**Network / off.** No network. Ghosts persist in `~/.agentopolis/annex.json` for the day so a restart keeps them. The server's per-transcript tool-call count always runs; switching the feature off skips recording ghosts and leaves `annex.json` untouched.

## 🌿 Ivy & wear

![Ivy on a long-running floor](images/ivy-wear.png)

**What you see.** The tower ages:
- **Ivy** climbs the street-side (left) wall of each session floor once the session has been running 20 minutes — a few tendrils after hours, a lush mat of leaves after days (growth is logarithmic, full at about a week).
- **Plaques**: a session's plaque is shiny and sparkles during its first hour (with a soft glow at night), still shines up to 6 h, then gathers green patina over the following 6 days.
- **The base** of the building gets grime and moss with the age of the repo (its oldest root commit), reaching full weathering at about four years.

**Interact.** Hover the left wall of a session floor: how long it has been running, how lush the ivy is, and the plaque's state or patina %. Hover the lobby's lower wall for the repo's first-commit age.

**Demo.** `?demo=ivywear` gives the session floors ages from 12 minutes to 40 days and a 3-year-old repo, and flies to the wall.

**Network / off.** A session's start is the first timestamp in its transcript (read once per file; always runs). The repo age comes from a read-only `git log --max-parents=0` in the main checkout most live sessions work in, cached for 6 h. Off: no `git log` call.

## 🖥 Readable monitors

![Readable monitors](images/readable-monitors.png)

**What you see.** Zoom in on a desk (the screens fade in from about 3.2× and are crisp from 3.6×) and every working monitor — the session's and each subagent's — becomes a tiny green terminal typing out what that worker is doing, in a 3×5 pixel font with a blinking cursor: `$ <command>` for Bash, `cat <file>`, `vi <file>` plus the first changed line as `-old` / `+new` for an Edit or Write, `rg <pattern>`, `ls <glob>`, `curl <url>`, `? <query>` for a web search, `spawn <agent type>` for a subagent. The last few commands scroll up (4 rows); a thinking session shows a spinner. Idle monitors show a dim `~ $` prompt; during the [screensaver](#-screensaver) idle screens are left to its bouncing logo. A monitor is skipped while someone stands in front of it.

**Trigger.** The newest tool call in the transcript. The server extracts the real command/path/pattern (each line at most 120 characters, your home directory shown as `~`); otherwise the page falls back to the tool name and detail it already has.

**Demo.** `?demo=readablemonitors` flies from busy desk to busy desk every 14 s.

**Network / off.** No network. The server-side extraction is per-transcript and always runs; off just stops drawing the terminals.

## 🔈 Floor sounds

**What you hear.** Zoomed in on a floor you hear it: keyboards at desks whose worker is running a tool (slower, sparser typing for reading tools such as Read, Grep, Glob, web fetches and MCP tools), the copier whirring now and then on a busy floor (crunching instead while the [printer is jammed](Features-Work)), the elevator ding when the car stops on a floor in view, coffee pouring in the café, street traffic at the lobby and wind on the roof (stronger with the live weather's wind). Everything is synthesized in the browser. Volume rises from 2.2× zoom to full at 3.6×, follows how centred the floor is, and pans left/right with the camera; zoomed out to the whole tower it is silent.

**How to turn it on.** It plays through the toolbar's ambience button (🔇 off / 🔈 low / 🔊 high, default off) and nothing starts before a click. While a floor is in view, the general tower ambience dips under it. A hidden browser tab is silent.

**Demo.** `?demo=floorsounds` flies onto the busiest floor and shows a **🔈 click for sound** button.

**Network / off.** None; no server part. Off: no close-up sounds (the ambience button still controls the rest).

## 🐈 Cat chaos

![Marmalade on a quiet floor](images/cat-chaos.png)

**What you see.** Marmalade, a ginger stray (not the café's black cat), slips in from the street door to a session floor that has been idle and does one bit of mischief: knocks the mug off the desk (it shatters on the floor), sits on the keyboard, naps curled in the copier's paper tray, chases the dot on the monitor, or bats a pen off the desk. If nobody is at the desk, only the mug, paper-tray and pen tricks are possible. There is only one cat for the whole tower.

**Trigger.** A floor qualifies when its session and all its subagents are not busy and its last activity was more than 10 minutes ago; the cat prefers floors it has not visited yet, then the longest idle. It leaves as soon as that session gets busy, and after about 7 minutes it moves on if another quiet floor is waiting; otherwise it rests 90 s before looking again. Broken mug bits clear up about 20 s after it leaves.

**Interact.** Hover the cat: which floor it is on, what it is doing, and how long the floor has been quiet.

**Demo.** `?demo=catchaos` keeps the first session idle and runs every trick in turn (about 14 s each).

**Network / off.** None; no server part. Off: no cat.

## 🏗 Move in / out

![A floor being built](images/move-in-out.png)
![A floor moving out](images/move-in-out-out.png)

**What you see.** Instead of floors popping in and out:
- **Move-in**: the floors above slide up while the new floor rises behind scaffolding, the roof crane lowers its slab, a ribbon is tied across the floor's elevator door and the plaque reads **BUILDING** then **NOW OPEN**. The session walks in from the street, rides up and cuts the ribbon. A toast says *🏗 &lt;title&gt; moved in*.
- **Move-out**: the plaque reads **MOVED OUT**, everyone carries a box to the elevator helped by two movers, the lamps go off one zone at a time, then the floor folds away and the floors above slide down. A toast says *📦 &lt;title&gt; moved out*. If the session comes back mid-move-out, the floor is restored.

**Trigger.** Move-in: a session that was not in the previous snapshot appears running. Move-out: its Claude process has been gone for two polls in a row (so a pid-file blip never counts); the whole ceremony fits in the 20 s the server keeps an ended session. Nothing plays while you are scrubbing a replay.

**Demo.** `?demo=moveinout` fakes a session called *NEW HIRE* that moves in, works about 45 s, closes and leaves, on a 72 s loop. Try `&towerzoom=3&towerat=9` to watch its floor.

**Network / off.** None; no server part. Off: floors appear and disappear instantly.

## ✋ Waiting line

![The waiting line outside the CEO office](images/waiting-line.png)

**What you see.** Sessions waiting on you — their turn is over (*waiting*) or they need you (*attention*: a permission or a question) — ride up to the CEO office and queue left of your desk behind a velvet rope, longest wait at the front, up to 8 people. Each has a speech bubble with what it last asked: the front one in full, the rest shortened. *Attention* bubbles are red and start with ✋ (the desk phone keeps ringing for those, separately). Once answered, they ride home.

**What they say.** The server takes the session's last `AskUserQuestion` question (plus *(+N more)* when it asked several), or else the closing words of its last reply, cleaned of Markdown and cut to about 120 characters (preferring the last question in it). For a permission request the bubble names the permission it needs. With nothing to quote it says *your turn*.

**Interact.** Hover a person in line for their place, how long they have waited and the full text; click to open that session.

**Demo.** `?demo=waitingline` (or the older `?demo=waitline`) fakes a line that moves.

**Network / off.** None. The server's per-transcript extraction always runs; its snapshot step only strips the text from sessions that are no longer waiting, and is skipped when the feature is off. Off: waiting sessions stay at their desks.

## 🚶 Walkabout

![You riding down to a floor](images/walkabout.png)

**What you see.** When you type a prompt into a session, you (the character in the CEO office) get up, ride the elevator down to that floor, stand by its desk for 4.5 s with a gold speech bubble showing your first words, then go back. A newer prompt elsewhere redirects you there instead. Your chair stays empty meanwhile; the phone and the waiting line carry on. A trip gives up after 2 minutes.

**Trigger.** The newest human-typed prompt in each session's transcript (not tool results, task notifications, slash commands, system/meta entries or compaction summaries), at most 90 s old, from a running session. Its first 40 characters become the bubble; pasted blocks show as 📋.

**Interact.** Hover yourself on the way: *dropping by &lt;title&gt;* or *heading back to the office*, with the prompt text.

**Demo.** `?demo=walkabout` sends you to two floors in quick succession, then round again every 40 s.

**Network / off.** None. The server's prompt extraction is per-transcript and always runs; the [screensaver](#-screensaver) and [readable monitors](#-readable-monitors) also use it to know when you last prompted. Off: you stay at your desk.

## 🎂 Milestone cake

![A 1000-call cake with confetti](images/milestone-cake.png)

**What you see.** When a session passes 100, 500 or 1000 tool calls today (then every further 1000), a cake with candles stands on its desk for ten minutes. At the moment it is reached, confetti bursts, a toast says *🎂 &lt;title&gt; hit 1,000 tool calls*, and up to 4 of the floor's subagents walk over and stand round it for about 20 s.

**Trigger.** Today's tool calls per session, counting its own transcript plus its subagents' and workflow agents' since local midnight; the cake is timed from the call that crossed the milestone. On page load a milestone reached in the last minute still gets its party.

**Interact.** Hover the cake: the milestone, the session, today's total and when it was reached.

**Demo.** `?demo=milestonecake` gives the first session two helpers and a fresh 1000.

**Network / off.** None. The server reads each of today's transcripts from midnight (found by bisecting on timestamps), then only appended bytes; it has no off-switch of its own (the [Hall of records](#-hall-of-records) uses its counts). Off: no cakes or parties.

## 🕘 Time clock

![The time clock and the night guard](images/time-clock.png)

**What you see.** A punch clock in the lobby, under the wall of fame and right of the lost-and-found cage, with a rack of **TIME CARDS** — one per live session, with a punched hole for each hour of the day it wrote something. A session that moves in walks to the clock and punches in on its way to the elevator; one that closes punches out on its way to the street. After 22:00 (until 05:00) the floors still at work get a desk lamp and a night guard with a torch does rounds on the elevator.

**Trigger.** Clock-in is the first transcript entry stamped since local midnight; hours are the local hours with any entry. A session with nothing today shows *Carried over — nothing written today yet*.

**Interact.** Hover a card: clock-in/out times, time on the clock, hours punched. Hover the clock for every card (and *late shift* after hours). Click a card to open its session.

**Demo.** `?demo=timeclock` fakes an arrival (*NIGHT OWL*) and a departure on a loop and forces the late shift.

**Network / off.** None. The server's per-transcript hour scan always runs ([Ivy & wear](#-ivy--wear) falls back to it). Off: no clock, cards, desk lamps or guard.

## 🗣 Stand-up

![The 10:00 stand-up](images/standup.png)

**What you see.** At 10:00 local, once a day, every live session's character rides up to the meeting room and stands round the table for about two minutes (up to 13 people). One by one each says *&lt;title&gt;: &lt;branch&gt; · &lt;state&gt; · PR #N*, with the PR taken from your open PRs (the one whose head is the session's branch, or the one the session opened). A wall clock in the room shows the time and a red **STAND-UP** sign hangs by the door while it runs. Sessions waiting on you, already in a meeting or steered by another feature stay put.

**Trigger.** The page must be open between 10:00 and 10:09; it then holds the stand-up and remembers the date in the browser's local storage, so it runs once per day per browser.

**Interact.** Hover the wall clock (time, *held today* / *not yet today*) or the sign during a stand-up for everyone's line, with ▶ marking who is speaking.

**Demo.** `?demo=standup` holds one a couple of seconds after load and flies to the meeting room.

**Network / off.** None of its own; the PR numbers come from the GitHub data the tower already has (see [GitHub features](Features-GitHub)). Off: no stand-up.

## 🍜 Lunch rush

![Lunch in the café](images/lunch-rush.png)

**What you see.** From 12:00 to 13:00 local, idle characters go down to the café, queue at the counter, get served (3.5 s each) and sit down to eat — at the table, on an extra stool or on the lounge sofa — with steaming bowls in front of them. The chalk menu turns into a **LUNCH** board with three specials picked by the date. The café's usual break spots are reserved for lunch during the hour.

**Trigger.** Only characters whose worker is idle or done, not leaving and not steered by another feature. Before 12:15 up to 3 people come; from 12:15 the rush fills the queue and all 5 seats. Each character eats once a day for 12–21 minutes; one whose session gets busy goes straight back to work, and everyone is released at 13:00.

**Interact.** Hover the menu board for today's specials, how many are queuing and eating, and whether it is rush hour.

**Demo.** `?demo=lunchrush` forces the lunch hour (the rush starts after 12 s and meals last 35–55 s).

**Network / off.** None; no server part. Off: no lunch break.

## 💤 Screensaver

![The office asleep](images/screensaver.png)

**What you see.** The office dims to a night-light, idle monitors bounce a coloured logo, robot vacuums trundle along the floors and a *z z z* rises over the CEO chair. Desks that are still working keep their screens lit. A new prompt flicks the lights back on floor by floor, bottom up.

**Trigger.** You have sent no prompt to any open session for 30 minutes (the newest prompt time from [Walkabout](#-walkabout)'s data). Not during a replay.

**Interact.** Hover the CEO chair while asleep: how long ago your last prompt was.

**Demo.** `?demo=screensaver` sleeps 22 s, wakes 8 s, repeating.

**Network / off.** None; no server part of its own. Off: the office never dims.

## 🧳 Lost & found

![The lost-and-found cage](images/lost-found.png)

**What you see.** A lost-property cage in the lobby, right of reception, under the wall of fame. One crate per worktree (under the repo's `.claude/worktrees/`) that no live session is working in, oldest first, up to three rows. Each crate has a tag: green when your PR for its branch merged, amber when it is open, red when closed, grey when there is none; a red dot means uncommitted changes; crates untouched for a week gather dust and cobwebs.

**Interact.** Hover a crate for its name, branch, PR state and title, how long it has been untouched, and a verdict when it is safe to remove (merged PR, no uncommitted changes). Hover the cage for the totals; click it for a panel listing every crate with links to the PRs. Nothing here ever removes anything.

**Demo.** `?demo=lostfound` fakes a cage of crates and flies there.

**Network / off.** Read-only, cached calls in the main checkout most live sessions use: `git worktree list --porcelain` (every minute), `git --no-optional-locks status --porcelain` per crate (every 10 minutes, a few at a time), and one `gh pr list --author @me --state all` for the repo (every 10 minutes, retried after 3 on failure). Off: none of these calls are made.

## 🏆 Hall of records

![The hall of records](images/hall-of-records.png)

**What you see.** A glass trophy case in the meeting room, right of the table under the screen, with a plaque per all-time best:
- Longest-running session (first transcript entry to latest activity)
- Most tool calls in a day (all sessions, from [Milestone cake](#-milestone-cake)'s counts)
- Most subagents busy at once
- Biggest merged PR of yours (lines added + deleted)
- Priciest day (from the cost estimate)
- Most commits in a day
- Longest green CI streak on your branches (a failed run resets it)

A record beaten today gets a spotlight, a *NEW TODAY* mark and a toast such as *🏆 New record: Most tool calls in a day — 2,214 (was 1,987)*. The very first value ever seen is recorded quietly.

**Interact.** Hover a plaque for its value, date, what set it and the record it beat; click the case for the full list.

**Demo.** `?demo=hallofrecords` fakes the case and beats a record a few seconds in.

**Network / off.** No calls of its own: it reads data other features already put in the snapshot (GitHub data, cost and commit counts). Records are saved to `~/.agentopolis/records.json` (never under `~/.claude`); nothing is written in demo mode. This server feature has no off-switch of its own, so switching the toggle off only hides the case.

## 🌃 Window heatmap

![Transom windows charting today's activity](images/window-heatmap.png)

**What you see.** At night the row of small transom panes under every ceiling, from the lobby to the CEO office, becomes a bar chart of today's tool calls by hour: 24 columns, each lit from the ground floor up in proportion to that hour's calls (relative to the busiest hour), the current hour pulsing. A legend *00 06 12 18* sits in the slab under the lobby. It fades in as night falls and is off by day.

**Trigger.** Every tool call made today in any transcript touched today — sessions, subagents and workflow agents, including ones not on screen — counted once per tool-use id, bucketed by local hour.

**Interact.** Hover a pane at night: that hour's count, today's total and the busiest hour.

**Demo.** `?demo=windowheatmap` forces 22:30 and fake counts.

**Network / off.** None. It uses the server's shared crawl of today's transcripts, which runs only while a page is open; this feature's server part has no off-switch of its own. Off: the panes stay plain.

## 🚗 Parking garage

![Cars in the parking garage](images/parking-garage.png)

**What you see.** An underground level under the server room with one car per live session, in floor order: an Opus-class model parks a limo, Sonnet a sedan, Haiku a scooter (anything else a sedan); a session on a 1M-context window tows a **1M** trailer. Exhaust puffs scale with the session's token rate. If the cars don't fit on one deck they wrap onto a second.

**Trigger.** The model of the session's latest assistant turn, and its token rate per minute measured from the growth of its token count over the last ~3 minutes (at least 10 s of samples).

**Interact.** Hover a car for session, model, kind and rate; hover the garage for every car; click a car to open its session.

**Demo.** `?demo=parkinggarage` parks four extra sessions, one of each kind, burning at very different rates.

**Network / off.** None; it reads the model and token data other server features already attach. Off: an empty garage.

## 🎓 Uniforms

![A shell hard hat](images/uniforms.png)

**What you see.** Everyone wears the language they are working in, drawn into their sprite so it follows facing, sitting and the elevator: Rust a crab on the head, TypeScript/JavaScript a blue cap with a yellow brim, Python a snake scarf, Go gopher ears, Swift an orange bird badge, Kotlin a purple beanie, SQL a database-cylinder hat, docs (Markdown, reST, text) reading glasses, CSS (and Sass/Less) a paint-splashed beret, shell scripts a hard hat.

**Trigger.** The file extension of the worker's latest Edit/Write in the last 5 minutes; failing that, of its latest Read in the last 5 minutes. Otherwise no hat. Works for sessions and subagents alike.

**Demo.** `?demo=uniforms` cycles every outfit, changing every 5 s.

**Network / off.** None. The server reads each transcript from near its end, then only appended bytes; this always runs. Off: no hats.

## 👔 Wardrobe

**What you see.** The model a session or subagent runs on picks its outfit, as a colour layer over the torso under any [uniform](#-uniforms) accessory: Opus a suit jacket and tie, Sonnet a smart-casual shirt with rolled sleeves, Haiku a hoodie, anything else a lab coat. A 1M-context window adds a lanyard badge. When the model changes, a dust puff with sparkles hides a quick change.

**Trigger.** The model of the transcript's latest assistant turn (and whether it was requested with a 1M window).

**Demo.** `?demo=wardrobe` swaps models every 6 s.

**Network / off.** None. The server's model lookup is per-transcript and always runs. Off: everyone keeps their default clothes.
