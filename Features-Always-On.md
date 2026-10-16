# Always-on features

Everything on this page always runs: it has no switch in ⚙ Settings → Features, because it *is* the tower or the page
around it. That covers the building itself and its people, the CEO office, the desk items on each floor, office social
life, the street and the seasons, the skin and your avatar, and the page's own tools: alerts, the activity card, the
side panel, replay, the photo booth, the Gazette, the report card, settings and the update check. Some of these have
their own controls instead (the 🔔 alert modes, the ambience sound button, the 🎬 director, the theme picker), noted
below. Most have a `?demo=` (see [Demos](Demos)); the server-backed tools (side panel, replay, photo booth saving)
answer "Not available in the demo" under `--demo`, because the demo server serves only the snapshot.

**Tower features** (in `app/tower/features/`, started by the tower):

| Feature | What it shows | Demo |
|---|---|---|
| [🏢 The tower itself](#-the-tower-itself) | One floor per session, desks, subagents, breaks, the elevator, the street | `?demo=towerlife`, `?demo=towerfire` |
| [👔 CEO office](#-ceo-office) | Wall of fame, the office TV, trophy cabinet, review inbox, today's paper, spend plaque, the lobby's commit printer | `?demo=ceo`, `?demo=print` |
| [🗄 Desk kit](#-desk-kit) | Context gauge, PR tag and medal studs on each plaque; stack mascots, a coin jar, a wilting plant, the janitor | `?demo=deskkit`, `deskpr`, `deskjanitor`, `deskwilt` |
| [🖱 Interactions](#-interactions) | Click to open a transcript, follow someone, header chips, the tower map | `?demo=towerpanel`, `towerfollow`, `towerchip`, `towermap` |
| [☕ Social](#-social) | The meeting room, chatter, mugs, the pizza courier, the office dog and cat | `?demo=meeting`, `chatter`, `pizza`, `pets` |
| [🌦 Ambience](#-ambience) | Seasonal decor, the LED ticker, street couriers and mail, the Gazette stand, the tower's sounds | `?demo=street`, `gazette-stand`, `ghost`, `towersound` |
| [🎨 Themes](#-themes) | The skin: materials, tint and decor, custom themes; and the floor decorator's rules | `?demo=themes` |
| [🧑 Avatar](#-avatar) | Your own look in the CEO office, and your pet | `?demo=avatar` |

**Page features** (in `app/features/`, the HUD around the tower):

| Feature | What it shows | Demo |
|---|---|---|
| [🌅 Day and night](#-day-and-night) | The real sun and weather, shared with the sky and the night tint | `?time=HH:MM`, `?weather=<kind>` |
| [🔔 Notify](#-notify) | Chimes, desktop notifications and toasts when a session needs you | `?demo=wait`, `attention`, `fame` |
| [📟 Activity ticker](#-activity-ticker) | The ACTIVITY card: the latest tool calls, newest on top | `?demo=activity` |
| [📜 Side panel](#-side-panel) | A subagent's or session's transcript, followed live | `?demo=panel`, `panel-session` |
| [🔊 Soundscape](#-soundscape) | The ambience sound button (off / low / high) | (none) |
| [🧭 Navigator](#-navigator) | Session chips in the header, the Following pill, the ? help | `?demo=help` |
| [⏪ Replay](#-replay) | "While you were away": the last hours, sped up | `?demo=replay`, `replay-back` |
| [📰 Gazette](#-gazette) | Today's broadsheet | `?demo=gazette` |
| [📸 Photo booth](#-photo-booth) | A PNG of the view, or a 10 s GIF, saved to Downloads | `?demo=photo`, `gif`, `photomenu` |
| [⚙ Settings](#-settings) | The settings panel | `?demo=settings`, `?settings=<tab>` |
| [⬆ Update](#-update) | A toolbar badge when the project has new commits | `?demo=update`, `?update=open` |
| [💬 Toolbar tips](#-toolbar-tips) | A label beside each toolbar button | (none) |
| [📊 Report card](#-report-card) | Today's report card as a shareable 1200×630 PNG | `?demo=reportcard` |

---

## 🏢 The tower itself

The tower is not a feature file but the core (`app/tower/tower.js` and its parts), and it is what every feature draws
on. From the bottom up: a parking garage, the **server room**, the **post room**, the **lobby** with the street door,
the **café and lounge**, **one floor per session**, the **meeting room**, the **CEO office** (where you sit) and the
**roof**. A glass elevator runs up the right side (and an express car beside it, see [Life](Features-Life)). The street
runs left and right of the tower, with the GitHub engineers' buildings on it (see [GitHub](Features-GitHub)).

- Each **session** gets a floor with its name on a plaque, its own desk on the left, and one desk per **subagent** (at
  least two desks, up to eight). The session's character sits at its desk with a bubble saying what it is doing
  (`⌘ shell`, `✎ editing`, `📖 reading`…); subagents get a coloured status diamond. A `+N` counts subagents that don't fit.
- People take **breaks** on the shared floors when idle, ride the elevator, arrive through the lobby door and walk out
  of it when they finish.
- When a session needs you (a permission prompt or a question), the **phone on your desk rings** and a note lists who.
  Click the phone or the note to open the first one in its terminal.

**Interaction.** Drag to pan; scroll, pinch, `+` `-` `0` or the toolbar buttons to zoom. Hover anyone or anything for
a tooltip. Click a session to open it in its terminal.

**Demos.** `?demo=towerlife` sends everyone on breaks. `?demo=towerfire` fakes failing CI on two engineers' PRs and a
running build on another, so their buildings catch fire and blink. `?towerzoom=<z>&towerat=<floor index>&towerx=<x>`
starts on a close-up, and `?towerzoom=min` shows the whole street.

---

## 👔 CEO office

![The CEO office with the wall of fame, TV and trophy cabinet](images/ceo-office.png)

**What you see.** The penthouse is your office:
- **Wall of fame**: medal frames for today's achievements (first PR of the day, 1,000 tool calls, night owl…). A new
  medal takes over the **office TV** for a moment.
- **Office TV**: rotating panels of today's numbers (tokens, spend, PRs and more).
- **Trophy cabinet**: this week's PRs, merged ones as gold cups and open ones as blue rosettes.
- **Review inbox** (the letter tray on the desk): review requests, reviews and comments for you. New mail is carried up
  by a courier who walks in from the street and rides the lift to your desk.
- **Today's Gazette** on the desk, and a **brass plaque** with today's estimated spend.
- In the lobby, a **commit printer** under a cork board: commits made since the page loaded print out and get pinned.

**Interaction.** Hover each piece for its detail (the TV's numbers, the spend by session, the cabinet's PRs, your mail,
the headline, the printed commits). Click the **inbox** to open your review requests on GitHub (it marks them read),
the **cabinet** to open your PRs, the **paper** to open the [Gazette](#-gazette), a **medal** for its details.

**Demos.** `?demo=ceo` fakes all of it and flies to the office; `?demo=print` prints a fake commit.

**Data.** Achievements, the TV, spend, trophies (GitHub via `gh`), mail (the GitHub street feed) and the gazette all come
from the server's snapshot. The read state of your mail is kept in this browser. Links open in your default browser.

---

## 🗄 Desk kit

![Desk kit: coin jars, stack mascots, context gauge and PR tag](images/desk-kit.png)

**What you see.** Per-session items on each floor:
- The floor's **plaque** carries a hairline **context gauge** along its lower edge (subagents get a thin strip under
  their screen), the open **PR's number** in green enamel, and **medals** as brass studs at its right end.
- A **stack mascot** on the desk for the main language or stack being edited (for example a snake for Python), with a
  second one when another stack has a fair share of the work.
- A **coin jar** left of the chair fills with today's estimated spend (on a log scale, full at $300) with a coin drop
  and a clink as it rises.
- The **desk plant** wilts as the context fills (thriving below 50%, drooping, then wilting past 80%).
- After a **compaction** (or a big drop in context use), a **janitor** wheels his cart in from the street, rides up and
  sweeps the floor; the plant perks up.

**Interaction.** Hover the gauge (context % and tokens), the studs (medals), the PR tag, the mascot, the jar (spend by
model) or the plant. Click the PR tag to open the PR.

**Demos.** `?demo=deskkit` fakes values everywhere with rising spend; `?demo=deskpr` opens a PR and then makes a
commit on the first floor; `?demo=deskjanitor` compacts the first floor; `?demo=deskwilt` cycles the plants through
the wilt stages.

---

## 🖱 Interactions

**What it does.** The tower's ways in:
- **Click a subagent** (or **shift-click a session**) to follow its transcript in the [side panel](#-side-panel).
- **Double-click anyone** to follow them with the camera; a "Following … ✕" pill appears. **Esc** stops following.
- The **header chips** fly to a session's floor; the 👁 on a chip follows its character. Hovering a chip outlines the
  floor.
- A slim **TOWER** map card shows in the bottom-right corner while you are zoomed in, with the viewport drawn on it.
- Rings mark who is followed and whose transcript is open. The view refits around the replay bar when it opens.

**Demos.** `?demo=towerpanel` opens the first subagent's panel, `?demo=towerfollow` follows a working subagent,
`?demo=towerchip` hovers and flies to the first chip's floor, `?demo=towermap` zooms in so the map shows.

---

## ☕ Social

**What you see.** Life between the work:
- **The meeting room.** A session asking you a question presents at the whiteboard while its idle subagents take
  seats; a workflow's review-like phase (review, verify, check, audit…) holds its review at the table. One meeting at a
  time; a hanging sign says who has the room and the screen shows the question or the checklist's progress.
- **Chatter**: emotes over people on a break, a mug (or a slice of pizza) in hand.
- **The pizza courier** brings pizza for a big workflow run (5 or more agents): eight slices, eaten over time.
- **The office pets**: Claudio the dog tags along with someone on a break around the café, the lounge and the roof;
  Git the cat naps on a desk whose owner is away, or on the fridge or the sofa.

**Interaction.** Hover the meeting sign, a pizza box, the courier or a pet for a card. A toast announces each pizza.

**Demos.** `?demo=meeting`, `?demo=chatter`, `?demo=pizza`, `?demo=pets` (pair them with `?demo=towerlife` for more
people on breaks).

---

## 🌦 Ambience

![The street: couriers, the mailbox and the Gazette stand](images/ambience-street.png)

**What you see.** The tower's atmosphere:
- **Seasonal decor** dated by the [holiday calendar](Features-Seasonal#-holidays): pumpkins, cobwebs, bats and a ghost
  drifting up the lift shaft every 70 s or so at Halloween; a lobby tree, gifts and bulbs at Christmas; lanterns and
  mandarins at Lunar New Year; heart balloons for Valentine's; and plain winter, spring, summer and autumn decor and bulb
  strands the rest of the year. It is all off when the theme names a skin without a holiday.
- An **LED ticker** over the lobby's reception scrolls the latest tool calls. Hover it for the list.
- **The street's GitHub life**: bot couriers walk to the engineers' doors on new events, emotes rise over their roofs
  (⬆ push, 💬 review, ✓ merged, ✚ opened), **mail for you** arrives in the lobby mailbox (click it to open your review
  requests), and the **Gazette stand** by the door flashes on a new headline (click it to read).
- **The tower's sounds** (with the ambience button on): what the people are doing, heard from the tower.

**Parameters and demos.** `?season=halloween|christmas|winter|spring|summer|autumn|lunar|valentine|none` forces a
season and `?date=YYYY-MM-DD` moves the day. `?demo=street` runs traffic and mail every 24 s, `?demo=gazette-stand`
flashes the stand, `?demo=ghost` sends the shaft ghost every 12 s, and `?demo=towersound` fills the café's games for a
minute so you can hear them.

---

## 🎨 Themes

**What it does.** The tower's skin: materials for the building and the city, a tint over the finished frame, and the
skin's own decor (neon and rain for cyberpunk, gears for steampunk, caustics and fish underwater, stars for space
station, grid paper for blueprint, four greens for Game Boy, and so on), plus the date's holiday. You pick it in
⚙ Settings → Look, with `--theme <name>` on the server, or `?theme=<name>` in the URL (which wins). Custom themes made in
the Look tab's editor are nine colours over a base skin. The **floor decorator** (part of this feature) styles a session
floor whose title matches one of your rules with wallpaper, carpet, plants and a prop.

**Demo.** `?demo=themes` cycles the skins every 8 s. The full list of skins, holidays and the editor is on
[Themes](Themes).

---

## 🧑 Avatar

![Your avatar at the CEO desk, with the pet on the sofa](images/avatar.png)

**What you see.** Your own character at the CEO desk, restyled: hair (short, long, bun, curly, bald, mohawk), hair
colour, suit (charcoal, navy, burgundy, forest, cream), skin tone 1 to 6, glasses (none, round, square), and a pet
(none, cat, dog, claudio) that naps in a basket by the sofa, now and then curls up on the sofa, and sits up when the
phone rings.

**How to set it.** ⚙ Settings → You, `--avatar "hair=bun,suit=navy,skin=3,pet=cat"` on the server, or `?avatar=...` in
the URL (which wins). Unset keys keep the default look.

**Interaction.** Hover the pet for its name and what it's doing; click it to give it a pat.

**Demo.** `?demo=avatar` cycles through looks in a close-up and shows the matching `--avatar` string.

---

## 🌅 Day and night

**What it does.** The real sun: sunrise and sunset from the weather data (or 06:30 and 18:30 when there is none),
dawn and dusk colours, the night tint, and the weather's gloom. It is shared with the tower's sky, the night pass that
lights the windows, and every feature's `glow`.

**Parameters.** `?time=HH:MM` sets the time of day and `?weather=<kind>` forces the weather.

**Network.** The weather comes from the server, which asks Open-Meteo for a coarse location taken from your time zone
(see [Privacy and Security](Privacy-and-Security)).

---

## 🔔 Notify

**What it does.** Alerts from the snapshot, by the 🔔 button in the toolbar, which cycles four modes (remembered per
browser): **sound only** (the default), **sound + notifications**, **notifications only**, **off**.
- When a session stops working and **waits for you**: a soft two-note chime, a toast and (if allowed) a desktop
  notification. At most once per session every 30 s.
- When a session **needs your permission or an answer**: an urgent three-note chime, a toast with what it's asking and a
  notification that stays until you act. At most once per session every 20 s.
- A bell and a toast when a session opens a **new PR**; toasts for **new medals**, **merges**, **review mail** and a
  **burst of tool errors** (three within a minute).

Desktop notifications are only shown while the page isn't focused; clicking one opens that session in its terminal.
Nothing fires for what was already there when the page loaded, or during a replay.

**Demos.** `?demo=wait` pings the first session, `?demo=attention` marks a session as needing you, `?demo=fame` hands
out invented medals every 9 s.

---

## 📟 Activity ticker

![The ACTIVITY card expanded](images/ticker.png)

**What it does.** The **ACTIVITY** card top-right, beside the toolbar: the latest tool calls across every session and
agent, newest on top. Collapsed it shows four, the older ones fading; a click expands the full feed in a taller
scrolling card (**Esc** or ▾ folds it). The tower keeps its fit clear of the collapsed card.

**Demo.** `?demo=activity` opens it expanded.

---

## 📜 Side panel

**What it does.** A subagent's (or a session's) transcript, docked right and followed live: it reloads every 2 s.
Open it by clicking a subagent, or shift-clicking a session. **Esc** closes it.

**Demos.** `?demo=panel` opens the first subagent's panel, `?demo=panel-session` the first session's. Under `--demo`
the panel opens but has no transcript to show.

---

## 🔊 Soundscape

**What it does.** The ambience button in the toolbar: **off** (the default), **low** or **high**, remembered per
browser. It owns the page's audio, started on your first click as browsers require. Every sound in the tower (the
ambience, a floor's close-up sounds from [floor sounds](Features-Life), the bug squash, the disco) goes through one bus
with a compressor, so the layers never get too loud together.

---

## 🧭 Navigator

![The help popover: what the colours mean and tips](images/navigator-help.png)

**What it does.** The session chips in the header (one per session, coloured by its state, with a 👥 count of its
subagents), the "Following … ✕" pill, and the **?** help popover, which explains the state colours and the main
gestures. What the chips do is wired by [interactions](#-interactions).

**Demo.** `?demo=help` opens the help popover.

---

## ⏪ Replay

**What it does.** "While you were away": the ⏪ button pauses live data and replays the office from your transcripts of
the last hours, sped up. A bar at the bottom has play/pause (**space**), speeds of 10×, 30×, 60× (the default) and 120×,
a window of 4, 8 (the default), 12 or 24 hours, a timeline with an activity density strip, and a clock. **Esc** or
"Back to live" returns to live data. Alerts and toasts are muted while it plays.

**Demos.** `?demo=replay` opens it an hour ago at 60×; `?demo=replay-back` also clicks "Back to live" after 6 s. The
replay reads real transcripts, so it has nothing to play under `--demo`.

---

## 📰 Gazette

![The Daily Gazette broadsheet](images/gazette.png)

**What it does.** Today's front page as a broadsheet: a headline story (for example "MERGE DAY: 8 PRs land on main"), a
lead paragraph written from the day's numbers, the PRs merged today, **By the numbers** (tool calls, tokens, PRs, commits,
sessions and agents), a CI corner, the weather and more. It opens from the newspaper stand on the street, the paper on
your desk, or the [blimp](Features-Outside#-blimp). **Esc** closes it.

**Data.** The server writes it from what it already gathered (sessions, the GitHub street, trophies, the weather) and
keeps the day's record in the temp folder, so a restart keeps the morning's news.

**Demo.** `?demo=gazette` opens it, with an invented paper if none is printed.

---

## 📸 Photo booth

**What it does.** The 📸 button saves a PNG of the current view to your Downloads folder. **Shift-click** (or
right-click → GIF) records a **10 s GIF**. Files are saved through the local server (so it works where browser
downloads don't) and revealed in your file manager.

**Demos.** `?demo=photo`, `?demo=gif` (a 3 s GIF) and `?demo=photomenu` are for tests. Saving needs the real server.

---

## ⚙ Settings

**What it does.** The ⚙ panel, in tabs: **You · Look · Features · Updates · Advanced · About**. Your name, look, theme,
the update check and the inactive-session window save to the server as you change them; switching tower features on or
off takes **Apply & reload**, since the tower starts them once. See [Settings](Settings) for every option.

**Demos.** `?demo=settings` (or `?settings=open`) opens it on the last tab; `?settings=<tab>` (`you`, `look`,
`features`…) on that tab; `?settings=editor` opens the custom theme editor.

---

## ⬆ Update

![The update card: new commits and how to update](images/update.png)

**What it does.** A ⬆ badge in the toolbar when the project's `main` branch has commits your checkout lacks. It opens a
card with the new commits and the commands to update (`git pull`, then restart). The page never pulls or runs anything
itself. "Dismiss until next version" hides it until `main` moves again.

**Network.** The server checks at most every 6 hours (plus **Check now** in Settings → Updates), with one
unauthenticated request to GitHub's compare API, only when this folder is a git clone of the project. It is the one
always-on item you can switch off: ⚙ Settings → Updates, or `"updateCheck": false`. See
[Privacy and Security](Privacy-and-Security).

**Demos.** `?demo=update` fakes three commits; `?update=open` opens the card.

---

## 💬 Toolbar tips

**What it does.** A label beside each toolbar button when you hover it or focus it with the keyboard, saying what it
does. It reads each button's `title`, so features keep setting `title` as usual.

---

## 📊 Report card

![Today's report card](images/report-card.png)

**What it does.** The 📊 button draws today's report card: a 1200×630 PNG sized for a chat or social preview, with a
snapshot of your tower, eight stat tiles (sessions, tool calls, subagents, PRs merged, deploys, spend, longest session,
top tool), a **moment of the day** (a new record, a lift-off, the most-retried command, an achievement or the biggest
tremor) and a **grade** from C to A+. Its colours follow your skin and the holiday. **Copy image** puts it on the
clipboard; **Download** saves it to Downloads.

**Demo.** `?demo=reportcard` opens the preview.

**Data.** Totals come from the server's count of today's transcripts, with fallbacks to the gazette, the street, deploys
and spend.
