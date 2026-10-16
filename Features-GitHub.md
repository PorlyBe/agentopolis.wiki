# GitHub features

These ten features bring the GitHub side of your work into the tower: your open pull requests, the whole team's PR
queue, Actions runs, deploys on the default branch, releases, reviews of your PRs and the shape of the repo's
branches. They all read the same repo: the GitHub repo (the `origin` remote) that most of your live Claude Code
sessions sit in, for example `acme/payments-api`. Everything is read-only. Nothing here posts, comments or changes
anything on GitHub. Each one can be switched off under ⚙ Settings → Features → GitHub (see [Settings](Settings)),
and each has a `?demo=` that plays it with made-up data (see [Demos](Demos)).

| Feature | What it shows | Demo |
|---|---|---|
| [🚇 Branch metro](#-branch-metro) | The last two weeks of branches as a metro map on the subway wall | `?demo=branchmetro` |
| [📋 My PRs](#-my-prs) | Your open PRs on a board in your office; a floor whose PR went red catches fire | `?demo=myprs` |
| [📮 Post room](#-post-room) | One parcel per open PR in the repo, sorted in the basement | `?demo=postroom` |
| [🔴 Merge stamp](#-merge-stamp) | A MERGED stamp drops on a parcel before it leaves | `?demo=mergestamp` |
| [📝 Reviewer visits](#-reviewer-visits) | Reviewers walk up to your floor and stick a note on the wall | `?demo=reviewervisits` |
| [🚇 CI subway](#-ci-subway) | Actions runs as passengers and metro cars under the street | `?demo=cisubway` |
| [🚀 Deploy rocket](#-deploy-rocket) | Deploys on the default branch launch from a roof pad | `?demo=deployrocket` (or `rocket`) |
| [🔔 Fire drill](#-fire-drill) | A red default branch sends everyone out to the street | `?demo=firedrill` |
| [🎉 Release party](#-release-party) | A banner, ribbon and balloons after a release is published | `?demo=releaseparty` |
| [🏗 Refactor crane](#-refactor-crane) | A crane on any floor whose change is over 1000 lines | `?demo=refactorcrane` |

## Where the data comes from

The server needs the [GitHub CLI](https://cli.github.com/) (`gh`) installed and signed in (`gh auth login`). Without
it the GitHub features have no data and stay empty. No token is stored by Agentopolis; every call goes through your
own `gh`.

- **The shared GitHub feed.** It runs whenever a page is open and a live session's working directory has a GitHub
  `origin`. It runs one job every 20 s, in turn: the repo's events, its open PRs (up to 100) and its Actions runs (the
  newest 60). The merged PRs (the newest 40) are fetched every few rounds, and contributor stats once a day. For your
  own PRs whose CI is red, it also runs `gh pr checks` (at most two a tick, cached for five minutes) to name the check
  that failed. It works out which repo to use with `git remote get-url origin`, and checks again every 10 minutes. If
  `gh` is missing or signed out, it waits 5 minutes before trying again.
- **The deploy feed** runs one `gh run list` on the default branch every 30 s, while a page is open, and keeps the
  runs whose workflow name ends in `cd`, `deploy`, `migrate` or `rollback`.
- **Feeds owned by one feature** (branch metro, fire drill, release party, refactor crane) only run while that feature
  is switched on.

The shared GitHub feed and the deploy feed are not tied to any one switch. They keep polling even if you switch off
every GitHub feature, because other parts of the page use them too. Switching off a feature below stops its drawing
and, where noted, its own feed.

Clicking a PR, a run or a release opens it in your browser.

## 🚇 Branch metro

![Branch metro on the subway wall](images/branch-metro.png)

**What you see.** A metro map on the back wall of the subway station under the street, left of the tower, headed
BRANCH LINES. The thick dark line is the default branch. Each recent branch is a coloured line that forks off it. A
merged branch rejoins the main line at an interchange; an open one ends in a terminus, named when you zoom in close.
Time runs left to right, and busy hours get more room than quiet ones. A yellow TODAY band covers today, and branches
merged today are lit, blinking stations. White dots on the main line are its commits; dots along a branch line are
the commits it is ahead.

**What triggers it.** The last 14 days of the main checkout that most running sessions work in:
- The default branch is `origin/HEAD`, or else the first of `origin/main`, `origin/master`, `origin/trunk`, `main`,
  `master` or `trunk` that exists.
- The main line is the default branch's first-parent history.
- Branches are local and `origin/` refs committed to in that window.
- A branch counts as merged when it has nothing ahead of the default branch. A squash merge counts too, when a commit
  subject on the default branch carries the branch's ticket-style token (for example `feature/abc-12-x` matches
  "… [ABC-12]").
- The map shows up to 10 lines: the five newest merges, then the most recent open branches. Lines that don't fit
  in the six lanes are counted as "not drawn".

**Interact.** Hover a line for its branch, merged or open (and how long ago), commits ahead and behind, and its last
commit subject. Hover the map elsewhere for a summary. Click a line to open its tree on GitHub (an open branch) or a
PR search for it (a merged one); click the map to open the repo's branches page.

**Demo.** `?demo=branchmetro` makes up a map for `acme/skyline` and flies to it.

**Calls.** Read-only `git` only (`symbolic-ref`, `rev-parse`, `log`, `for-each-ref`, `rev-list --left-right --count`,
`remote get-url`), refreshed at most every two minutes, or 30 s after a failure. Switching it off stops these
calls.

## 📋 My PRs

![A floor whose PR went red: smoke, the plaque tag and the toast](images/my-prs.png)

**What you see.** A status board, MY PRs, on the left wall of your office (the CEO office under the roof). It lists
up to four of your open PRs, red CI first, then running, then the rest, newest first, with drafts dimmed. Each row has
its number, a short title, a CI mark (✓ / ✗ / ⟳) and a review mark (✓ approved, ✎ changes requested, ○ pending).
The header shows how many are open and how many are red. Red rows blink.

A session floor that owns a non-draft PR with red CI catches fire:
- a strobing alarm on the ceiling
- the waste bin in flames
- smoke gathering under the ceiling
- a blinking red `🔥 #N` tag on the floor's plaque.

A session owns a PR when its git branch is the PR's head branch, or when the session opened that PR itself. When the
PR goes green again, the bin lets off steam and a `✓ #N green` toast shows. A draft's red CI never sets anything on
fire.

**What triggers it.** Your own open PRs from the shared GitHub feed:
- CI is taken from the newest run of each workflow on the PR's branch, or else from the checks GitHub rolls up on the
  head commit.
- When one of your PRs turns red while you watch, a toast says `🔥 #N CI failed — <check>`. It waits up to 25 s for
  the failing check's name.
- If notification sound is on, it also plays a short urgent chime.

**Interact.** Hover the board for the full list (up to 12) and the hovered row's CI and review state. Hover a burning
floor's alarm, bin or plaque tag for the PR. Click a row to open its failing run (if red) or the PR. Click the board
anywhere other than a row to open your open PRs on GitHub. Click a burning floor to open its failing run.

**Demo.** `?demo=myprs` makes up one PR that builds, goes red on a live floor and turns green after about 18 s, and a
second PR that stays building, then flies to the first floor.

**Calls.** None of its own. It reads the shared GitHub feed (including the `gh pr checks` lookups for your red PRs).
Switching it off removes the board, the fire and the toasts; the feed keeps running.

## 📮 Post room

![The post room: drafts cage, sorting rack, pigeonholes and outbound cart](images/post-room.png)

**What you see.** The basement between the lobby and the server room holds one parcel for every open PR in the repo:
the whole team's, yours and bots' included.
- **DRAFTS**: a locked cage on the left.
- **READY FOR REVIEW**: the sorting rack in the middle.
- **FOR YOU**: pigeonholes on the right, for PRs that ask for your review.
- **OUTBOUND**: a cart under the pigeonholes, for approved PRs.

Each sign shows its count, with `+N` when the area overflows.

How a parcel looks:
- Its size follows the diff (additions + deletions): a letter (under 50 lines), a small parcel, a parcel, a big box,
  or a crate (2500+).
- Your PRs are wrapped in burgundy and gold, bots' in grey. Up to three labels show as stickers in their GitHub
  colours.
- Approved PRs get a green stamp. Changes requested gets a red RETURN TO SENDER slash.
- Red CI makes it smoke (never on a draft). A merge conflict crushes the box. A week without an update gathers dust
  and cobwebs.

Two postal workers wander between the shelves. A new PR (up to four at once) is carried in from the street by a
courier. When a PR leaves the open list and the merged list says it merged in the last three hours, a postal worker
takes it upstairs to a van at the kerb, which drives off.

**What triggers it.** The open-PR list from the shared GitHub feed (number, title, author, draft, review decision,
review requests, rolled-up CI, additions, deletions, mergeable state, labels, dates) and the merged-PR list.

**Interact.** Hover a parcel for its number, title, author, state, size, CI, conflict or stale note, and labels. Hover
a sign or an area for the PRs in it, the room for overall counts, or the van for what it is carrying. Click a parcel
to open its PR.

**Demo.** `?demo=postroom` fills the room with 20 made-up PRs in every state. A new one arrives every 20 s and an
approved one merges and leaves every 20 s. It flies to the post room.

**Calls.** None of its own (shared GitHub feed). Switching it off empties the post room. It also takes away the
parcels that [Merge stamp](#-merge-stamp) needs.

## 🔴 Merge stamp

![The stamp lands on a merged parcel: THUNK and MERGED in red ink](images/merge-stamp.png)

**What you see.** When a postal worker in the [Post room](#-post-room) goes to fetch a merged PR's parcel, a big
rubber stamp drops from the ceiling onto it with a yellow **THUNK!**. The parcel jolts, red ink splatters, and a
MERGED imprint is left on it. The worker waits for the stamp to lift (about 1.8 s), then carries the parcel to the van.
The parcel keeps a red ink border on its way out, and the imprint fades after about 9 s.

**What triggers it.** A merge pickup in the post room: a PR that left the open list and shows up in the merged list
within three hours.

**Interact.** None of its own. Hover and click the parcel as in the post room.

**Demo.** `?demo=mergestamp` fills the post room with ten parcels, merges one every 15 s (the first after about 5 s)
and flies there.

**Calls.** None. It needs Post room switched on; without it, there are no parcels to stamp.

## 📝 Reviewer visits

![Review notes stuck on a floor's wall: ✎ changes requested and ✓ approved](images/reviewer-visits.png)

**What you see.** When someone reviews or comments on one of your PRs, a little person walks out of their building on
the street (or in from the street, if they have none), through the lobby and up the elevator. They go to the floor of
the session that owns the PR (its branch is the PR's head, or the session opened it), or to your office if no session
does. There they stick a note on the wall and walk home:
- green ✓ for an approval
- orange ✎ for changes requested
- yellow 💬 for a comment.

Notes line up near the right end of a floor's wall, up to two rows of six. In your office they go under the hall of
fame, up to 16. At most three reviewers walk at once; the rest wait their turn.

**What triggers it.** Review and comment events on your PRs from the shared GitHub feed's event list:
- Your own events and bots' events are left out.
- Only events less than 10 minutes old send someone walking. Older ones (up to an hour) are already on the wall when
  the page loads.
- Several events from the same person on the same PR within three minutes make one note; the strongest kind wins
  (approval over changes over comment).
- A note stays for an hour, or until the PR's branch gets a new push.

**Interact.** Hover a note for who did what on which PR, the PR's title, what they wrote (up to 140 characters) and
when. Click it to open the PR.

**Demo.** `?demo=reviewervisits` sends three neighbours up one after another (an approval, a changes request and a
comment) and flies to the first floor.

**Calls.** None of its own (shared GitHub feed).

## 🚇 CI subway

![The CI subway: passengers queue under a DELAYS board while cars run in the tunnel](images/ci-subway.png)

**What you see.** A metro station under the street, left of the tower, with stairs down from the sidewalk and an
**M** sign at the entrance. Each GitHub Actions run is drawn by its state:
- **Queued**: a passenger who walks down the stairs and waits on the platform, the longest wait at the right. Their
  shirt is the colour of the run's workflow line. Some check their watch after 10 minutes, or look at a phone.
- **In progress**: boards as a car on the tunnel loop. Its colour and length depend on the workflow; cars slow down
  through the station and bunch into trains.
- **Finished**: the car leaves for good, its tail lamp green (success) or red (failure).

The departures board shows the next three waiting runs (workflow, branch, wait) and how many are running. With more
than five queued, the board and the entrance sign flash **DELAYS**.

**What triggers it.** The run list from the shared GitHub feed (the newest 60 runs).

**Interact.** Hover a passenger or a car for its workflow, branch, state and timings. Hover the board or the entrance
for the queue (up to 8). Click a passenger or car to open its run. Click the board to open the next run, or the repo's
Actions page.

**Demo.** `?demo=cisubway` makes up a queue that builds past the DELAYS mark and drains, on a 100 s cycle, and flies
to the station.

**Calls.** None of its own (shared GitHub feed). The station and the [Branch metro](#-branch-metro) map share the same
underground hall.

## 🚀 Deploy rocket

![Two deploys climbing from the roof launch pad](images/deploy-rocket.png)

**What you see.** A launch pad with three slots and a gantry on the roof terrace.
- **A new run**: a rocket rolls out of the elevator machine room onto a free slot. Runs that find no free slot wait
  inside, shown as `+N queued` on the gantry.
- **Running**: the rocket climbs. How high it gets follows the workflow's typical run time (the median of its
  finished runs).
- **Success**: it boosts into orbit with a firework and a `🚀 deployed …` toast, then leaves a star that hangs over the
  roof for ten minutes.
- **Failure**: it sputters, tumbles back onto the pad and lies there smoking for up to 30 minutes, or until the same
  workflow next succeeds. A `💥 deploy failed` toast shows, and clicking it opens the run.
- **Cancelled or other outcome**: the rocket rolls back inside.

At close zoom, a label over each rocket names its PR and workflow.

**What triggers it.** The deploy feed: runs on the default branch whose workflow name ends in `cd`, `deploy`,
`migrate` or `rollback`, triggered by anything but a pull request, from the last 6 hours (up to 12). Each deploy is
matched to the PRs merged since that workflow's previous run, or the `(#N)` in its title. A run that finished more
than three minutes before you looked only shows what it left behind (a star or a wreck).

**Interact.** Hover a rocket or a star for the workflow, its state, the PRs it ships and when it started. Hover the
pad for the recent deploys. Click a rocket or star to open its run, or the pad to open the repo's Actions page.

**Demo.** `?demo=deployrocket` (the older `?demo=rocket` works too) makes up one deploy that succeeds and one that
fails, and flies to the pad.

**Calls.** The deploy feed (one `gh repo view` to find the default branch, then `gh run list` every 30 s). It keeps
running when this feature is off, because [Fire drill](#-fire-drill) reads its repo and branch. Switching it off
stops the drawing and the toasts.

## 🔔 Fire drill

![The fire marshal on the street with the failing workflow](images/fire-drill.png)

**What you see.** When the default branch goes red, a 🔔 toast shows and alarm bells ring on every floor (for 25 s,
with a red flash over the building). Everyone files out to an assembly point on the street left of the door. A fire
marshal in a hi-vis vest stands there with a clipboard naming the failing workflow, and a card counts down until they
go back in. They go back in when the branch turns green, or after two minutes. Each person returns to where they
were. While the branch stays red, a small red TRUNK RED sign glows under the lobby awning. When it turns green, a
"✓ all clear" card shows for a few seconds.

**What triggers it.** A workflow counts as red when its newest finished push run on the default branch failed and no
newer run of it succeeded.
- A drill starts only for a failure less than 20 minutes old.
- Each failed run triggers a drill only once; the page remembers the runs it already drilled for, in browser
  storage.
- No drill starts while you are watching a replay.

**Interact.** Hover the marshal, the assembly post, the TRUNK RED sign or anyone out on the street for the red runs
(workflow, title, commit, when). Click the marshal, post or sign to open the failing run.

**Demo.** `?demo=firedrill` makes up a red default branch that turns green again, over and over (a 100 s cycle; the
drill lasts 45 s in the demo).

**Calls.** One read-only `gh run list --branch <default> --event push` a minute. It takes the repo and branch from the
deploy feed. Switching it off stops this call, the bells and the evacuation.

## 🎉 Release party

![The release banner over the lobby, the ribbon on the door and the balloons](images/release-party.png)

**What you see.** For 30 minutes after a release is published:
- a red banner `<tag> released` hangs across the tower front at the lobby ceiling, with bunting either side
- the street door wears a red ribbon with a bow
- a bunch of balloons is tied up beside it, and now and then one floats off up the front of the tower.

A release published while the page is open also bursts: a `🎉 <tag> released by <author>` toast, a flight of balloons
from the door and confetti. A release that was already out when the page loaded just hangs there. The party fades out
over its last minute.

**What triggers it.** The repo's newest published releases (drafts left out; up to five kept).

**Interact.** Hover the banner, the ribbon or the balloons for the tag, name, whether it is a pre-release, the author
and when. Click to open the release.

**Demo.** `?demo=releaseparty` publishes a made-up release after 3 s.

**Calls.** One read-only `gh api repos/<repo>/releases?per_page=8` every 5 minutes, or every minute after a failure.
Switching it off stops this call.

## 🏗 Refactor crane

![Two tower cranes on floors with big changes, +1.2k and +12.4k](images/refactor-crane.png)

**What you see.** A yellow tower crane bolted to the tower's left outer wall beside any session floor whose change is
over 1000 lines. It slowly turns its jib and lifts steel beams up and down, with a blinking red lamp on top. The bigger
the change, the taller the mast, the longer the jib and the more beams it carries; it reaches full size at 30,000
lines. A label over the cab shows `+additions −deletions`.

**What triggers it.** For each live session:
- If it owns one of your open PRs (its branch is the PR's head, or it opened the PR), the size is that PR's
  additions + deletions.
- Otherwise, if the session is running on a branch other than `trunk`, `main`, `master` or `develop`, the size comes
  from `git diff --shortstat` against the merge base with origin's default branch. This includes uncommitted changes
  in the working tree.

**Interact.** Hover the crane for the PR number and title (or the branch, marked "no PR yet") and the exact line
counts. Click it to open the PR.

**Demo.** `?demo=refactorcrane` makes up a 1.5k and a 16k change on the first two session floors and flies there.

**Calls.** Read-only `git` (`symbolic-ref`, `merge-base`, `diff --shortstat`), one call at a time, cached for a
minute per working directory and branch, only for sessions without a matching PR. This feed keeps running while
[ghost annex](Features-Life) is on, even with the crane switched off, because the annex marks a big change's ghost
with it. Switching off both stops it.
