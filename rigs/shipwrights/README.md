# Shipwrights

An engineering team for [OpenRig](https://github.com/mvschwarz/openrig). You give it a goal, and it comes back with
pull requests that have been planned, built, tested and reviewed, for you to merge. It works in a clone of one
repository, or in a folder that holds clones of several, and follows each repository's own `AGENTS.md` there.

## Why Shipwrights rather than Workshop

Shipwrights starts from OpenRig's
[Workshop](https://github.com/mvschwarz/openrig-world/tree/d544888b4c9973164e7986d7e0344a7ceca89a8c/rigs/workshop-review-pair)
team: a lead, one builder, a QA seat, and two code reviewers on different runtimes who review each commit without
seeing each other's findings. Shipwrights keeps that review pair, because I've had much better results from two
reviewers on different providers than from one, and changes the rest in four ways:

- **Code review with several skills.** Each review runs `code-review`, `ponytail-review` and `differential-review`, and
  adds Trail of Bits' checks when a change touches dependencies, APIs or CI workflows.
- **Built on Matt Pocock's skills.** Planning, building and testing follow his
  [engineering skills](https://github.com/mattpocock/skills) (`triage`, `wayfinder`, `implement`, `tdd`,
  `diagnosing-bugs` and others), with `impeccable` for UI work. [`skills.md`](skills.md) lists every skill and where
  it comes from.
- **More than one stream of work, from a small start.** A backend builder and a frontend builder, each with its own QA
  seat, and a review pair let two slices move at once. A rig grows the roles it needs by adding numbered seats ("Growing
  and shrinking the team", below). You could run copies of the team on more machines to go further, but nothing yet
  stops two copies taking the same work: a way to claim work across copies is next.
- **A seat for every step.** A clerk takes your goals and does the lead's routine coordination, a planner cuts each goal
  into slices, QA checks every commit before review, a judge judges each slice's proof, a release manager publishes and
  keeps each pull request mergeable, and a peer relaunches the lead if it goes down. The lead keeps only the work that
  needs judgement. Workers start fresh for each slice, so what carries over between slices is the record: the spec, the
  slice progress and the proof.

The runtime each seat uses is my current suggestion. I'm trying different mixes and measuring them, and the
recommended preset will change as results come in.

The words these docs use, such as seat, slice and proof, are in the repository's [glossary](../../GLOSSARY.md).

## The seats

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="diagrams/seats-dark.svg">
  <img alt="Shipwrights' twelve seats in five pods: in orch, the lead (Codex), which you talk to, its peer (Claude Code), which watches it and relaunches it when it is down, a clerk (Claude Code), which assigns seats and relaunches them, and a planner (Claude Code); in dev, a backend builder and a frontend builder (Claude Code); in quality, two QA seats (Claude Code); in review, two code reviewers, one on Claude Code and one on Codex, and a judge (Claude Code); and in release, a release manager (Codex)." src="diagrams/seats.svg">
</picture>

| Seat | Runtime | Does |
|---|---|---|
| `orch-lead` | Codex | Locks the specs of the slices each goal is cut into, which is how the team takes work on, settles the goals the clerk can't, and decides the hard or risky slices the judge passes it. Talk to this seat. |
| `orch-peer` | Claude Code | Watches the lead and restores it after a handover with a recap. When the lead's seat has been down for 10 minutes, relaunches it with that recap and tells you; if it is still down 10 minutes later, tells you and stops. Never drives, so it can run on either runtime. |
| `orch-clerk-1` | Claude Code | Takes your goals, and does the lead's routine coordination by fixed rules: routes each clear goal and the lead's work to a planner, gives each locked slice a builder, a QA seat and a review pair, relaunches seats when their part is done, keeps the roster, checks the slice time limit and records deliveries. Passes anything else to the lead. With the team setting "Seats are dispatched" on, a seat dispatcher of the rig's assigns and relaunches the seats instead. |
| `orch-planner-1` | Claude Code | Turns goals and issues into missions and slices, with triage, specs, dependencies and a build order. |
| `dev-backend-1` | Claude Code | Builds a backend slice in its own worktree, reviews its own diff and runs the repository's checks. |
| `dev-frontend-1` | Claude Code | Builds on the backend builder's guidance for slices tagged UI or both: checks them in a real browser and runs impeccable's reviews and detector. |
| `quality-qa-1`, `quality-qa-2` | Claude Code | One per builder: each runs the checks a slice calls for and records what each one proved. |
| `review-reviewer-1` | Claude Code | Reviews the handed-off commit with the named review skills, checks the builder's test run, and runs its own reproducers and the slice's own tests. |
| `review-reviewer-2` | Codex | The same, on the other runtime: the clerk pairs one reviewer from each runtime for each slice, and they review independently. |
| `review-judge-1` | Claude Code | Judges each slice from the record against the spec and proof contract the lead locked: compares the pair's reviews, settles a disagreement's first fix round, judges each proof item at its commit and sends a routine slice straight to the release manager. Passes the lead the hard or risky slices that [`team-shape.md`](startup/team-shape.md) lists. |
| `release-manager-1` | Codex | Publishes each judged slice's pull requests with their merge gate, writes each description from the record and keeps it true, watches CI, pushes rebased commits with lease and approves each merged slice for delivery. |

These are the runtimes of the `recommended` preset, and [`configurations.yaml`](configurations.yaml) lets you put any
seat on the other one. Keep the code reviewers on at least two runtimes; the peer can go on either.

### Growing and shrinking the team

The team ships small: enough seats for two slices at once. A role that can grow numbers its seats, so a seat you add
takes the next number in its role's pod, such as `dev-backend-2`, with the role's profile for its runtime and the role's
edges. [`startup/team-shape.md`](startup/team-shape.md) is the one place that says which roles can have more seats or
fewer, what a new seat needs, and how to add one to a running rig or remove one. Builders, QA seats and code reviewers
grow with the work you run at once, a QA seat for each builder. A second planner, clerk, judge or release manager is
rarely needed. Every seat reads that file at start, and finds the others by role, so a seat you add is used without
changing any guidance.

## Models

Each role has two profiles in [`agents/shipwrights/agent.yaml`](agents/shipwrights/agent.yaml), one for each runtime,
such as `planner-claude` and `planner-codex`. Both deliver the role's guidance and skills; each suggests a model on its
runtime and an effort. [`configurations.yaml`](configurations.yaml) gives each seat its role's profile for the runtime
you put it on, so a seat that only routes or watches never runs on a runtime's most expensive default.

The suggestions use five model tiers, by price and capability:

| Model tier | Claude Code | Codex |
| --- | --- | --- |
| top | Fable 5.2 (`claude-fable-5-2`) | GPT-6 Astra (`gpt-6-astra`) |
| upper | Opus 5.5 (`claude-opus-5-5`) | — |
| workhorse | Sonnet 5.5 (`claude-sonnet-5-5`) | GPT-6.1 Sol (`gpt-6.1-sol`) |
| lower | — | GPT-6.1 Terra (`gpt-6.1-terra`) |
| budget | Haiku 5.5 (`claude-haiku-5-5`) | GPT-6 Luna (`gpt-6-luna`) |

| Role | Model tier | Effort |
| --- | --- | --- |
| Lead, planner | upper (top on Codex, which has no upper) | `high` |
| Code reviewers | one upper and one workhorse in each pair: upper on Claude Code, workhorse on Codex | `high` |
| Judge, builders, QA, release manager | workhorse | `medium` |
| Clerk, peer | budget | `low` |

The clerk pairs one code reviewer from each runtime, so every pair gets one upper and one workhorse model, at least one
of them stronger than the builder's. With the team setting "One-runtime review pairs while a runtime is out" on, a pair
may share a runtime while the other runtime's accounts have run out, if its two models differ and one is a model tier
above the builder's. Two reviewers on one runtime share a suggested model, so to use that setting, give one of them
another model in your copy of `rig.yaml`.

These are suggestions, and a rig may override any seat's model: set `model` (and `effort`) on the member in your copy
of `rig.yaml`, which OpenRig prefers to the profile's. To change a role's model on every seat, change its profile in
an overlay.

## How the work moves

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="diagrams/how-the-work-moves-dark.svg">
  <img alt="How the work moves, in lanes for you, the lead, the judge, the clerk, the planner and the release manager: the clerk takes your goal and routes it to the planner, which cuts it; the lead locks each spec and the clerk assigns a builder and a QA seat; once the slice is built and reviewed, the judge judges its proof, passing the hard or risky slices to the lead to decide; the release manager writes the description and opens the pull requests, and a failing CI run or a conflict goes back through the lead to the clerk to assign; you merge; the release manager approves delivery and the clerk records it; the lead closes your goal once its mission is complete." src="diagrams/how-the-work-moves.svg">
</picture>

Inside "Built and reviewed", each slice goes through these steps:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="diagrams/how-a-slice-is-built-dark.svg">
  <img alt="How a slice is built, in lanes for the clerk, the builder, QA, the reviewers and the judge: the clerk assigns a builder and a QA seat; the builder builds a commit and QA checks it, back to the builder until it passes; the clerk names a review pair on two runtimes; their findings go back to the builder and through QA again; once both pass, the judge compares the reviews and judges." src="diagrams/how-a-slice-is-built.svg">
</picture>

1. The clerk hands your goal to a free planner, which records it as a mission in OpenRig's work tree (`rig scope`), with
   its slices and the dependencies between them. Each slice's `SPEC.md` lists the repositories it touches in merge order
   and ends with a proof contract ([`slice-spec.md`](startup/slice-spec.md)). The lead locks each spec.
2. The clerk hands each locked slice to a free builder as a queue row, with a free QA seat: slices tagged UI or both
   to a frontend builder, backend slices to a backend builder ([`team-shape.md`](startup/team-shape.md), "Which seats
   a slice holds").
3. The builder hands each commit to the slice's QA seat, and they go back and forth until QA passes one. Then the clerk
   pairs two free reviewers on different runtimes, and both review that commit. A fix for their findings goes through QA
   again before they look again, all but a docs-only fix ([`team-shape.md`](startup/team-shape.md), "A docs-only
   fix"). QA and the reviewers each record their proof at the commit they checked.
4. The judge compares the reviews and judges the proof at that commit, against the spec and proof contract the lead
   locked, again after any rebase or fix. It sends a routine slice straight to the release manager, with no row to the
   lead, and passes the lead the hard or risky slices that [`team-shape.md`](startup/team-shape.md) lists ("Slices the
   judge passes to the lead"). The lead decides those, and may overrule the judge with its reason.
5. The release manager publishes only proof judged at the commit it pushes, one pull request per repository, each opened
   with a merge gate. It watches CI, and tells the lead when CI fails or a branch conflicts with its base; the lead
   decides the fix or the rebase and the clerk gives it to a builder, and the new commit goes through QA and the judge
   judges it again. A slice you gave the team is your word to open its pull requests. Merging, tagging and releasing
   still need yours, unless the repository's `AGENTS.md` allows an agent to merge in its `### Merging` section and the
   merge gate is all green ([`release-manager.md`](agents/shipwrights/guidance/release-manager.md)). After you merge, it
   approves the slice for delivery and removes the slice's worktree and local branch, and the clerk records
   it. The clerk tells the lead when a mission's last slice is
   delivered.
6. When something on a slice cost a seat time, it adds a short retrospective note to the slice's progress, naming its
   seat, runtime and model. Every ten delivered slices, the lead offers you, as proposed changes to the guidance, only
   the problems that came up more than once.

The clerk relaunches each builder, QA seat, code reviewer and planner once its part of a slice is done, so each starts
the next one fresh, and the release manager after each slice it delivers, its waits on other pull requests carrying
over. The lead, its peer, the clerk and the judge are long-lived, and hand over to a fresh session near a full context
([`team-shape.md`](startup/team-shape.md)). With the team setting "Seats are dispatched" on, a seat dispatcher
chooses and restarts the seats instead ("Dispatched seats", below).

An issue with an assignee is someone else's: assign yourself to one you are fixing on your own machine, and the team
leaves it alone. The planner doesn't plan it. If you take one the team is already building, the clerk notices within
half an hour, and the release manager checks again before it publishes, and the lead stops the slice
([`team-shape.md`](startup/team-shape.md)).

A seat that has to wait blocks its queue row with a wake and stays idle until it fires. An OpenRig watchdog wakes the
clerk on a timer to check for builds past the slice time limit, which it passes to the lead, and another wakes the
peer to check that the lead's seat is up.

### A slice's lifecycle

Each slice moves along one line of phases, and loops back to building when review finds something, CI fails or it needs
a rebase. From any phase you can hold it or drop it, and neither stops a seat's session:

- **Pause:** tell the lead to pause a slice or a mission, and its rows are blocked until you resume it.
- **Stop:** tell the lead to stop a slice, and its queue rows and the slice are closed.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="diagrams/slice-lifecycle-dark.svg">
  <img alt="A slice's lifecycle: spec locked, building with QA until QA passes, in review by a pair, judged and published, with reviewers' findings, a failing CI run and a rebase looping back to building. Any phase can be paused, and resumed, or stopped, which closes it. Once you merge, it is delivered." src="diagrams/slice-lifecycle.svg">
</picture>

## Settings

[`settings.md`](settings.md) holds the team settings and their defaults. Every seat reads it at start and refocus. To
change one, edit it in your installed copy, or ship your own copy in an overlay (below).

The judge reads two of them. "Disagreement rounds before the person is asked" sets how far a disagreement between the
builder and a reviewer or QA goes: the judge settles the first fix round, the lead decides it after that, and the lead
takes it to you once it has gone that many rounds. "Risky slices" says how a slice is marked risky, so the judge
passes it to the lead whatever its proof shows. By default it is `risky: true` in the slice's spec, which the planner
adds when a slice changes one of the things [`settings.md`](settings.md) lists; you may choose another mark, such as a
label.

### Dispatched seats

"Seats are dispatched", off by default, is for a rig that runs a seat dispatcher of its own: a program, not a seat,
that you name in "Seat request command". With it on, a seat that needs another role for a slice's next step sends a
seat request for the role, such as `qa` with the commit to check, rather than a row to a seat the clerk named. The
dispatcher gives each request to a free seat of that role when it is needed, and shelves each builder, QA seat, code
reviewer, judge and planner between steps: it saves the seat's conversation for the slice and starts the seat fresh,
and any seat of the same role can pick the conversation up later. Conversations belong to slices, not seats, so no seat
holds a slice while it waits and no conversation mixes two slices.

The clerk then stops assigning and relaunching seats, the judge stops picking the release manager, and the release
manager becomes long-lived. "One-runtime review pairs while a runtime is out" is no longer read: the dispatcher asks
you, through the lead, before any review uses two reviewers on one runtime. A wait on you gets a short timer whose
wake reminds you of the question. [`team-shape.md`](startup/team-shape.md) ("Dispatched seats") holds the rules, and
each role file says what changes for it. With the setting off, the team works exactly as it did before it had one.

### Drafts, CI and review rounds

Three settings, off by default, shorten a slice's loop between building, QA and review. "Builders open a draft pull
request" has the builder open the slice's pull request as a draft at its first hand-off to QA, so CI runs on every
commit while QA and the reviewers work: QA reads CI rather than re-running the suite, a review's PASS counts only at a
commit whose CI is green, and the release manager marks the draft ready rather than opening it. "Review fixes go
straight to the reviewers" sends a fix for review findings back to both reviewers with no QA, and has the judge ask QA
for a delta check of only the production code changed since QA's last PASS. "Blocking review rounds before the judge
steps in" has the judge give the builder one direction once that many review rounds have blocked. Turn the first on
only where your repositories' CI runs on draft pull requests, or turn "CI runs on the draft" off with it where their CI
skips drafts so that fix rounds cost no CI: the draft still takes every commit, the builder runs the tests the change
can reach and QA and the reviewers check that run, verdicts count without CI, and the release manager marks the draft
ready once the slice is judged, which runs CI once, and sends a red run back to draft and to the builder.
[`team-shape.md`](startup/team-shape.md) ("Drafts, CI and review rounds") holds the rules.

With a draft from the first check on, "A conflict-only rebase is checked by" can also shorten a rebase. By default,
`one reviewer`, a rebase that changed the slice only where it resolved conflicts goes through QA and one reviewer. Set
to `CI and the judge`, it goes straight from the builder to the judge, which reads green CI and the `git range-diff`
itself and carries the earlier PASSes forward, or sends it back as a fix when anything beyond the conflicts changed.
[`team-shape.md`](startup/team-shape.md) ("A conflict-only rebase") holds the rules.

## Skills

The team ships every skill its guidance names, such as `implement`, `tdd`, `code-review` and `impeccable`, as a team
skill, so installing the team installs them: each seat gets the skills its role uses and no others, in its own storage, with
nothing written to `~/.claude/skills` or `~/.codex/skills`. Every seat also gets OpenRig's `openrig-core` plugin,
Workshop's `using-the-tui-together`, and the team's own `page-proof`, which captures a page at a laptop and a phone
width as proof. [`skills.md`](skills.md) lists each skill with its source, the commit the team's
copy matches, its licence, the seats that use it and whether the guidance requires it, and says how the copies are kept
current: a weekly update moves each to its source's newest release, as a new patch version of the team.

## Before you start

- OpenRig 0.7.1 or later (`rig --version`), with its kernel running, Node 22 or 24, and tmux.
- Claude Code and Codex installed and logged in, for the recommended runtimes.
- `gh` installed and logged in, with a GitHub account that can push to each repository and open pull requests.
- Your git identity set (`git config user.name` and `user.email`): the seats commit as you, and stop if it's empty.
- A clone of each repository you want to work on, set up the way its README says.
OpenRig writes its own files (`CLAUDE.local.md`, a block in `AGENTS.md`, `/.openrig/` and others) into the folder the
seats work in. The seats commit only in each slice's worktree, which never sees them, so they can't reach a commit. To
keep them out of `git status` in each clone as well, run from its root:

```sh
printf '%s\n' CLAUDE.local.md AGENTS.md /.openrig/ .claude/settings.local.json >> .git/info/exclude
```

Optionally add OpenRig's public context pack, so the seats load it at start:

```sh
rig context add --git https://github.com/mvschwarz/openrig-world
```

## Install

From the folder the seats should work in, install the team from the GitHub link to this folder, previewing it first.
`<link>` below is `https://github.com/seanmcn/openrig-rigs/tree/shipwrights-v<version>/rigs/shipwrights`, with the
newest version from the repository's GitHub releases page, such as `shipwrights-v2.0.0`. OpenRig resolves the tag once and prints
the commit-pinned link to keep. A full commit ID works in place of the tag.

```sh
rig bundle install <link> --preset recommended --target ~/rigs/shipwrights --cwd . --plan
rig bundle install <link> --preset recommended --target ~/rigs/shipwrights --cwd .
```

`--cwd .` sets where the seats work, and `--target` is your installed copy of the team. To put one seat on the other
runtime, add `--seat <pod.member>=<runtime>`, such as `--seat dev.backend-1=codex`.

Then give your goal to the team's clerk, `orch-clerk-1@shipwrights`, as a queue row. Ask OpenRig's kernel operator,
the seat you talk to in OpenRig's view (`rig` opens it), such as "Have shipwrights take issue #42: <one line on what you
want>. Put it on the queue of its clerk, orch-clerk-1@shipwrights." Or put it there yourself, from any shell:

```sh
rig queue create --source <your name> --destination orch-clerk-1@shipwrights \
  --summary "<the goal in a sentence>" --body "<what you want, where, and any issues it names>"
```

The clerk hands a clear goal straight to a planner, and the planner's cut goes to the lead, which takes the work on by
locking it, so a new goal doesn't wait for the lead. The clerk passes the lead a goal that is unclear, a question, or
one it can't tell the team should take on, and the lead asks you what it needs to. You can also tell the lead a goal
in its terminal, which costs it a turn to pass on. With no goal, the team waits. Ask the lead to find work, and it
offers you three options from your repositories' roadmaps, issues and CI; ask it to keep finding work, and it offers
three more each time a goal you picked is done, until you say stop.

`rig capture orch-lead@shipwrights` reads the lead's screen and `tmux attach -t orch-lead@shipwrights` puts a terminal
on it. Watch for prompts: the seats never answer one for you, and tell you which seat is waiting.

## Stop, start again and remove

- **Stop:** `rig down shipwrights` ends every seat's session. `rig down shipwrights --snapshot` also saves their state.
- **Start again:** `rig up shipwrights --existing` brings the team back, resuming each seat's conversation where it
  can. Or ask the kernel operator.
- **Update:** stop the team with `rig down shipwrights`, then run the install above again with the newer version's
  link. OpenRig archives the team it replaces (`rig unarchive` brings it back), and keeps a copy of any file in your
  installed copy it overwrites under `bundle-backups/` in its home. It refuses while the team is running.
- **Remove:** stop the team, then delete your installed copy (`~/rigs/shipwrights` above) and the seats' worktrees
  with `git worktree remove` (they're under `worktrees/` in OpenRig's workspace, below).

Outside your clones, the team writes to OpenRig's workspace (`$OPENRIG_WORK_ROOT` when it's set, else
`rig config get workspace.root`): its missions, slices and worktrees, and the clerk's roster of the team's seats in `rosters/shipwrights.json`. Delete those too if you want no trace.

## Changing the team

Edit your installed copy (`--target`) and start the team again. Two changes people make:

- **Settings:** edit `settings.md` there.
- **Permissions:** the two lines in `rig.yaml` below.

To change more and keep taking this team's improvements, use an overlay instead.

## Versions

The team's version is `version` in [`agent.yaml`](agents/shipwrights/agent.yaml), and the tag
`shipwrights-v<version>` marks each team version, with release notes on GitHub. A version is
`<major>.<minor>.<patch>`, written quoted:

- **Patch:** the weekly update of the team's skills, which [`skills.md`](skills.md) describes, and fixes to the team's
  text that change nothing a seat does.
- **Minor:** a change to how the team works, such as a rule in a role's guidance, a setting or a new skill.
- **Major:** a change that would break an overlay: a seat, profile or skill ID removed or renamed, or a change to the
  shape of the table in [`skills.md`](skills.md).

A pull request that changes the team changes `version` too, and its tag is made when it merges.

## Overlays

The team is meant to be used as it is, or under an overlay of your own that changes only what is yours: your settings
copy, your own skills in place of some of these, and startup files for your own rules. Keep a copy of this folder
pinned to a version (OpenRig resolves agent specs only from disk), then in your own rig spec and agent spec:

- deliver your own `settings.md` in place of this one;
- swap a skill in your own `agent.yaml`: import this team's agent spec, pinned with `version`, declare your skill, and
  have each profile select it in place of this team's, so a seat never gets both;
- add or replace startup files for your own rules, and keep the role files as they are, so this team's improvements
  keep reaching you.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="diagrams/seat-start-dark.svg">
  <img alt="What a seat starts with: every seat gets the culture, the start steps and the settings; each profile adds its skills and its role guidance, and each seat its own start files. In an overlay, the settings are your copy, any skill can be swapped for yours, the role guidance stays as it is, and you add start files for your own rules." src="diagrams/seat-start.svg">
</picture>

## Permissions

Every seat starts with permission prompts off: `rig.yaml` sets `permission_policy: builtin:yolo` and
`non_interruptive: true`. Claude Code seats launch with `--dangerously-skip-permissions`, and Codex seats with full
access and no approval prompts, so they can reach the local OpenRig daemon. Each seat can run any command on this
machine as you: install it where you are comfortable with that. Install and run it as your normal user, not root.

The team still asks for your word before it merges, tags or releases, and before it publishes anything you didn't
give it ([`CULTURE.md`](CULTURE.md), "Lines we keep"). With prompts off, that rests on the seats following their
instructions.

To go back to OpenRig's default posture, remove those two lines from `rig.yaml` before you launch. Claude Code seats
then ask before commands, and Codex seats run in `-s workspace-write`, which blocks the network, the local daemon
included.

### Codex seats and the sandbox

In the default posture, a Codex seat can't run `rig` commands, `git fetch`, `gh` or tests that need a local server. It
says so on its screen, and someone with daemon access reaches it with `rig send` and `rig capture`. To give the Codex
seats network access while keeping approvals, create a Codex profile with `sandbox_mode = "workspace-write"`,
`approval_policy = "on-request"` and `[sandbox_workspace_write] network_access = true`, and set
`codex_config_profile: <its name>` on each seat that runs on Codex in `rig.yaml`: `orch.lead`, `review.reviewer-2` and
`release.manager-1` in the recommended preset (OpenRig's `docs/reference/getting-started.md`, "Codex: select sandbox and
approvals together").

## Limits

- **Twelve seats run at once,** so expect up to twelve seats' worth of provider usage, and more as you grow the team.
  The peer, the clerk, the planner, the judge and any seat without a slice are idle much of the time. To run fewer,
  remove seats in an overlay ([`team-shape.md`](startup/team-shape.md) says which roles can shrink): one frontend
  builder and one QA seat still work, but a review needs two code reviewers on different runtimes.
- **The peer notices a downed lead within minutes.** OpenRig has no event that fires when a seat goes down, so a
  watchdog wakes the peer every five minutes to look, and it relaunches the lead only once it has been down for 10
  minutes without a break. If the relaunch fails, the lead stays down until you act: the peer tells you and never
  drives in its place ([`peer.md`](agents/shipwrights/guidance/peer.md)).
- **Each building seat uses its own worktree** and installs the repository's dependencies there, which costs disk and
  time.
- **The clerk counts the time limit itself.** OpenRig's queue deadlines count clock hours, and only while a row is in
  progress, so the clerk counts each build's working hours from when it created the build row.
- **Every map here is incomplete.** These files and the repository's own maps can be stale. The code and its behaviour
  decide.

## Credits

Shipwrights is a modified version of Workshop with a review pair, from
[mvschwarz/openrig-world](https://github.com/mvschwarz/openrig-world) at `d544888`, licensed under Apache-2.0
([`LICENSE`](LICENSE)). [`NOTICE.md`](NOTICE.md) says what changed.
