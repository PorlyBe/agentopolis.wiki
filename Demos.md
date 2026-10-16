# Demos

Most of what happens in the tower depends on something real: a stuck tool call, a failing CI run, a Friday evening.
So you don't have to wait for it, every feature can be played on demand by adding `?demo=<name>` to the URL.

```
http://127.0.0.1:4747/?demo=printerjam
```

- Demos work on the demo server (`npm run demo`) and on your real one. They fake their data inside the page, usually
  on top of whatever sessions are on screen, and many fly the camera to the right spot.
- You can combine several: `?demo=meeting&demo=towerlife`. The hash form works too: `#demo=gazette`.
- Not the same as `--demo`. The `--demo` **server flag** replaces your real sessions with an invented office; `?demo=`
  is a **page parameter** that plays one feature.

## Every demo

Every name below was checked against the code. The last column says which page describes the feature.

### Work signals

| `?demo=` | What it shows | Page |
|---|---|---|
| `tasks` | Task boards with made-up tasks on each floor. | [Work features](Features-Work) |
| `bugs` | Bug critters crawling a floor, as for recent tool errors. | [Work features](Features-Work) |
| `building` | A session in the orange "building" state with a background job. | [Work features](Features-Work) |
| `handoff` | Every 30 s, three made-up subagents finish and hand a folder over at the session's desk. | [Work features](Features-Work) |
| `mess` | The first floor gets messier as its context fills over about 20 s, then a compaction tidies it. | [Work features](Features-Work) |
| `memoryarchive` | The records room filing writes to a CLAUDE.md, rule, skill or memory file. | [Work features](Features-Work) |
| `courtroom` | A review turning the meeting room into a court with a verdict. | [Work features](Features-Work) |
| `smokestack` | The roof chimney at low, medium and high token rates. | [Work features](Features-Work) |
| `stormcloud` | A rain cloud over a floor after grumpy prompts, until a thanks. | [Work features](Features-Work) |
| `groundhog` | A character walking in circles, retrying the same failing call. | [Work features](Features-Work) |
| `printerjam` | The copier jamming on a tool call that's been silent for minutes. | [Work features](Features-Work) |
| `library` | A book coming off the shelf as a skill loads. | [Work features](Features-Work) |
| `testlab` | Test-suite flasks bubbling green or red. | [Work features](Features-Work) |
| `planwhiteboard` | Plan mode sketching on a whiteboard. | [Work features](Features-Work) |
| `phonebooth` | The phone booth lighting up while a browser is driven. | [Work features](Features-Work) |
| `drones` | Package downloads arriving by drone. | [Work features](Features-Work) |
| `ittech` | An IT technician fixing a failing tool server. | [Work features](Features-Work) |
| `tugofwar` | A merge conflict as a tug of war. | [Work features](Features-Work) |
| `seismograph` | A destructive command shaking its floor and drawing on the lobby seismograph. | [Work features](Features-Work) |
| `windowcleaner` | The window-cleaning gondola, as when a formatter runs. | [Work features](Features-Work) |
| `helipad` | Remote and cloud work leaving by helicopter. | [Work features](Features-Work) |
| `interofficemail` | Agent-to-agent messages flying through a pneumatic tube. | [Work features](Features-Work) |
| `commitstamps` | Commits stamping sheets into a desk's OUT tray. | [Work features](Features-Work) |
| `vending` | The vending machine breaking while the API is overloaded. | [Work features](Features-Work) |
| `securitydesk` | The guard stamping DENIED on blocked actions. | [Work features](Features-Work) |

### Office life

| `?demo=` | What it shows | Page |
|---|---|---|
| `moveinout` | Floors built with scaffolding and moved out with boxes. | [Life](Features-Life) |
| `waitingline` (or `waitline`) | Sessions queueing at your desk. | [Life](Features-Life) |
| `walkabout` | You walking down to a floor as you send it a prompt. | [Life](Features-Life) |
| `expresselevator` | The second glass elevator opening for a long queue. | [Life](Features-Life) |
| `ghostannex` | Today's closed sessions as a translucent side wing. | [Life](Features-Life) |
| `ivywear` | Ivy and plaque patina at different session ages. | [Life](Features-Life) |
| `readablemonitors` | Monitors you can read up close: the live command, file or diff line. | [Life](Features-Life) |
| `floorsounds` | A floor's own sounds as you zoom in (turn the sound on). | [Life](Features-Life) |
| `catchaos` | The stray cat making mischief on a quiet floor. | [Life](Features-Life) |
| `milestonecake` | A cake for 100, 500 or 1000 tool calls. | [Life](Features-Life) |
| `timeclock` | The punch clock with each session's hours. | [Life](Features-Life) |
| `standup` | The 10:00 stand-up in the meeting room. | [Life](Features-Life) |
| `lunchrush` | Idle characters heading to the café at noon. | [Life](Features-Life) |
| `screensaver` | The office dimming after you've been away. | [Life](Features-Life) |
| `lostfound` | A crate per worktree nobody works in. | [Life](Features-Life) |
| `hallofrecords` | The trophy case of all-time bests. | [Life](Features-Life) |
| `windowheatmap` | Windows charting today's activity at night. | [Life](Features-Life) |
| `parkinggarage` | A car per session, by model. | [Life](Features-Life) |
| `uniforms` | Hats following the language being edited. | [Life](Features-Life) |
| `wardrobe` | Outfits following the model. | [Life](Features-Life) |

### GitHub

| `?demo=` | What it shows | Page |
|---|---|---|
| `myprs` | Your open PRs on the board in your office. | [GitHub](Features-GitHub) |
| `postroom` | The post room's parcels, one per open PR. | [GitHub](Features-GitHub) |
| `mergestamp` | A MERGED stamp dropping on a parcel. | [GitHub](Features-GitHub) |
| `reviewervisits` | Reviewers walking over to pin notes on your floor. | [GitHub](Features-GitHub) |
| `cisubway` | CI runs as metro trains under the street. | [GitHub](Features-GitHub) |
| `branchmetro` | The metro map of your branches on the subway wall. | [GitHub](Features-GitHub) |
| `deployrocket` (or `rocket`) | A deploy launching from the roof. | [GitHub](Features-GitHub) |
| `firedrill` | A fire drill for a red default branch. | [GitHub](Features-GitHub) |
| `releaseparty` | The ribbon and banner after a release. | [GitHub](Features-GitHub) |
| `refactorcrane` | A crane on a floor with a big diff. | [GitHub](Features-GitHub) |
| `towerfire` | Teammates' buildings with failed CI (on fire) and a running build. | [GitHub](Features-GitHub) |

### Outside, Fun and Seasonal

| `?demo=` | What it shows | Page |
|---|---|---|
| `skylinetowers` | Other repos as distant towers. | [Outside](Features-Outside) |
| `blimp` | The blimp towing a headline. | [Outside](Features-Outside) |
| `pricebillboard` | The price billboard on the roof. | [Outside](Features-Outside) |
| `directormode` | Director mode on, with shorter holds. | [Fun](Features-Fun) |
| `agentxp` | Subagent types levelling up, and the ranks board. | [Fun](Features-Fun) |
| `bugsquash` | Bug critters to click and squash, with high scores. | [Fun](Features-Fun) |
| `eastereggs` | One of the hidden surprises. | [Fun](Features-Fun) |
| `tamagotchiplant` | The office plant growing through every stage, wilting, then being watered again. | [Fun](Features-Fun) |
| `holidays` | Cycles through the holidays, 12 s each. | [Seasonal](Features-Seasonal) |
| `fridaydrinks` | Drinks on the roof. | [Seasonal](Features-Seasonal) |
| `ghost` | The Halloween ghost drifting up the elevator shaft every 12 s (while Halloween decor is showing). | [Seasonal](Features-Seasonal) |

### The tower itself

| `?demo=` | What it shows | Page |
|---|---|---|
| `towerlife` | Sends everyone on breaks, so the café, lounge and roof fill up. | [Always on](Features-Always-On) |
| `meeting` | A session presenting a question at the meeting room whiteboard. Pair with `towerlife`. | [Always on](Features-Always-On) |
| `chatter` | Chat emotes over people on a break. Pair with `towerlife`. | [Always on](Features-Always-On) |
| `pizza` | The pizza courier for a big workflow run. | [Always on](Features-Always-On) |
| `pets` | The office dog and cat. Pair with `towerlife`. | [Always on](Features-Always-On) |
| `ceo` | Fakes the CEO office's wall of fame, TV, trophies, inbox and Gazette, and flies there. | [Always on](Features-Always-On) |
| `print` | The lobby's commit printer printing a fake commit. | [Always on](Features-Always-On) |
| `deskkit` | Fake desk items everywhere: context gauges, coin jars, medals, rising spend. | [Always on](Features-Always-On) |
| `deskpr` | A PR, then a commit, on the first floor's plaque and desk. | [Always on](Features-Always-On) |
| `deskjanitor` | A compaction on the first floor, and the janitor who sweeps up. | [Always on](Features-Always-On) |
| `deskwilt` | Desk plants cycling through their wilt stages. | [Always on](Features-Always-On) |
| `street` | Street traffic and mail for you, every 24 s. | [Always on](Features-Always-On) |
| `gazette-stand` | The newspaper stand on a new headline. | [Always on](Features-Always-On) |
| `towersound` | Fills the café's games for a minute, so you can hear them (turn the sound on). | [Always on](Features-Always-On) |
| `attention` | Marks a session as needing you: red plaque, ringing phone. | [Always on](Features-Always-On) |
| `wait` | Plays the your-turn alert for the first session, as when it finishes and waits for you. | [Always on](Features-Always-On) |
| `fame` | New medals being announced, one every 9 s. | [Always on](Features-Always-On) |
| `towerpanel` | Opens the first subagent's transcript in the side panel. | [Always on](Features-Always-On) |
| `towerfollow` | Follows a working subagent. | [Always on](Features-Always-On) |
| `towerchip` | Hovers the first header chip and flies to its floor. | [Always on](Features-Always-On) |
| `towermap` | Zooms in so the tower map shows. | [Always on](Features-Always-On) |

### The page around it

| `?demo=` | What it shows | Page |
|---|---|---|
| `activity` | The Activity card, expanded. | [Always on](Features-Always-On) |
| `help` | The **?** help popover. | [Getting Started](Getting-Started#what-the-colours-mean) |
| `panel` | The side panel on the first subagent of a session. | [Always on](Features-Always-On) |
| `panel-session` | The side panel on a session. | [Always on](Features-Always-On) |
| `replay` | Replay, started an hour ago at 60× speed. | [Always on](Features-Always-On) |
| `replay-back` | The same, then "Back to live" after 6 s. | [Always on](Features-Always-On) |
| `gazette` | The Gazette broadsheet (a fake paper if none is printed yet). | [Always on](Features-Always-On) |
| `photo` | The photo booth taking a PNG. | [Always on](Features-Always-On) |
| `gif` | The photo booth recording a short GIF (3 s; `&seconds=<n>` sets the length, up to the normal 10 s). | [Always on](Features-Always-On) |
| `photomenu` | The photo booth's menu. | [Always on](Features-Always-On) |
| `reportcard` | The daily report card preview. | [Always on](Features-Always-On) |
| `update` | The ⬆ update button with three made-up commits. | [Updating and Troubleshooting](Updating-and-Troubleshooting) |
| `settings` | The Settings panel. | [Settings](Settings) |
| `themes` | Cycles every skin and holiday, 8 s each. | [Themes](Themes) |
| `avatar` | Cycles your character through different looks, close up. | [Settings](Settings#you) |

`panel` and `panel-session` are read from the first `demo` value in the query, so put them first (or alone). The
`photo` and `gif` demos really save their image into `~/Downloads` when run against your own server; the demo
server refuses the save.

## Other URL parameters

These work alongside `?demo=` or on their own. None of them is saved.

| Parameter | What it does |
|---|---|
| `towerzoom=<n>` | Start zoomed in at `n` (up to 8), centred on a floor. `towerzoom=min` shows the whole street. |
| `towerat=<i>` | With `towerzoom`, which floor to centre on, by index from the bottom: 0 server room, 1 post room, 2 lobby (the default), 3 café, 4 the first session floor, and so on up. |
| `towerx=<x>` | With `towerzoom`, the horizontal centre in world pixels (default 250, the middle of the floor; the tower's left wall is 0). |
| `director=1` / `director=0` | Start with director mode on (for a kiosk or TV), or force it off. Otherwise the last choice in this browser is used. |
| `settings=<tab>` | Open Settings on a tab: `you`, `look`, `features`, `updates`, `advanced`, `about`; `open` for the last tab; `editor` for the theme editor. |
| `update=open` | Open the update card (when an update is available). |
| `theme=<name>` | Use a theme on this page only, e.g. `theme=noir+christmas`. See [Themes](Themes). |
| `avatar=<look>` | Use a look on this page only, e.g. `avatar=hair=bun,suit=navy`. |
| `date=YYYY-MM-DD` | Make the tower live on that day (holidays and seasons follow it). |
| `time=HH:MM` | Fix the time of day, for the sky, the night lights and the punch clock. |
| `season=<name>` | Force one season's decor: `halloween`, `christmas`, `winter`, `spring`, `summer`, `autumn`, `lunar`, `valentine` or `none`. |
| `weather=<kind>` | Force the weather: `clear`, `clouds`, `rain`, `drizzle`, `storm`, `snow` or `fog`. |

Most demos fly the camera to their feature; adding `towerzoom` stops that, so you can frame the shot yourself. A few
demos also take their own zoom level: `dronezoom` (drones), `ghzoom` (groundhog), `hpzoom` (helipad), `itzoom`
(IT technician), `pjzoom` (printer jam), `sgzoom` (seismograph) and `tugzoom` (tug of war).

Some examples:

```
?demo=towerlife&towerzoom=3&towerat=3          the café and lounge at lunch-break density
?theme=synthwave&time=22:00                     synthwave at night
?date=2026-12-24                                Christmas Eve
?towerzoom=min&demo=towerfire                   the whole street, with fires
?director=1                                     a TV display
```
