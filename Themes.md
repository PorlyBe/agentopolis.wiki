# Themes

A theme is two things together: a **skin** (the building's materials, the street, a colour wash over the whole picture
and some decor of its own) and a **holiday** (seasonal decorations from the tower's calendar). You pick them on the
**Look** tab of [Settings](Settings#look), with `--theme` on the command line, or with `?theme=` in the URL.

![The cyberpunk skin: purple sky, neon blade signs on the elevator shaft and rain](images/themes-cyberpunk.png)

## Choosing a theme

| You choose | You get |
|---|---|
| `auto` (the default) | Classic, plus whatever holiday today's date falls in, plus the season's decor. |
| A skin, e.g. `noir` | That skin with **no** holiday or seasonal decor. |
| A holiday, e.g. `halloween` | Classic with that holiday's decor, whatever today's date: the tower's calendar is set to that holiday's day. |
| A mix, e.g. `cyberpunk+halloween` | That skin with that holiday. |
| `custom:<name>` | One of your own themes (see below), optionally `+` a holiday. |

Parts can be joined with `+`, a comma or a space, and case doesn't matter. A few aliases work too: `xmas`
(christmas), `sakura` or `cherryblossom` (hanami), `new-year` (newyear), `valentines` (valentine), `space`
(space-station), `winter` (winter-cabin) and `gb` (gameboy). The panel and the settings file refuse an unknown name
with a message saying which part wasn't recognised; elsewhere unknown parts are simply ignored.

Where it comes from, highest first: `?theme=` in the URL (this page only, nothing saved), then the panel's saved value,
then `--theme`, then `auto`.

## The skins

All thirteen, as `options.js` lists them:

| Skin | Name | What it looks like |
|---|---|---|
| Classic | `classic` | The default building, untinted. |
| Cyberpunk | `cyberpunk` | Purple night palette, neon tubes up the wall and along the roof, blade signs off the shaft reflected in a wet road, and rain all the time. |
| Cottage | `cottage` | Warm wood and cream, ivy climbing between the floors, lantern sconces that glow at night, flower boxes at the lobby. |
| Brutalist | `brutalist` | Desaturated grey concrete with formwork lines and tie holes. |
| Synthwave | `synthwave` | A slatted sun behind the skyline, a scrolling grid floor under the street, neon round the silhouettes. |
| Noir | `noir` | Everything grey except one red sign, light through venetian blinds, a soft rain. |
| Underwater | `underwater` | Rippling caustics, rising bubbles, fish over the street and kelp along it. |
| Space station | `space-station` | Stars and a ringed planet for a sky, a panelled hull with blinking lights, a docking deck for a street. |
| Game Boy | `gameboy` | The whole picture reduced to four greens. |
| Blueprint | `blueprint` | Grid paper for a sky, white line art over blue, dimension marks beside the tower. |
| Steampunk | `steampunk` | A warm sepia wash, meshing gears up the facade and a copper steam pipe beside the shaft. |
| Winter cabin | `winter-cabin` | Snow on every roof and ledge, icicles under them, and falling snow. |
| Candy | `candy` | Pastels, sprinkles on the floor slabs and lollipop street lamps. |

### Sky and weather per skin

Normally the sky follows the real sun and the real weather for your area (sunrise, sunset, clouds, rain, snow, fog),
and heavy weather dims the light a little. Some skins change that:

| Skins | Sky and weather |
|---|---|
| Underwater, Space station, Blueprint | They paint their own sky, so there's no sun, moon, stars, clouds or weather, and the real weather never dims the light. |
| Cyberpunk, Noir | They always draw their own rain, so real rain isn't drawn a second time. |
| Winter cabin | It always draws its own snow, so real snow isn't drawn a second time. |
| All the others | The real sky and weather. |

To preview weather or time of day, add `?weather=<kind>` (`clear`, `clouds`, `rain`, `drizzle`, `storm`, `snow`,
`fog`) or `?time=HH:MM` to the URL.

## Holidays

The calendar has ten holidays. With `auto` the one today falls in shows up by itself; or pick one in the **Holiday
decor** menu (it's disabled while **Auto** is selected, because Auto already follows the date).

| Key | Holiday | When (inclusive) |
|---|---|---|
| `newyear` | New Year · Shōgatsu 🎍 | 31 Dec to 7 Jan |
| `valentine` | Valentine's Day 💝 | 8 to 14 Feb |
| `lunar` | Lunar New Year 🧧 | from 3 days before to 14 days after the date, which changes each year |
| `hanami` | Hanami, cherry blossoms 🌸 | 25 Mar to 10 Apr |
| `goldenweek` | Golden Week · Kodomo no Hi 🎏 | 29 Apr to 5 May |
| `tanabata` | Tanabata, the star festival 🎋 | 1 to 7 Jul |
| `obon` | Obon 🏮 | 13 to 16 Aug |
| `tsukimi` | Tsukimi, moon viewing 🎑 | 2 days either side of the date, which changes each year |
| `halloween` | Halloween 🎃 | 10 Oct to 1 Nov |
| `christmas` | Christmas 🎄 | 1 to 26 Dec |

What you'll see: pumpkins and orange and purple bulbs for Halloween; a lobby tree, gifts, coloured lights and snow for
Christmas; red lanterns and mandarins for Lunar New Year; heart balloons for Valentine's; kadomatsu at the door and
fireworks over the roof around midnight for New Year; petals down the facade for hanami; carp streamers on the sidewalk
for Golden Week; a wish bamboo in the lobby for Tanabata; paper lanterns for Obon; and the harvest moon with dango and
pampas grass for Tsukimi.

Outside a holiday, `auto` still decorates for the season: winter (December to February), spring (March to May),
summer (June to August) or autumn (September to November). Picking a skin without a holiday turns both the holiday
and the seasonal decor off.

To preview: `?date=2026-12-25` makes the tower live on that day, `?season=<name>` forces one season's decor
(`halloween`, `christmas`, `winter`, `spring`, `summer`, `autumn`, `lunar`, `valentine` or `none`), and
`?demo=holidays` cycles through them. See [Seasonal](Features-Seasonal) and [Demos](Demos).

## Make your own theme

![The custom theme editor: a name, a "Start from" skin, nine colours, and Save, Export, Cancel and Import](images/themes-editor.png)

1. On the Look tab, select the skin you want to start from, then click **＋ Custom…**. The editor opens with that
   skin's colours and a free name like "my classic".
2. Change any of the nine colours: **Sky**, **Horizon**, **Night sky**, **Skyline**, **Facade**, **Floor walls**,
   **Slabs**, **Street** and **Accent / neon**. The tower behind the panel updates live as you go.
3. **Start from** with **Duplicate** copies the colours of another skin or custom theme into the editor. The theme
   keeps the decor, sky and weather behaviour of the skin it is based on.
4. Click **Save**. The theme is added to the grid and selected (with the holiday from the menu, if you picked one).
   **Cancel** throws the edit away and the tower goes back to the saved theme.

Rules: a name is 1 to 24 characters of lowercase letters, digits, spaces and `-`, and must be unique; you can keep up
to 12 custom themes. In `--theme` or `?theme=` a custom theme is `custom:` plus its name with spaces turned into
hyphens, e.g. `custom:my-classic`.

A custom theme uses its base skin's decor, but **not** its colour wash, so your nine colours show as you picked them.
Game Boy is the exception: a theme based on it is still drawn in four greens.

To change a saved theme, select it and click **Edit this theme**. **Delete** removes it; if it was the active theme,
the tower goes back to Auto.

### Export and import

- **Export** puts the theme's JSON in the box under the editor and copies it to your clipboard. It looks like
  `{"agentopolisTheme":1,"name":"harbour","base":"classic","colours":{"sky":"#5a8ac8", …}}`, with all nine colours as
  `#rrggbb`.
- To use one someone sent you, paste it into the same box and click **Import**. It opens in the editor (with a new
  name if yours already has one by that name); click **Save** to keep it.

## Floor decorator

The **Floor decorator** at the bottom of the Look tab styles a session's floor by its title, so you can tell your
projects apart at a glance.

- **Add rule** adds a row with a title pattern and four menus: **Wallpaper**, **Carpet**, **Plants** and **Props**.
- The pattern matches the **whole** title, ignoring case, and `*` is the only wildcard. So `*api*` matches any title
  containing "api", `release*` matches titles that start with "release", and `api` alone matches only a title that is
  exactly "api".
- **The first matching rule wins.** Use ↑ to move a rule up and ✕ to remove it.
- Up to 20 rules; a pattern is 1 to 40 characters and can't contain `? [ ] { } ( ) \ | ^ $ +`.
- Rules save as you edit them and apply only to session floors.

| Menu | Options |
|---|---|
| Wallpaper | none, mint stripes, blush dots, brick, oak panels, navy grid, sky |
| Carpet | none, blue, green, red, grey, sand, purple |
| Plants | none, ferns, cacti, flowers, bonsai |
| Props | none, racks, moodboards, whiteboards, bookshelves, trophies |

## Demos

- `?demo=themes` cycles through every skin, every holiday and a few mixes, eight seconds each, with a label.
- `?theme=<name>` shows any theme without saving it.
- `?settings=editor` opens the custom theme editor.
