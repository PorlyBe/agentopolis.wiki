# Features: Work signals

The **Work signals** group turns what your Claude Code sessions are actually doing into things you can see in the tower: a task board when a session tracks tasks, bugs when tool calls fail, a jammed copier when a command goes silent, a courtroom when a review runs. Each feature reads the session transcripts the server already tails (nothing here writes to your projects or calls out to GitHub), and each can be switched off in **⚙ Settings → Features** ([Settings](Settings)). Every feature has a `?demo=` mode that plays it with invented data; see [Demos](Demos). If you want to build one yourself, see [Plugin API](Plugin-API).

A note on what switching a feature off stops: the browser stops drawing the feature at once (it comes back after a reload once you turn it on again). On the server, a feature's per-transcript parser (`session()` / `agent()`) keeps running either way. Only its whole-snapshot pass (`snapshot()`) is skipped, and only when that server file names the feature in `serves`. Each section says which case applies.

| Feature | What it shows | Demo |
|---|---|---|
| [🗂 Memory archive](#-memory-archive) | A records room files every write to a CLAUDE.md, rule, skill or memory file | `memoryarchive` |
| [⚖️ Courtroom](#️-courtroom) | A review in progress turns the meeting room into a court with a verdict | `courtroom` |
| [🏭 Smokestack](#-smokestack) | A roof chimney whose smoke follows the live token rate | `smokestack` |
| [⛈ Storm cloud](#-storm-cloud) | A rain cloud over a floor when your prompts sound grumpy | `stormcloud` |
| [📋 Work signals](#-work-signals) | Task boards, bug critters, error beacons, "needs you", build logs, hand-offs | `tasks`, `bugs`, `attention`, `building`, `handoff` |
| [🧹 Mess](#-mess) | Floors get messier as context fills; a janitor tidies after a compaction | `mess` |
| [🔁 Groundhog](#-groundhog) | A character stuck retrying the same failing call walks in circles | `groundhog` |
| [🖨 Printer jam](#-printer-jam) | The copier jams on a tool call silent for minutes | `printerjam` |
| [📚 Library](#-library) | A book comes off the shelf when a skill loads | `library` |
| [🧪 Test lab](#-test-lab) | A flask per test suite, bubbling green or red | `testlab` |
| [📝 Plan whiteboard](#-plan-whiteboard) | Plan mode sketches on a whiteboard | `planwhiteboard` |
| [☎️ Phone booth](#️-phone-booth) | A phone booth lights up while a browser is driven | `phonebooth` |
| [📦 Drones](#-drones) | Package downloads arrive by drone | `drones` |
| [🔧 IT tech](#-it-tech) | An IT technician fixes a failing tool server | `ittech` |
| [⚔ Tug of war](#-tug-of-war) | A merge conflict becomes a tug of war | `tugofwar` |
| [📈 Seismograph](#-seismograph) | Destructive commands shake the floor | `seismograph` |
| [🪟 Window cleaner](#-window-cleaner) | A gondola cleans the windows when a formatter runs | `windowcleaner` |
| [🚁 Helipad](#-helipad) | Remote and cloud work leaves by helicopter | `helipad` |
| [📮 Interoffice mail](#-interoffice-mail) | Agent-to-agent messages fly through a pneumatic tube | `interofficemail` |
| [📤 Commit stamps](#-commit-stamps) | Commits stamp sheets into each desk's OUT tray | `commitstamps` |
| [🥤 Vending](#-vending) | The vending machine breaks when the API is overloaded | `vending` |
| [🛂 Security desk](#-security-desk) | A guard stamps DENIED on blocked actions | `securitydesk` |

---

## 🗂 Memory archive

![The records room cabinet in the basement](images/memory-archive.png)

**What you see.** A records room at the free end of the server room (the basement), right of the racks: a **RECORDS · N** sign and a rolling steel cabinet of 20 labelled drawers. A second cabinet rolls in once the first is full (40 drawers at most). Each filed drawer has a coloured label card by kind: CLAUDE.md (orange), AGENTS.md (gold), rule (blue), skill (green), memory (purple).

**What triggers it.** A successful `Edit`, `Write` or `MultiEdit` today, by any session or subagent, to an instruction or memory file: `CLAUDE.md`, `CLAUDE.local.md`, `AGENTS.md`, `.claude/rules/**/*.md`, `.claude/skills/**/SKILL.md`, a `memory/` folder's `*.md`, or `MEMORY.md`. A call that errored is not filed. The list resets at midnight and keeps the last 40.

A new filing (less than 10 minutes old when the page sees it) is delivered: a courier walks the manila folder from the writer's desk to a brass chute in the post-room floor, it drops into a basket under the server-room ceiling, and the archivist carries it to its drawer, which pulls open as it goes in. Filings already there when the page loads just appear in place.

**Interact.** Hover a drawer for the file path, who wrote it (session, or subagent type and description), the time, the tool, the kind and the first line of what was written. Hover the cabinet elsewhere for today's count by kind.

**Demo.** `?demo=memoryarchive` fills 17 filings and adds one every 7 s.

**Calls and switching off.** No network. The server reads today's transcripts through a shared crawl. Its `snapshot()` is listed in `serves`, so turning the feature off stops the server building the filing list.

---

## ⚖️ Courtroom

![The meeting room as a court, judge at the bench](images/courtroom.png)

**What you see.** While a session runs a review, the meeting room becomes a court. A red drape and an **IN SESSION** sign go up, a judge in a wig sits at the bench with a gavel, a clerk sits at a typewriter, the session's character stands in the dock, and up to six of its review subagents sit in the jury box. The meeting table is dimmed. Speech bubbles cycle ("All rise!", "Order! The court hears …", "Exhibit 3: the diff"). When the review answers, the clerk reads each finding as a count (3.4 s each), the gavel bangs, and a stamp lands: **GUILTY — N COUNTS** (red), **ACQUITTED** (green, "with N nits" if any) or **ADJOURNED** (grey). It holds for 11 s, then the court adjourns.

**What triggers it.** A trial opens on:
- a `Skill` call or slash command whose name contains "review" (code-review, security-review and so on);
- an `Agent`, `Task` or `Workflow` whose description says "review" (descriptions starting with fix, apply, address, rebase, merge, build or implement don't count).

It stays open while that skill's turn runs and until every review agent it launched has answered (background agents through their task notification). Findings come from a `ReportFindings` call, otherwise from markdown table rows or numbered items in the result.

The verdict is:
- **guilty** if any finding is not a nit, or the session ran `gh pr review --request-changes`;
- **acquitted** if there are only nits, an explicit approval (`gh pr review --approve`), or words like "LGTM" or "no findings";
- **adjourned** otherwise. Prose with no findings and no ruling is not counted as an approval.

The court waits while a stand-up or meeting holds the room and steps aside if one starts. A finished verdict still plays if it is under 2 minutes old. Trials open more than 3 hours are dropped.

**Interact.** Hover the bench, dock, jury box or clerk for the case: "<session> v. <review>", its status and age, the jurors, and the charges.

**Demo.** `?demo=courtroom` holds a trial every 60 s on the session with the most agents, cycling guilty → acquitted → adjourned.

**Calls and switching off.** No network. The server tails each live session's transcript. It is in `serves`, so turning it off stops that scan.

---

## 🏭 Smokestack

![The brick chimney billowing dark smoke](images/smokestack.png)

**What you see.** A brick chimney at the right end of the roof with a brass dial and a green level bar. Its smoke follows the live token rate across every session: thin wisps when quiet, steady puffs when busy, thick dark plumes when a big workflow runs. The smoke drifts with the real wind. At night the plume is lit orange from below. Zoomed in (3.2× and closer), the dial reads tokens per minute.

**What triggers it.** The rate is the rise in today's token total over the last 3 minutes (it needs at least 20 s of samples). That total comes from the TV's `tokensToday`, or failing that the sum of each session's cost-jar total. Both leave out cache reads. The level is logarithmic between 10k and 1M tokens/min. Four or more running workflow agents push it to at least 80%. The total resets at midnight.

**Interact.** Hover the chimney for tokens/min, a mood ("thin wisps — quiet", "steady puffs — busy", "billowing — a big workflow is burning") and today's total.

**Demo.** `?demo=smokestack` cycles quiet → busy → workflow every 10 s.

**Calls and switching off.** The feature has no server file of its own. It reads feeds other features already provide: token totals (local transcripts), and wind from the weather feed, which requests a forecast from Open-Meteo for a coarse location. Turning the smokestack off only stops the drawing. Those feeds keep running for the features that share them.

---

## ⛈ Storm cloud

![A rain cloud raining on a desk](images/storm-cloud.png)

**What you see.** A small cloud parks under a session floor's ceiling and rains on its desk. There are three levels: a pale drizzle, grey rain, and a dark thunderstorm with lightning bolts and flashes across the floor. When it clears, the cloud slides apart and a sun peeks through for 45 s.

**What triggers it.** Your own last six prompts to that session (not tool results, injected reminders, or other agents) are graded for grumpy signs, with the newest weighted most:
- "wtf"/"ffs", swearing and angry emoji count most;
- "doesn't work", "still broken", "no no", "ugh"/"argh"/"sigh" count less;
- "stop", "why" and "!!!" count least;
- ALL CAPS sentences and three or more "no"s also count.

Quoted text, code blocks, pasted content and URLs are ignored. A newer calm prompt ("thanks", "great", "perfect", "nice", 🙏 …) clears it. So do 20 minutes without a new grumpy prompt. Only the one word that set it off is kept, never the message.

**Interact.** Hover the cloud for "grumpy since …", the trigger word, the level, and how to clear it.

**Demo.** `?demo=stormcloud` cycles one floor through drizzle, rain, thunder and sun every 9 s, and puts steady rain on a third floor.

**Calls and switching off.** No network. The grader is a per-transcript `session()` hook, so it keeps running when the feature is off. Turning it off stops the drawing.

---

## 📋 Work signals

![A task board on a session floor's back wall](images/work-signals.png)

**What you see.** Several small signals on each session floor:
- **Task board.** On the back wall: done/total, the current task (▸) and the next one (○), with one pip per task along the bottom (green done, blinking amber in progress, grey pending). It reads "all done ✓" when finished.
- **Bug critters.** Beetles and ants crawl in from a crack, one per tool error in the last 10 minutes (8 at most), and wander the floor and wall. They fade between 6 and 10 minutes old.
- **Error beacon.** A red ceiling beacon with sweeping beams, right of the floor's plaque. It comes on when 3 or more errors land within one minute and stays for 40 s after the burst.
- **Needs you.** When a session is waiting on you (a permission prompt or a question), its character stands and waves at the desk, the plaque pulses red, a red line runs along the floor, and a **✋ NEEDS YOU** or **✋ QUESTION** tag hangs under the plaque.
- **Building.** While a session waits on its own background shell or monitor, its monitor scrolls a green log with an amber progress lamp.
- **Hand-offs.** A finished subagent walks to the session's desk, queues, and hands over a folder that lands on the desk with a sparkle. The folder stays up to 90 s.

**What triggers it.**
- Task board: `TodoWrite`, `TaskCreate` and `TaskUpdate` calls in the session's transcript.
- Bugs: `tool_result`s marked as errors in the session's and its subagents' transcripts. Rejected permission prompts and interrupts don't count.
- Needs you: the session's attention state.
- Building: background jobs tracked by the server room.

**Interact.**
- Hover the task board for up to 10 tasks with their status.
- Hover a bug or the beacon for the error count and when the last one was.
- Hover a building monitor for the background job and how long it has run.
- With the Bug squash feature (Fun group) on, click a bug to squash it.

**Demos.** Several names, which you can combine (`?demo=tasks&demo=bugs`):
- `?demo=tasks` puts a seven-item board on every floor;
- `?demo=bugs` adds eight recent errors on one floor (a burst) and two on another;
- `?demo=attention` marks a session as needing you;
- `?demo=building` sets the last floor building;
- `?demo=handoff` seats three subagents every 30 s that finish and hand over.

**Calls and switching off.** No network. The task list comes from a server feature that reads each transcript in full once, then only new bytes. It is in `serves`, so turning Work signals off stops those whole-transcript reads. The error feed has no `serves` because Bug squash reads it too, so it keeps running.

---

## 🧹 Mess

**What you see.** A session floor gets messier as its context window fills. Under 40% it is tidy. From 40% up, things build up as the window fills:
- crumpled paper balls and cups;
- loose sheets and a filling bin;
- a pizza box and an overflowing bin;
- paper stacks, coffee stains and sticky notes on the monitor (from 80%);
- a tipped bin, drifts of paper and flies (from 90%).

After a compaction the floor's janitor comes in. Mess fades behind him as he walks, the rest goes while he sweeps, and the floor sparkles. If no janitor turns up within 45 s, a mop wave sweeps the floor by itself.

**What triggers it.** The context meter: how full the window was at the last assistant turn (1M for a model id carrying `[1m]`, else 200k). The janitor comes on a compaction boundary, or when context drops by 20 points or more to under 60% of what it was.

**Interact.** Hover any piece of mess for the floor's state ("a little untidy", "getting messy", "a real mess", "utter chaos") and its context %.

**Demo.** `?demo=mess` ramps the first floor from 0 to 100% over about 20 s, then compacts it.

**Calls and switching off.** No network. The context meter is a shared per-transcript feed and keeps running. Turning Mess off stops the drawing.

---

## 🔁 Groundhog

![A character stuck in a retry loop with a "3rd time…" thought](images/groundhog.png)

**What you see.** A character stuck in a retry loop walks the same small circle between its desk and a point about 44 px away, over a worn dotted loop on the floor. A thought bubble says "🔁 3rd time…" (4th, 5th…). The floor's plaque gets a yellow tally of the tries, in groups of five.

**What triggers it.** The same tool call (same tool and normalised input) failing **3 or more times within 10 minutes** in one transcript, the session's own or a subagent's. For `Bash`, paths are normalised away. A failure is an error result or `Exit code` 1+. Rejected prompts and interrupts don't count. A success of that same call ends the loop, as does the window passing.

**Interact.** Hover the walker for the number of tries, the minutes, and the command. Click it to open that session.

**Demo.** `?demo=groundhog` fakes a failing test command whose count rises every 15 s.

**Calls and switching off.** No network. The server's scan is in `serves`, so turning it off stops it.

---

## 🖨 Printer jam

![The copier jammed, with a "jammed 6m" pill](images/printer-jam.png)

**What you see.** The copier in the floor's right corner blinks red, the stuck character stands at it kicking, and a pill counts up ("⚠ jammed 6m"). There is one kicker per floor, the longest stuck; others are counted on the pill. When the result lands, the jam clears with a flutter of paper.

**What triggers it.** A foreground call to `Bash` (without `run_in_background`), `WebFetch`, `WebSearch`, `Agent` or `Task` that is the transcript's last tool call, has no result yet, and has been silent for **more than 3 minutes**, while its session is still running and not waiting on you. A foreground `Agent`/`Task` doesn't count as jammed while its own subagents are still working.

**Interact.** Hover the copier or the kicker for the tool, how long it has been silent, and the command. Click to pin or hide the command card.

**Demo.** `?demo=printerjam` jams the first floor for 30 s of every 40 s.

**Calls and switching off.** No network. The detector is a per-transcript hook and keeps running. Turning the feature off stops the drawing.

---

## 📚 Library

**What you see.** When a session or subagent loads a skill, its character walks to the floor's bookshelf, pulls a book with the skill's name on the spine, reads for a moment, and carries it to the desk. The books stay there until the turn ends. Web research sends the character to the glass by the elevator with binoculars instead. Floors with more than five desks have no shelf, so the book goes straight to the desk.

**What triggers it.** In the current turn (since your last prompt):
- a `Skill` call, or a slash command's "Base directory for this skill" entry, gives a book;
- the last `WebSearch` query or `WebFetch` host sends the character to the window.

Only fresh skill loads (under 2 minutes old) get the walk to the shelf; older ones are just on the desk. The binoculars give up after 60 s.

**Interact.** Hover a desk's books for the skills loaded this turn.

**Demo.** `?demo=library` fakes skill loads and a web lookup on the first floors.

**Calls and switching off.** No network. The library scan is a per-transcript hook and keeps running. Turning it off stops the drawing.

---

## 🧪 Test lab

![Flasks on a shelf, green and red](images/test-lab.png)

**What you see.** A small QA rack on each session floor's back wall, one flask per suite (8 at most), grouped by service folder:
- blue and bubbling while running;
- green and glowing on a pass;
- red and fizzing on a fail;
- amber when the result went to a log.

Each keeps its last result until the next run. A change of state flashes.

**What triggers it.** `Bash` calls that run a suite:
- `pnpm test`, `vitest`, `lint` or `typecheck`;
- `npx vitest` or `pnpm exec vitest`;
- `cargo test`, `nextest`, `clippy` or `mutants`.

This includes runs inside a `-C` or `--filter`, and runs by the session's subagents. The service is the top-level folder of the repo (or the worktree's folder). A call with no result yet is running. A background run stays running until its task notification lands, and then the tail of its output file is read for the verdict. A run older than 40 minutes stops counting as running.

**Interact.** Hover a flask for its suite, service, result, summary and age, every flask on the floor, and whether every suite is green.

**Demo.** `?demo=testlab` fakes a rack that cycles.

**Calls and switching off.** No network (it reads local transcripts and, for background runs, their output files). It is in `serves`, so turning it off stops the scan.

---

## 📝 Plan whiteboard

![A whiteboard sketched with boxes on a session floor](images/plan-whiteboard.png)

**What you see.** A whiteboard on the floor's back wall. While the session is in plan mode and working, its character stands at the board sketching boxes and arrows. When it calls `ExitPlanMode`, the board flips to the plan's first lines and the character waves for sign-off wherever it stands (usually in your waiting line). Once approved, the board shrinks into a framed sheet with a green tick, pinned high on the wall until the next plan.

**What triggers it.**
- **sketching**: your turns carry permission mode `plan`;
- **review**: an `ExitPlanMode` call is waiting on you;
- **approved**: the result said approved.

The server keeps the last approved plan per session after it leaves the transcript tail.

**Interact.** Hover the board for the plan's lines (or "in plan mode since …"), or the pinned sheet for the approved plan. While a plan waits for you, click the board to open that session.

**Demo.** `?demo=planwhiteboard` cycles the first floor through sketching, review and approval.

**Calls and switching off.** No network. The per-transcript reader keeps running. The server's `snapshot()`, which keeps approved plans, is in `serves` and stops when the feature is off.

---

## ☎️ Phone booth

**What you see.** A glass phone booth on each session floor, right of the last agent desk (a floor with eight desks has no room for one). While a session or subagent drives a browser, its character steps in and the booth's screen shows the site's host with a favicon-ish colour square. The character leaves after the browser has been quiet for a minute. One caller per booth.

**What triggers it.** A browser-automation MCP tool call (Chrome, Playwright, Puppeteer or browser tools), or `Bash` running a screenshot script, `playwright` or headless Chrome. The host is the last URL those calls named.

**Interact.** Hover the booth for who is in it, the host and the tool, or "free".

**Demo.** `?demo=phonebooth` fakes it on the first two floors.

**Calls and switching off.** No network. The per-transcript reader keeps running. Turning it off stops the drawing.

---

## 📦 Drones

![Delivery drones lowering crates onto a ledge](images/drones.png)

**What you see.** A loading ledge slides out of the elevator shaft's outer wall at the session's floor, and quadcopters fly in from the sky. Each lowers a crate labelled with a package name onto the ledge, then flies off: more packages, more drones (up to six), with a "+N more" tag. The crates are taken in and the ledge folds away. An install that is still running keeps one drone hovering by the ledge ("pnpm fetching…").

**What triggers it.** A foreground `Bash` command that downloads packages:
- `pnpm`, `npm` or `yarn` installs and adds;
- cargo commands that fetch crates (a download, 5+ crates compiling, or an index update);
- `pip` or `uv` installs;
- `swift package resolve`;
- `gradle`.

It counts in the session's transcript or a subagent's. The package names come from the output (or the command). A delivery is kept 10 minutes. A pending install gives up after 15.

**Interact.** Hover the ledge or drones for the count, the package manager, the package names and the command.

**Demo.** `?demo=drones` fakes deliveries on the first floors.

**Calls and switching off.** No network. The tower is drawing someone else's downloads, not doing any. The server's scan is in `serves` and stops when the feature is off.

---

## 🔧 IT tech

**What you see.** When a tool server is down, a technician in a polo shirt comes in with a stepladder and a toolbox. He sets the ladder up mid-floor, opens a sparking ceiling panel and works there until the server answers cleanly (at least 8 s), then packs up. Meanwhile the floor's plaque carries an **IT** sticker. At most three technicians work at once.

**What triggers it.** A result from an `mcp__` tool that reads like an outage ("not connected", "Connection closed", `ECONNREFUSED`, "MCP server …", "No such tool available"). A sign-in or authorisation prompt is not an outage. The next clean result from the same server clears it. Outages older than an hour are ignored.

**Interact.** Hover the ladder or the sticker for the server, how long it has been down, the failure count, the tool and the error text.

**Demo.** `?demo=ittech` fakes an outage that is fixed after a while.

**Calls and switching off.** No network. The per-transcript reader keeps running. Turning it off stops the drawing.

---

## ⚔ Tug of war

![Two characters pulling a rope over a CONFLICT tag](images/tug-of-war.png)

**What you see.** The one who ran the git command and "the other branch" (a red-capped stranger off the elevator) heave a rope across the floor. A red flag sways over a chalk line, with a **✕ CONFLICT: <file>** tag above it (+N for more files). When the conflict is resolved, the flag crosses, the stranger falls over in a puff of dust and leaves. An abort lets the rope go slack instead.

**What triggers it.** A git `merge`, `rebase`, `cherry-pick`, `pull`, `stash pop/apply`, `revert` or `am` whose output says `CONFLICT`, in the session's or a subagent's transcript. It holds until a later git command gets through: `--continue`/`--abort`/`--skip` without a new conflict, a commit, a clean status, or a clean merge. A bout ends after 3 hours, and the ending shows for 90 s.

**Interact.** Hover the rope for the operation, the conflicted files and the command. Click to open the session.

**Demo.** `?demo=tugofwar` fakes one.

**Calls and switching off.** No network. The server's scan is in `serves` and stops when the feature is off.

---

## 📈 Seismograph

![The lobby seismograph drum and a hard-hat tag](images/seismograph.png)

**What you see.** A destructive command shakes its session's floor (a short jitter of that floor only), cracks the back wall (the cracks fade over 10 minutes), shakes dust off the ceiling, and pins a hard-hat **⚠** tag with the command over whoever ran it for 14 s. Left of reception in the lobby, a drum seismograph records the day on paper from 00 to 24, one spike per event. Force push, `rm -rf`, `terraform destroy` and `drop database` spike tallest; `reset --hard` spikes smallest.

**What triggers it.** A `Bash` command today, in any transcript, that is one of:
- `rm -r` on a path that is not a temp folder;
- a force push;
- `reset --hard`, `clean -fd` or `branch -D`;
- `DROP` or `TRUNCATE` through a database client;
- `kubectl delete`, `terraform destroy` or `docker system prune`.

Quoted strings and heredoc bodies are ignored. A call you rejected is dropped. Only events under 90 s old shake the floor.

**Interact.** Hover the drum for today's tremor count and the latest few. Hover a spike for the tremors at that time.

**Demo.** `?demo=seismograph` fakes a day of tremors and a fresh one every 10 s.

**Calls and switching off.** No network. The server reads today's transcripts through the shared crawl. This server file has no `serves`, so the scan keeps running when the feature is off. Turning it off stops the drawing.

---

## 🪟 Window cleaner

![A window cleaner gondola in front of a floor](images/window-cleaner.png)

**What you see.** A gondola on ropes, hung from a trolley davit on the roof railing, comes down in front of a floor's glass. Two cleaners squeegee it from left to right, labelled with the command (for example "npx prettier --write ."), and the panes they leave sparkle for 45 s. There is one gondola, so floors queue for it.

**What triggers it.** A `Bash` run of a formatter or auto-fix by the session or a subagent: `prettier`, `pnpm format`, `eslint --fix`, `biome format`, `ruff format`, `cargo fmt` or `cargo clippy --fix`. Runs under 2 minutes old get a visit.

**Interact.** Hover the gondola for the floor, the command and how many floors are waiting ("parked" when idle).

**Demo.** `?demo=windowcleaner` fakes runs on the first two floors.

**Calls and switching off.** No network. The per-transcript reader keeps running. Turning it off stops the drawing.

---

## 🚁 Helipad

![A helicopter on the roof pad labelled /code-review ultra](images/helipad.png)

**What you see.** A small pad on the elevator machine room's roof. When a session dispatches remote or cloud work, a helicopter lands. The session's character rides up to the roof, climbs the ladder with a briefcase labelled with the task, and flies off. The helicopter comes back when the result lands, or after 30 minutes at most.

**What triggers it.**
- `RemoteTrigger` and `CronCreate`, which are back with their result;
- an `Agent`, `Task` or `Workflow` with `isolation: 'remote'`;
- the `code-review` skill with `ultra`, and the `schedule` skill.

A remote launch is back when a task notification names it.

**Interact.** Hover the pad or the helicopter for what is out now, what is coming back, and what returned recently.

**Demo.** `?demo=helipad` fakes a quick dispatch and a long remote review on a 150 s cycle.

**Calls and switching off.** No network from Agentopolis itself. It only reads what the transcripts say was dispatched. The per-transcript reader keeps running. Turning it off stops the drawing.

---

## 📮 Interoffice mail

**What you see.** A brass pneumatic tube runs up the tower's right wall, with a hatch on every floor. When one agent sends another a message, the envelope flies from the sender into their floor's hatch, a capsule shoots along the tube to the recipient's floor, and a mail clerk walks it to their desk's in-tray. When a subagent finishes, a stamped return slip lands on its parent session's desk: green for completed or returned, blue for a message, red for failed. Mail for a session outside the tower leaves through the roof. Trays hold mail for 4 minutes.

**What triggers it.**
- A `SendMessage` tool call (to an agent id or a session's name).
- A subagent's hand-back message.
- A teammate message.
- An agent's task notification. Background shell notifications belong to the server room and don't count.

Events are kept 15 minutes. Only those under 20 s old when the page sees them fly; older ones go straight to the tray.

**Interact.** Hover an in-tray for its recent mail, or a hatch for that floor's recent mail.

**Demo.** `?demo=interofficemail` fakes letters and slips between the floors on screen.

**Calls and switching off.** No network. The per-transcript readers keep running. The server's `snapshot()`, which builds the mail list, is in `serves` and stops when the feature is off.

---

## 📤 Commit stamps

**What you see.** Every git commit a session (or its agents) makes stamps a sheet into the OUT tray on the wall over its desk. A git push bundles the tray's sheets for that branch and posts them into the floor's pneumatic-tube hatch, and the capsule drops to the post room. There the sheets land on the matching PR's parcel, which gets fresh tape and a "+N commits" sticker for 45 minutes. An emptied tray stays visible for 90 s.

**What triggers it.**
- **Commits**: the `[branch sha] subject` line git prints after `git commit` (amends count separately). A quiet commit that exits 0 also counts, with its subject read from `-m` or the heredoc.
- **Pushes**: each `old..new src -> dst` line in a push's output that was not rejected or deleted. Tags are skipped.

Events are kept 12 hours.

**Interact.** Hover the tray for the unpushed commits (sha, subject, age) and the last push (how many sheets, which PR, which branch).

**Demo.** `?demo=commitstamps` fakes four commits and a push on the first floor every 30 s.

**Calls and switching off.** No network from this feature. Matching a push to a PR parcel uses your open PRs from the GitHub feed (see [GitHub features](Features-GitHub)), which runs read-only `gh` calls whether or not this feature is on. The commit scan has no `serves` and keeps running. Turning the feature off stops the drawing.

---

## 🥤 Vending

![The vending machine OUT OF ORDER with an office-wide sign](images/vending.png)

**What you see.** The café's vending machine is normally lit and stocked. When a session or agent is stalled on the API side, the machine goes **OUT OF ORDER** with a flickering sign saying why (overloaded, server error, or usage limit with its reset time). The stalled characters queue in front of it, tapping their feet. The sign says "office-wide" when several sessions hit it within 5 minutes.

**What triggers it.** A transcript whose last assistant entry is an API error, with nothing after it:
- overloaded (529), shown for up to 30 minutes;
- a 5xx server error, shown for up to 30 minutes;
- a rate or usage limit (429), shown until its reset time, or 6 hours.

Local trouble (the machine slept, no network, an interrupt) is left out.

**Interact.** Hover the machine for who is stuck and why, or a queued character for its error. Click the machine to open the first stalled session.

**Demo.** `?demo=vending` cycles overloaded → usage limit → fixed.

**Calls and switching off.** No network. The per-transcript reader keeps running. The server's `snapshot()`, which builds the office-wide summary, is in `serves` and stops when the feature is off.

---

## 🛂 Security desk

![The guard at the security desk with the stops board](images/security-desk.png)

**What you see.** A guard keeps a desk at the right end of the lobby, before the elevator, with a cork board of today's stops behind him ("N STOPS TODAY"). A fresh stop (under 3 minutes old) brings whoever tried it down to the desk. The guard holds up a hand and a big red **DENIED** stamp lands on a new slip on the board. Slip colours by kind: white for a rejected prompt, yellow for a hook block, blue for a classifier block.

**What triggers it.** Today's guardrail stops in any session, subagent or workflow agent:
- a permission prompt you rejected;
- a hook or harness block;
- an auto-mode classifier denial.

Each stop names the tool it stopped. The last 80 are kept.

**Interact.** Hover the board or desk for today's stops by kind and the latest twelve. Hover a slip for that stop's tool, target and reason. Click a slip to open its session.

**Demo.** `?demo=securitydesk` fakes three earlier stops and a fresh one every 14 s.

**Calls and switching off.** No network. The server reads the week's transcripts through the shared crawl. It is in `serves`, so turning it off stops the server building the list.
