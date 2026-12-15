# Appwrights

An engineering team for one person's React Native and Expo app, on [OpenRig](https://github.com/mvschwarz/openrig).
You give it a goal; it cuts the goal into slices, builds each one, proves it on the web and, when the slice says so, on
iOS, has it reviewed by a pair on different runtimes, and publishes a pull request for you to merge, or merges it where
your repository allows.

It is [Shipwrights](../shipwrights) cut down to nine seats, which can grow to several builders, QA seats and review
pairs working at once. `NOTICE.md` lists every change.

## Seats

| Seat | Role | Runtime | Model tier | Also does |
| --- | --- | --- | --- | --- |
| `orch.lead` | lead | Claude Code | upper | the seat you talk to; decides the hard or risky slices |
| `orch.clerk` | clerk | Claude Code | budget | watches the lead, the planners and the release managers, and relaunches one whose seat stays down |
| `orch.planner-1` | planner | Claude Code | upper | triage, `wayfinder`, cutting slices and writing their specs; keeps the next slices ready |
| `dev.builder-1` | builder | Claude Code | workhorse | every slice it is given, end to end: API, database, policy and the app; opens its pull request as a draft |
| `quality.qa-1` | qa | Codex | workhorse | web proof, iOS proof on Expo's simulators, and CI's run at each commit |
| `review.reviewer-1` | code-reviewer | Claude Code | upper | |
| `review.reviewer-2` | code-reviewer | Codex | workhorse | |
| `review.judge-1` | judge | Codex | workhorse | sends the builder one list of what must change from both reviews |
| `release.manager-1` | release-manager | Codex | workhorse | publishing: the description, marking it ready, CI and keeping it mergeable |

With the default team, up to two slices are in flight: one being built while the one before it is in QA, review or
judging.

## Growing the team

Builders, QA seats and code reviewers can grow, and so can the planner, the judge and the release manager, though one
of each keeps up with a team of several builders; the lead and the clerk stay one seat each. Add a QA seat with each
builder, and code reviewers two at a time, one on each runtime: one pair keeps up with about two builders.
`startup/team-shape.md` ("Add a seat") says what each new seat needs. Raise the "Slices in flight" setting with the
builders, to about two for each.

The clerk gives each ready slice the builder that is building nothing with the fewest open slices, and the QA seat and
reviewers with the fewest, and names its judge, the one with the fewest open rows; the judge gives the judged slice to
the release manager that holds its mission's other slices. With the team setting "Seats are dispatched" on, a seat
dispatcher chooses and restarts the seats instead ("Dispatched seats", below). A slice keeps its seats through every
fix round. On one
machine, seats share its ports, its database and its capacity: check that the repository's local stack can run once
per seat before you add QA seats, and set "Heavy suites at once" to what the machine can run.

## How the work moves

1. Your goal reaches the clerk, through OpenRig's kernel operator or as a queue row, and the clerk hands it to the
   planner.
2. The planner reads the code, cuts the goal into missions and slices, writes each slice's spec with a proof contract
   and a **Platforms** line, locks it and hands it to the clerk. The lead tells you what the team will deliver.
3. The clerk hands each ready slice to a builder and a QA seat. The builder opens the slice's pull request as a draft
   at its first commit, so CI runs on every commit. QA checks every commit first, CI's run included; once it passes,
   the two reviewers review it independently.
4. The judge collects both reviews and sends the builder one list of what must change, so each round ends in one fix
   commit. Once everything passes at one commit, it judges the proof against the locked spec. A routine slice it hands
   to the release manager; a hard or risky one goes to the lead first.
5. The release manager writes the description from the record and marks the pull request ready. It merges it where
   your repository's `AGENTS.md` allows; otherwise you merge. Then it closes the slice, and the planner tells the lead
   when the mission is complete.

## Dispatched seats

"Seats are dispatched", off by default, is for a rig that runs a seat dispatcher of its own: a program, not a seat,
that you name in "Seat request command". With it on, a seat that needs another role for a slice's next step sends a
seat request for the role, such as `qa` with the commit to check, rather than a row to a seat the clerk named. The
dispatcher gives each request to a free seat of that role when it is needed, and shelves each builder, QA seat, code
reviewer, judge and planner between steps: it records the seat's conversation for the slice, the seat keeps it until
it is given other work, and any seat of the same role can pick the conversation up later. Conversations belong to slices, not seats, so no seat
holds a slice while it waits and no conversation mixes two slices.

The clerk then stops assigning and relaunching those seats, and stops counting slices in flight and ready ahead: the
rig that provides the dispatcher bounds the slices in flight in each repository. The reviewers still send their
verdicts to the judge, which still sends the builder one list for each commit, and the dispatcher, not the judge,
picks the release manager. "One-runtime review pairs while a runtime is out" is no longer read: the dispatcher asks
you, through the lead, before any review uses two reviewers on one runtime. Every wait keeps its time but a seat
request's, which the dispatcher owns. [`team-shape.md`](startup/team-shape.md) ("Dispatched seats") holds the rules,
and each role file says what changes for it. With the setting off, the team works exactly as it did before it had one.

## Models

Each role has two profiles in `agents/appwrights/agent.yaml`, `<role>-claude` and `<role>-codex`, with the same
guidance. `configurations.yaml` gives each seat its role's profile for its runtime, so a seat moved to the other
runtime while its plan is out keeps its job.

| Model tier | Claude Code | Codex |
| --- | --- | --- |
| top | — | GPT-6 Astra (`gpt-6-astra`) |
| upper | Opus 5.5 (`claude-opus-5-5`) | — |
| workhorse | Sonnet 5.5 (`claude-sonnet-5-5`) | GPT-6.1 Sol (`gpt-6.1-sol`) |
| budget | Haiku 5.5 (`claude-haiku-5-5`) | GPT-6 Luna (`gpt-6-luna`) |

A rig may override any seat's model: set `model` (and `effort`) on the member in your copy of `rig.yaml`.

## Permissions

Every seat launches with permission prompts off (`permission_policy: builtin:yolo`): Claude Code bypasses permissions
and Codex runs unsandboxed. Run it on a machine that holds only what the team should reach.

## Skills

`skills.md` lists every skill the team ships, its source, its pinned commit and the roles that use it, including the
Expo and Callstack skills for the builder, QA and the reviewers. `scripts/sync-skills.py rigs/appwrights` vendors them.

## Versions

The team starts at 0.1.0, in `agents/appwrights/agent.yaml`, and a tag `appwrights-v<version>` marks each release.
