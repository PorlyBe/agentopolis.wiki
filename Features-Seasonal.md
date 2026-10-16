# Seasonal features

Two features follow the calendar rather than your work: holiday decor that comes and goes with the date (from New
Year's fireworks to Tanabata's wish bamboo), and drinks on the roof on Friday evenings with a chalkboard of the week's
tally. Both live under ⚙ Settings → Features → **Seasonal** (see [Settings](Settings)). Neither makes any network call.
The tower also has year-round seasonal decor (winter snow, spring and autumn colours) that is part of the always-on
[ambience](Features-Always-On#-ambience); the theme you pick decides whether any of it shows (see [Themes](Themes)).

| Feature | What it shows | Demo |
|---|---|---|
| [🎍 Holidays](#-holidays) | Holiday decor from the calendar: New Year, hanami, Golden Week, Tanabata, Obon, Tsukimi and more | `?demo=holidays` |
| [🍻 Friday drinks](#-friday-drinks) | String lights, a cooler and idle characters on the roof from 17:00 on Fridays, with the week's tally | `?demo=fridaydrinks` |

---

## 🎍 Holidays

![Hanami: a cherry tree in the lobby and petals down the facade](images/holidays-hanami.png)

**What you see.** Decor for the holiday the date falls in. The calendar (it includes the Japanese festival year) is:

| Holiday | When (inclusive) | Decor drawn by this feature |
|---|---|---|
| 🎍 New Year · Shōgatsu | 31 Dec – 7 Jan | Two kadomatsu (bamboo and pine) by the street door, a shimenawa rope over it, and fireworks over the roof from 23:50 on 31 Dec to 00:30 on 1 Jan |
| 💝 Valentine's Day | 8 – 14 Feb | (drawn by the ambience: heart balloons and pink strands) |
| 🧧 Lunar New Year | from 3 days before to 14 days after the date (a table of dates for 2025–2032) | (drawn by the ambience: red lanterns and mandarins) |
| 🌸 Hanami · cherry blossoms | 25 Mar – 10 Apr | A cherry tree in the lobby and 140 petals drifting down the facade |
| 🎏 Golden Week · Kodomo no Hi | 29 Apr – 5 May | Koinobori carp streamers on a pole on the sidewalk |
| 🎋 Tanabata · star festival | 1 – 7 Jul | A wish bamboo hung with paper slips in the lobby, streamers off the awning |
| 🏮 Obon | 13 – 16 Aug | Paper lanterns along the roof and the awning, glowing at night |
| 🎑 Tsukimi · moon viewing | 2 days either side of the date (a table for 2025–2032) | Pampas grass and dango in the lobby, a big harvest moon behind the tower at night |
| 🎃 Halloween | 10 Oct – 1 Nov | (drawn by the ambience: pumpkins, cobwebs, bats round the roof, a ghost up the lift shaft) |
| 🎄 Christmas | 1 – 26 Dec | A wreath on the street door (the ambience adds the lobby tree, gifts and coloured bulbs) |

![Tanabata: the wish bamboo in the lobby and streamers off the awning](images/holidays-tanabata.png)

![New Year: fireworks over the roof just after midnight](images/holidays-newyear.png)

Halloween, Christmas, Lunar New Year and Valentine's Day keep their main decor in the always-on ambience, which also
draws the plain seasons (winter snow on the awning and rooftops, spring, summer and autumn colours on the bulb
strands) the rest of the year. This feature draws everything else, plus the hover card.

**What triggers it.** The local date. With the theme on `auto`, the classic skin gets the date's holiday. A theme can
pin a holiday instead (`cyberpunk+halloween`, or just `tanabata` for classic plus Tanabata), and a theme that names a
skin without a holiday turns holiday *and* seasonal decor off. See [Themes](Themes).

Three URL parameters help preview it:
- `?date=YYYY-MM-DD` makes the tower live on that day (at the real time of day). New Year's fireworks always play
  under `?date=`.
- `?time=HH:MM` sets the time of day (it also moves the sun, see [Day and night](Features-Always-On#-day-and-night)).
- `?season=halloween|christmas|winter|spring|summer|autumn|lunar|valentine|none` forces the ambience's seasonal decor.

**Interaction.** **Hover** the decor (the lobby piece, the door's kadomatsu, the carp pole, the Tanabata streamers) for
the holiday's name, its dates this year and the whole calendar.

**Demo.** `?demo=holidays` cycles through nine dates, one every **12 s** (31 Dec, 14 Feb, 31 Mar, 3 May, 7 Jul, 14 Aug,
25 Sep, 31 Oct, 24 Dec), with a caption top-left naming the holiday and the date. Fireworks play whenever it is on
New Year.

**Network.** None.

**What switching it off does.** It stops this feature's decor: New Year, hanami, Golden Week, Tanabata, Obon and
Tsukimi, the Christmas wreath, and the hover card. The calendar itself stays (the ambience and the theme read it), so
Halloween, Christmas, Lunar New Year and Valentine's decor from the ambience still show. To turn every bit of holiday
and seasonal decor off, pick a theme that names a skin, for example `classic` instead of `auto`.

---

## 🍻 Friday drinks

![Friday drinks on the roof: string lights and the week's chalkboard](images/friday-drinks.png)

**What you see.** From **17:00 local time on Fridays** (until midnight) the roof terrace gets a string of bulbs
between a pole and the railing, a cooler with bottles in ice, and a chalkboard. Idle characters go up for a drink: up
to seven of them stand at fixed spots on the roof holding a glass, and now and then raise it for a cheers. At night the
bulbs glow; a few blink in turn.

The chalkboard is the week's tally, since Monday 00:00 local:
- **PRs merged** (from the trophy cabinet's GitHub data; `?` when `gh` is unavailable),
- **commits** made this week (each successful `git commit` a session ran, once per printed hash),
- **workflows** run this week,
- today's **cheapest** and **priciest** session, by estimated spend.

**What triggers it.** The clock (Friday, 17:00 or later). Every 1.5 s the feature looks for idle people (state `idle`,
not leaving, not already steered by another feature, not in a meeting) and sends **at most two at a time**, so the
elevator isn't swamped. Anyone who starts working again, or leaves, is released back to their desk. At midnight
everyone goes home.

**Interaction.**
- **Hover** the chalkboard for the full tally with session titles.
- **Hover** the cooler to see how many are up on the roof.
- The chalk text appears on the board once you are zoomed in far enough to read it.

**Demo.** `?demo=fridaydrinks` makes it Friday evening, sets every other session and its subagents idle so people go
up, and fills the board with invented numbers until the real tally is ready. It doesn't move the camera; try
`?demo=fridaydrinks&towerzoom=4&towerat=11&towerx=200` (the roof's index depends on how many sessions there are).

**Network and data.** No network call of its own. The server tallies the week from data it already has: merged PRs
from the trophy cabinet feed (GitHub, through `gh`), commits from its crawl of the week's transcripts, workflow runs
from the `workflows/*.json` files of sessions touched since Monday, and spend from the cost estimate. Switching the
feature off stops the drawing and skips its server-side tally (it lists the week's workflow files at most once a
minute).
