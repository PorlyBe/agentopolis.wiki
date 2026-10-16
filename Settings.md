# Settings

Click **⚙** at the bottom of the toolbar to open the Settings panel. It has six tabs: **You**, **Look**, **Features**,
**Updates**, **Advanced** and **About**. Most changes save on their own as you make them (you'll see a short "Saved"
toast) and show on the tower within a couple of seconds, with no restart. The one exception is switching features on
or off, which needs **Apply & reload**.

`Esc`, the ✕ or a click outside the panel closes it. The panel remembers which tab you had open last (per browser).

## Where settings are saved

| Running | Saved to |
|---|---|
| Normally | `~/.agentopolis/settings.json` (the panel's footer shows the path) |
| With `--demo` | Nowhere. Settings last until the server stops. |

The file is written by the server, and only the page itself can ask it to change (see
[Privacy and Security](Privacy-and-Security)). You can edit the file by hand while the server is stopped; on start it
keeps only the values that pass the same checks the panel uses, and ignores the rest.

### Which value wins

For every setting the order is:

```
saved in the panel  >  command-line flag  >  built-in default
```

So `--name Ada` sets your name only until you type a different one in the panel. **Reset all to defaults** (on the
Advanced tab) removes the saved values, and the flags' values come back.

Two URL parameters override the panel **for that page only**, without saving anything: `?theme=<name>` and
`?avatar=<look>`. When one is in the address, the panel shows a note saying so.

## You

| Control | What it does | Setting |
|---|---|---|
| **Name on the CEO office** | Your name, 1 to 40 characters. An empty name isn't saved. | `name` (flag `--name`) |
| **Hair, Hair colour, Suit, Skin, Glasses, Pet** | Your character in the CEO office, with a live preview beside the menus. | `avatar` (flag `--avatar`) |

The choices are:

| Part | Options |
|---|---|
| Hair | short, long, bun, curly, bald, mohawk |
| Hair colour | brown, black, blonde, red, grey, white, pink, blue |
| Suit | charcoal, navy, burgundy, forest, cream |
| Skin | tones 1 to 6 |
| Glasses | none, round, square |
| Pet | none, cat, dog, claudio (it naps in a basket by the sofa) |

On the command line or the URL a look is written as `key=value` pairs, e.g.
`"hair=bun,haircolour=red,suit=navy,skin=3,glasses=round,pet=cat"`. Any part you leave out keeps the default (short
brown hair, a charcoal suit, skin tone 2, no glasses, no pet).

## Look

The Look tab holds three things. Each is covered in detail on [Themes](Themes).

| Control | What it does | Setting |
|---|---|---|
| **Theme grid** | Pick **Auto** or one of the thirteen skins, each with a small postcard preview. Your custom themes appear here too. | `theme` (flag `--theme`) |
| **Custom…** | Opens the theme editor, starting from the selected skin. | `customThemes` |
| **Edit this theme** | Shown when a custom theme is selected. | `customThemes` |
| **Holiday decor** | Adds a holiday's decorations to the chosen skin, or "No holiday". Disabled for Auto, which follows the calendar. | part of `theme` |
| **Floor decorator** | Rules that style a session's floor by its title. | `floorRules` |

![The Look tab: the theme grid with Auto selected, the holiday menu and the floor decorator](images/settings-look.png)

## Features

![The Features tab: six groups, each with a count and an "all" switch](images/settings-features.png)

Every optional feature of the tower has a switch here, in six groups:

| Group | Feature page |
|---|---|
| Work signals | [Work features](Features-Work) |
| Office life | [Life](Features-Life) |
| GitHub | [GitHub](Features-GitHub) |
| Outside & city | [Outside](Features-Outside) |
| Fun | [Fun](Features-Fun) |
| Seasonal | [Seasonal](Features-Seasonal) |

- Click a group to expand it. Each feature shows its name and a one-line description.
- The **all** checkbox switches a whole group.
- The **Filter features…** box searches names, descriptions and group names.
- Changes are staged: a dot appears on the tab, and the **Apply & reload** bar appears. Tower features start once
  when the page loads, so applying saves the list and reloads the page.

Switching a feature off does more than hide it: for most features that have server-side work, that work stops too
(for example, no price requests while the billboard is off, and no ghost-annex file while the annex is off). Features with no switch are listed on [Always on](Features-Always-On). The saved value is
`disabled`, the list of features that are off.

## Updates

| Control | What it does | Setting |
|---|---|---|
| **Check GitHub for new versions** | On by default. Every 6 hours the server makes one request to the GitHub API to see whether `main` has commits your checkout doesn't. It only tells you; nothing is downloaded. | `updateCheck` |
| **Check now** | Checks straight away (at most once a minute). | |

Below the button a line reports the last result, such as "Up to date with main." or "3 new commits on main". The
possible results are explained on [Updating and Troubleshooting](Updating-and-Troubleshooting#the-update-notifier).
In the demo the check never runs.

## Advanced

| Control | What it does | Setting |
|---|---|---|
| **Minutes an inactive session keeps its floor** | A running session with no activity for longer than this loses its floor until it does something again. 5 to 240 minutes. | `windowMin` (flag `--window-min`) |
| **Reset all to defaults** | Click twice (the button asks "Sure?") to remove every saved value: name, look, theme, custom themes, floor rules, features and the rest. Flags then apply again. | all |

## About

The credit line, an **Open on GitHub** button for the project, and optional tip addresses with **Copy** buttons. The
"♥ support" link at the bottom of the **?** help popover opens this tab.

## Opening a tab from the URL

| URL | Opens |
|---|---|
| `?settings=you` (or `look`, `features`, `updates`, `advanced`, `about`) | The panel on that tab. |
| `?settings=open` | The panel on the last tab you used. |
| `?settings=editor` | The Look tab with the custom theme editor already open. |
| `?demo=settings` | Same as `?settings=open`. |

More URL parameters are listed on [Demos](Demos).

## The settings file

A saved file might look like this (every key is optional):

```json
{
 "name": "Ada",
 "theme": "cyberpunk+halloween",
 "avatar": "hair=bun,haircolour=red,suit=navy",
 "disabled": ["price-billboard", "cat-chaos"],
 "windowMin": 45,
 "updateCheck": true,
 "customThemes": [],
 "floorRules": [{ "pattern": "*api*", "wallpaper": "navy-grid", "carpet": "blue", "plants": "ferns", "props": "racks" }]
}
```
