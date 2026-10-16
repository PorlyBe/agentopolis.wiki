# Fun features

Five features that are there for the joy of it: an auto-pilot camera for a spare screen, subagent types that level up
with use, bug critters you can squash for a high score, a few hidden secrets, and an office plant that grows with
your daily streak. They live under ⚙ Settings → Features → **Fun** (see [Settings](Settings)), and each has a `?demo=`
(see [Demos](Demos)). None of them makes a network call.

| Feature | What it shows | Demo |
|---|---|---|
| [🎬 Director mode](#-director-mode) | An auto-pilot camera that cuts between whatever is happening, for a TV across the room | `?demo=directormode` |
| [⭐ Agent XP](#-agent-xp) | Subagent types level up with use; lanyards by tier and an AGENT RANKS board | `?demo=agentxp` |
| [🐞 Bug squash](#-bug-squash) | Click the bug critters to squash them; combos and a lobby high-score board | `?demo=bugsquash` |
| [🪩 Easter eggs](#-easter-eggs) | A disco, a dancing CEO, a coffee break and elevator music, for those who find them | `?demo=eastereggs` |
| [🌱 Tamagotchi plant](#-tamagotchi-plant) | A plant in your office that grows a stage per day of your streak and wilts after a day off | `?demo=tamagotchiplant` |

---

## 🎬 Director mode

![Director mode on the CEO office shot, with its lower-third caption](images/director-mode.png)

**What you see.** The camera flies itself. It picks a shot from what is going on, glides there slowly, holds and drifts
a little (a slow pan and a breath of zoom), then picks the next. A small lower-third caption bottom-left names each
shot, for example `Floor 3 · RECIPE BOX — 2 agents at work` or `Roof · deploy launching — …`.

Shots it looks for, roughly from hottest to calmest:

| Shot | When |
|---|---|
| A floor moving in or out | a session arrives or leaves |
| Deploy launching (roof) | a deploy started in the last 4 minutes and not yet completed |
| Tremor | a destructive command in the last 2 minutes ([seismograph](Features-Work)) |
| Helipad | remote or cloud work leaving or coming back in the last 3 minutes |
| Jammed copier | a tool call silent for over 3 minutes ([printer jam](Features-Work)) |
| A reviewer's visit (lobby) | a review or comment on one of your PRs in the last 3 minutes |
| Storm cloud | a grumpy-sounding floor in the last 20 minutes ([storm cloud](Features-Work)) |
| The waiting line (CEO office) | sessions waiting for you |
| A busy floor | a session with two or more subagents at work |
| Any floor, the post room, the café | filler shots |
| The tower (wide) | now and then, and always on the way between two far-apart shots |

Every shot holds **at least 12 s** (calm ones 20 s, the wide shot 16 s), and it never cuts sooner than **10 s**. A
fresh event may cut a calm shot short after those 10 s. A long jump goes out to the wide shot first, then in. Each event
is shown once; shots it has just shown score lower for a while, so it doesn't loop on one floor.

**How to turn it on.** It is **off by default** even when the feature is enabled. Switch it on with the 🎬 button in
the toolbar or the **D** key, or put `?director=1` in the URL for a kiosk screen (`?director=0` forces it off). The
choice is remembered per browser.

**Interaction.** Any hand on the camera (a drag, the wheel, a zoom button, the arrow keys or `+ - 0`) pauses it for
**60 s** ("Director paused — back in a minute"); it then resumes on its own. If you follow someone (double-click), it
waits until you stop following. Press **D** again to switch it off.

**Demo.** `?demo=directormode` switches it on with holds about 40% shorter (still at least 10 s between cuts), so a
screenshot run sees a few shots.

**Network.** None. Switching the feature off removes the 🎬 button and the D key.

---

## ⭐ Agent XP

![The AGENT RANKS board in the meeting room](images/agent-xp.png)

**What you see.**
- Every **subagent** wears a lanyard whose card is **bronze** (below Lv 10), **silver** (Lv 10+), **gold** (Lv 20+) or
  **diamond** (Lv 40+) by its type's level. Zoomed in (zoom 4 and up), a small `Lv 14` tag sits beside each card.
- An **AGENT RANKS** board hangs on the meeting room's back wall, between the sign and the screen: the top five types,
  each with a bar for its level and a thin bar for progress to the next one.
- When a spawn takes a type past a level, every subagent of that type sparkles for 3 s, the board flashes, and a toast
  says `⭐ Explore reached Lv 15`.

**How levels work.** XP is the number of times a subagent type was spawned in the **last 90 days**. Level is
`floor(sqrt(xp))`, so Lv 10 takes 100 spawns and Lv 20 takes 400. Types are the subagent's own type (for example
`Explore`, `Plan`, `general-purpose`, or a custom agent's name); every agent a workflow runs counts as `workflow`.

**Interaction.** **Hover** the board for every type with its level, spawn count, how many more to the next level and
when it was last spawned; hover one row for just that type.

**Demo.** `?demo=agentxp` invents six types and levels `Explore` up every 9 s or so, so you see the sparkle and the
toast. It flies the camera to the board.

**Data and network.** No network. The server counts the subagent records Claude Code keeps next to each transcript
(`subagents/agent-*.meta.json`, which name the agent type; workflow agents live under `subagents/workflows/`). It does a
full crawl of your projects every 5 minutes (a folder is re-listed only when it changed) and a quick look at the live
sessions' folders every 2 s in between. Switching the feature off skips the server's crawl and aggregation and removes
the board and lanyards.

---

## 🐞 Bug squash

![The BUG SQUASH high-score board in the lobby](images/bug-squash-board.png)

**What you see.** The bug critters that [work signals](Features-Work) puts on a floor for each recent tool error become
clickable. Click one and it is squashed: a white flash, a green splat with twitching legs (it fades after about 9 s), a
floating `+10`, and a squish sound if the ambience sound is on. Squashes in quick succession (within **1.6 s** of each
other) combo: `+20 COMBO ×2`, `+30 COMBO ×3`, up to ×9.

An arcade scoreboard on the lobby's back wall shows **BUG SQUASH** in blinking pixel letters, the top five days and
**NOW** (today's score). A squashed critter stays gone until a new error brings a new one.

**What triggers it.** Tool errors in a session's transcript (the critters come from work signals, so bug squash needs
that feature on too).

**Interaction.**
- **Click** a critter to squash it. The tooltip over a critter says "🔨 click to squash it".
- **Hover** the scoreboard for today's score, the high score and the top five days.

**Scores.** Kept in this browser only (`localStorage`), never on the server. At midnight today's score moves into the
top list (the 20 best days are kept). Squashed critters are remembered for 15 minutes, so a reload doesn't bring them
back.

**Demo.** `?demo=bugsquash` invents a trickle of errors on the first three sessions, plays a phantom player who squashes
critters (sometimes in quick combos), shows an invented top five and flies the camera to the first session floor. Demo
scores are never saved.

**Network.** None. Switching it off makes the critters plain decoration again and removes the scoreboard.

---

## 🪩 Easter eggs

![The disco: spotlights sweep every floor](images/easter-eggs.png)

A few secrets. Keys typed into an input or a dialog never count, and keys with ⌘, Ctrl or Alt held are ignored.

- **↑ ↑ ↓ ↓ ← → ← → B A** throws a **20 s disco**: mirror balls drop in the lobby and the café, coloured spotlights sweep
  every floor, sparkles drift, everyone hops on the beat, and a kick-and-bass beat plays if the ambience sound is on.
- **Click the CEO 10 times quickly** (within about 4.5 s) and he climbs on his desk and dances a jig for 9 s, with
  music notes and a tune if sound is on.
- **Type `coffee`** anywhere on the page to send everyone who isn't working to the café for a coffee break. They go
  back after 30 s, or sooner (after 12 s) if their session starts working again.
- **Click the elevator car 5 times quickly** for 16 s of elevator music (notes rise from the car while it plays).

**Demo.** `?demo=eastereggs` starts the disco shortly after load and again every 26 s.

**Network.** None. Switching it off disables all four.

**Notes.** The help popover (the **?** in the header) hints that "there are a few secrets". The sounds play through the
ambience's sound bus, so they're silent while the ambience button is off.

---

## 🌱 Tamagotchi plant

![The tamagotchi plant in flower in the CEO office](images/tamagotchi-plant.png)

**What you see.** A potted plant in the CEO office that grows one stage per day of your Claude Code streak: seed,
**sprout** (day 1), **seedling**, **sapling**, **bush**, **big bush**, **small tree**, **in flower** (day 7) and
**in fruit** (day 8 and on). It sways gently. When neither yesterday nor today has any activity it **droops and turns
brown**, keeping the size it had reached, with fallen leaves around the pot.

Your first prompt of the day brings a **watering can** that tips over the plant for about 4 s, followed by a little
sparkle. That happens once per day per browser.

**What triggers it.** Days with activity in your main transcripts over the last **60 days**. The streak is the run of
days ending today, or ending yesterday if today is still empty. A prompt today counts straight away on the page, even
before the server's count catches up.

**Interaction.** **Hover** the plant for the streak, your best streak, the current stage and whether it grows again
tomorrow. While wilting it says how many days the plant had and that a prompt today waters it.

**Demo.** `?demo=tamagotchiplant` grows it through all eight stages (3 s each), wilts it, waters it, and starts over
every 32 s. It flies the camera to the plant.

**Data and network.** No network. The server reads only timestamps from the main transcripts of the last 60 days. A
transcript seen for the first time isn't read whole: each active day is found by bisecting the file, and after that
only appended bytes are read. Until every file has had its first look, the hover says "still counting the last 60
days…". Switching the feature off skips this work on the server and removes the plant.
