# Agentopolis

**A living pixel-art skyscraper of your Claude Code sessions.**

Every Claude Code session you have open gets its own floor. Its subagents and workflow agents walk in through the
lobby, ride the glass elevator up and sit down at the spare desks. You can watch them work, take coffee breaks, get
stuck, celebrate, and queue outside your office when they need you. If you have the GitHub CLI signed in, your
teammates' open pull requests line the street as neighbouring buildings, and a failing CI run sets them on fire.

![The tower in the demo: five session floors, the café, lobby, post room and server room, with the street either side](images/home-hero.png)

Agentopolis is a **read-only window** onto `~/.claude`. It installs no hooks, changes no settings and runs no agents.
It is a plain Node 24 server with no dependencies, plus a canvas page you open in your browser. Everything stays on
your machine: see [Privacy and Security](Privacy-and-Security).

## Start here

**Using it**

- [Getting Started](Getting-Started): what you need, how to run it, a tour of the building, what the colours mean and
  how to move around.
- [Settings](Settings): every tab of the ⚙ panel, and where your choices are saved.
- [Themes](Themes): the thirteen skins, holidays, making your own theme and styling floors by session title.
- [Demos](Demos): `?demo=` and the other URL parameters, so you can see any feature without waiting for it.
- [Updating and Troubleshooting](Updating-and-Troubleshooting): staying up to date and fixing common problems.
- [Privacy and Security](Privacy-and-Security): what it reads, what it writes, and every request it makes.

**What's in the building**

- [Work features](Features-Work): signals from what your sessions are doing (printer jams, test flasks, the
  seismograph and more).
- [Life](Features-Life): office life (move-ins, the waiting line, stand-ups, lunch, the screensaver).
- [GitHub](Features-GitHub): the post room, CI subway, deploy rockets, fire drills and your PR board.
- [Outside](Features-Outside): the skyline, the blimp and the price billboard.
- [Seasonal](Features-Seasonal): holidays and Friday drinks.
- [Fun](Features-Fun): director mode, agent levels, bug squashing and a few secrets.
- [Always on](Features-Always-On): the parts with no switch, such as the CEO office, desks, the side panel and replay.

**Building on it**

- [How It Works](How-It-Works): the server's snapshot pipeline, the API and the tower's modules.
- [Writing a feature](Writing-a-Feature): add your own floor, prop or character in one command.
- [Plugin API](Plugin-API): the hooks and geometry a tower feature can use.

## Try it in ten seconds

```sh
git clone https://github.com/PorlyBe/agentopolis.git
cd agentopolis
npm run demo
```

Then open **http://127.0.0.1:4747**. The demo is a made-up office, so it reads nothing from your machine and makes
no network calls. When you're ready to see your own sessions, [Getting Started](Getting-Started) takes it from there.

---

Built by [PorlyBe](https://github.com/PorlyBe) with Claude.
