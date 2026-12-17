# This team's shape

Every seat reads this. It names the team's roles, which of them can have more seats or fewer, and how to find a role's
seats. Seats are found by role, never by a name you remember: the team may have grown since this file was written.

| Role | Profiles | Pod | Members in the default team | Can grow | Fewest seats |
| --- | --- | --- | --- | --- | --- |
| Lead | `lead-claude`, `lead-codex` | `orch` | `lead` | No | 1 |
| Peer | `peer-claude`, `peer-codex` | `orch` | `peer`, on either runtime | No | 1 |
| Clerk | `clerk-claude`, `clerk-codex` | `orch` | `clerk-1` | Yes, rarely needed | 1 |
| Planner | `planner-claude`, `planner-codex` | `orch` | `planner-1` | Yes, rarely needed | 1 |
| Backend builder | `builder-backend-claude`, `builder-backend-codex` | `dev` | `backend-1` | Yes | 0, while a frontend builder is left |
| Frontend builder | `builder-frontend-claude`, `builder-frontend-codex` | `dev` | `frontend-1` | Yes | 1 |
| QA | `qa-claude`, `qa-codex` | `quality` | `qa-1`, `qa-2`, one for each builder | Yes, with the builders | 1 |
| Code reviewer | `code-reviewer-claude`, `code-reviewer-codex` | `review` | `reviewer-1`, `reviewer-2`, one on each runtime | Yes, keeping both runtimes | 2, one on each runtime |
| Judge | `judge-claude`, `judge-codex` | `review` | `judge-1` | Yes, rarely needed | 1 |
| Release manager | `release-manager-claude`, `release-manager-codex` | `release` | `manager-1` | Yes, rarely needed | 1 |

The members above are not addresses. A seat's address is its pod and member joined by a hyphen, then the rig:
`quality-qa-1@<rig>`, never `qa-1@<rig>`. OpenRig accepts a row for an address no seat has, and the row sits undelivered
until the stuck sweep finds it, so copy every address from `rig ps` ("Find a role's seats"), never write one from this
table or from memory.

The same holds for every fact a row states: a commit, a count, a seat's runtime or model, a pull request's state, a
branch being current with its base. Read each from its source as you write the row (`git rev-parse`, the command's own
output, `rig ps`, `gh pr view`, and for "current", `git fetch origin` then `git merge-base --is-ancestor origin/<base>
HEAD`), never from memory or an earlier row. Rows that carried a pre-rebase commit, a count nobody had read, an earlier
reviewer's runtime or a pull request named open after it had merged each cost a round.

Each role has one profile per runtime: the `-claude` one for a seat on Claude Code, the `-codex` one for a seat on
Codex. Both carry the same guidance; they differ only in the model and effort they suggest. The default team has
enough seats for two slices at once. A rig grows the roles its work needs, and can shrink a role to its fewest seats.

## Find a role's seats

```sh
rig ps --nodes --rig <rig> --json --full
```

lists every seat with its `profile` and `runtime`, among its other fields. (`--fields` can't ask for a seat's
profile, so take it from `--full`.) A role's seats are the ones with either of its profiles; use the addresses it gives
(`canonicalSessionName`).

## People

A rig may work for more than one person. OpenRig calls whoever gets what isn't addressed to anyone the **default
person** (`rig gateway default` names them). Wherever guidance says "the person":

- about a goal, or the missions, slices and pull requests cut from it, it means the person who set that goal: the one
  the goal's row names, or who sent it;
- about anything else, it means the default person.

Where any person may do a thing, such as merge a pull request or stop a slice, guidance says "a person". With one
person, all three are the same.

## Add a seat

Only a role marked "Yes" above grows. A grown seat takes the next number in its role's pod, such as `backend-2` in
`dev` after `backend-1`, the same profile and start files as the role's other seats on its runtime, and the role's
edges:

- a `delegates_to` edge from `orch.lead`, so its stuck rows escalate to the lead;
- a line for it in `configurations.yaml`, mapping each runtime to the role's profile there, as the role's other seats
  do;
- for a builder, the `startup/review-pair-builder.md` start file, for a code reviewer,
  `startup/review-pair-reviewer.md`, and for a judge, `startup/review-pair-judge.md` and `startup/slice-spec.md`.

Add a QA seat with each builder, so every builder can build at once. Keep code reviewers on at least two runtimes, so
every review pair can have one of each.

To grow a team you haven't launched, add the member to its pod in `rig.yaml`. To grow a running rig, use OpenRig's
`rig add`, which adds a member to an existing pod, or `rig expand`, which adds a new pod; both take the full member
definition, as `rig.yaml` writes it. Don't use `rig grow`: `rig grow` adds only OpenRig's default agent, so the new seat
would lose its role's profile, model and runtime choices. Put the same member in your copy of `rig.yaml` too, so the
seat comes back the next time the rig starts.

## Remove a seat

A role shrinks no further than its fewest seats above: with fewer, some part of a slice has no seat to do it. The lead,
the peer, the clerk, the planner, the frontend builder, QA, the judge and the release manager keep at least one seat
each, and the code reviewers one on each runtime, so every slice can still get a review pair. A rig with no backend
builder still works, because frontend builders take backend slices too. Remove the highest-numbered seat in a pod
first, so a seat added later takes the next number.

Empty the seat first:

1. Tell the lead which seat is going. The lead tells the clerk that owns it, which assigns it nothing new from then on
   and tells the lead once it holds no open row
   (`rig queue list --destination <seat> --state pending,in-progress,blocked`). A builder, QA seat or code reviewer
   finishes its slice first; don't take a slice from it. With seats dispatched, the clerk doesn't choose seats: take
   the seat out of the seat dispatcher's choice the way the rig that provides it says, then wait the same way.
2. **A clerk:** before it goes, the lead gives the worker seats it owns, and the missions it holds, to another clerk.
   The roster's curator moves those seats to that clerk's entry ("Owns: <seats>"), and the clerk taking them becomes
   the curator if the one going was. Its open rows, such as its relaunch rows and the lead's rows for its missions, go
   to that clerk with `--fallback` below.
3. **The judge or a release manager:** wait until it holds no open row, or move its rows with `--fallback` to another
   seat of its role, which carries on from the slice progress.
4. **Any seat:** stop the reminders registered on its session, such as a long-lived seat's context-usage reminder and
   the clerk's time-limit reminder, so none fires at a session that is gone. `rig watchdog list --json` gives each job's
   `jobId` and `targetSession`; stop each job on the seat's session with
   `rig watchdog stop <jobId> --reason "seat removed"`.

To shrink a running rig, use OpenRig's `rig remove`, which takes the member out of its pod and ends its session:

```sh
rig remove <rig> <pod.member>
```

It refuses while the seat holds open rows, unless `--fallback <session>` moves them to another running seat first;
name only a seat of the same role. Take the member, its `delegates_to` edge and its line in `configurations.yaml`,
presets included, out of your copies too, so the seat doesn't come back the next time the rig starts, and the clerk
takes its entry out of the roster. To shrink a team you haven't launched, make only those edits.

## Which seats a slice holds

When the team setting "Seats are dispatched" is on, none of this section's rules for choosing, naming, freeing or
relaunching a seat apply: the seat dispatcher chooses each seat when it is needed, as "Dispatched seats" below says.
What it says about several clerks still holds. When the setting is off, as by default:

The clerk is the only role that assigns worker seats (builders, QA seats, code reviewers and planners), by the rules
below, so two slices never take the same seat. The lead decides what is built and when; the clerk decides which free
seat does it. Anything these rules don't settle goes to the lead.

With more than one clerk, each owns its own worker seats, and no seat belongs to two: when a clerk is added, the lead
splits the seats between them, and the roster's curator writes each clerk's seats in its entry. A clerk assigns only
from its own, and each mission stays with one clerk, the clerk that took its goal, which the lead sends the mission's
later work to. Wherever a role file says "the clerk", it means the slice's clerk: the one its handoff names
(`clerk=<session>`), or the one its mission's progress names ("Clerk: <session>"). Send each row about a slice there.

- **Free:** a seat is free when it holds no open row on another slice
  (`rig queue list --destination <seat> --state pending,in-progress,blocked`).
- **Builder and QA:** once the lead has locked a slice's spec and the slice is ready, the clerk names one free builder
  of the slice's kind and one free QA seat, and sends each a row for the slice, naming its judge. Both hold the slice
  until the judge has judged it, QA parking its row between commits.
- **Review pair:** when QA first records PASS on the slice, the builder asks the clerk, which names two free code
  reviewers on different runtimes and sends each a row for the slice. They hold it, parked between commits, through
  every fix round, until the judge has judged the slice and sent it on. A reviewer whose slice is between commits (its
  pair row parked, and no commit row of that slice open for it) may be named to one more slice's pair, so a fix round
  doesn't hold two reviewers idle: it takes commit rows in the order they arrive, and holds pairs on two slices at most.
  When the team setting "One-runtime review pairs while a runtime is out" is on and `rig ps` shows every reviewer on
  one runtime at its usage limit, the clerk may pair two reviewers on the other runtime instead: two
  different models, one a model tier above the builder's. It checks at every new pairing, so new pairs go back to one of
  each once the other runtime has room, and the slice progress records each pair's models and why it shared a runtime.
- **No free pair:** when no two free reviewers are on different runtimes, the slice waits for one to free up, unless
  the clerk can pair two on one runtime as above. When the team has reviewers on only one runtime, the clerk asks
  the lead, which asks the default person. When they agree, the clerk pairs two reviewers on that runtime.
- **After publishing:** a failing CI run or a conflict goes to the lead, which decides the fix or when to rebase and
  sends it to the clerk. The clerk gives it to a free builder of the slice's kind and a free QA seat, the same ones
  when they are free, and to a free review pair again when the slice's own diff changes, or as "A conflict-only
  rebase" says for a conflict-only one. A rebase that waits for
  another pull request to merge holds no seat until it has: only the clerk's row waits, on that merge. Each round ends
  at the judge's judgement of its commit, which releases its seats, as the first round's does.
- **Planner:** the person's goals come to the clerk, and the lead sends it each slice to re-cut, survey for work and
  question that needs reading code. The clerk hands each to a free planner, and passes the lead a goal its rules don't
  settle.
- **Judge:** the clerk names a slice's judge when it hands the slice on: with more than one judge, the one with the
  fewest open rows. The judge passes the hard or risky slices to the lead (below).
- **Release manager:** the judge, not the clerk, gives each judged slice to the release manager that already holds its
  mission's other slices, or else to the one with the fewest open rows, so one release manager sees each mission's merge
  order.

A seat closes its row on a slice when the clerk tells it the judge, or the lead, has released it.

## Dispatched seats

This section applies only when the team setting "Seats are dispatched" is on. Each role file says what changes for it,
under "When seats are dispatched"; where it and the rest of that file differ, it wins.

- **Seat request:** a request for a role, not a named seat, to take a slice's next step.
- **Seat dispatcher:** a program the rig provides, reached through the team setting "Seat request command". It turns
  each seat request into an ordinary hand-off row to a free seat of that role, chosen when it is needed, so seats still
  claim and close rows. It also starts seats fresh, so the clerk no longer assigns or relaunches worker seats.
- **Shelve:** once a worker seat has sent a seat request and is idle, the dispatcher saves its conversation for that
  slice and starts the seat fresh. Any seat of the same role may later pick that slice's conversation up, as its own
  conversation or as a hand-off carrying a transcript of it. Conversations belong to slices, not to seats.

### Send a seat request

`<seat request command>` below stands for the setting's value:

```sh
<seat request command> <role> --slice <mission>/<slice> --summary "<one line>" --body-file <file> \
  [--note-file <file>] [--commit <sha>] [--kind backend|frontend] [--after-merge <owner>/<repo>#<number>]
```

- **The role** is one of `builder`, `qa`, `review`, `judge`, `release`, `lead` and `planner`. `review` asks for the
  slice's review pair: the dispatcher gives it two separate reviewer conversations on different runtimes, which stay
  independent as a pair's reviews always do.
- **Work that isn't a slice,** such as a planner's goal or a combined check of several pull requests, gives
  `--work <id>` in place of `--slice`: the id of the row that carries it.
- `--body-file` holds what the receiving seat needs, as a row's body would; `--note-file` holds your "Where I am" note
  (below); `--commit` names the commit the step is for; `--kind` says which builder a slice needs; `--after-merge` holds
  the request until that pull request has merged, which the dispatcher checks itself.
- **It returns at once.** Never wait on it, or for the seat it reaches.

### When your next step is another role's

A builder, QA seat, code reviewer, judge or planner whose next step belongs to another role:

1. Adds to the "Where I am" section of the slice's progress what it did, what it decided and what comes next:

   ```sh
   rig scope slice progress <slice> --mission <mission> --section "Where I am" --add "<your seat>: <note>"
   ```

2. Runs the seat request command, with `--note-file` holding that same note.
3. Blocks its own row on the slice on `external:dispatch`, and ends its turn:

   ```sh
   rig queue block <your row> --on external:dispatch --wake-after 168h \
     --continuation "seat request: <role> for <slice>: <its summary>"
   ```

   When `--work` names a row the seat holds, the dispatcher hands that row itself on, and may do it before the block
   runs: a block refused because the row is handed off or done means it has gone on, so end the turn.
   It doesn't close that row: the dispatcher hands it on or closes it. It never waits for the other role, and never
   checks on it. The wake is only a backstop. `--wake-after` takes seconds, minutes or hours, such as `90s`, `15m`
   or `2h`: a week is `168h`, and OpenRig refuses `7d`.
4. Works only on the slice its current row names. It never starts a row for another slice in the same conversation:
   the dispatcher switches the seat to it.

A hand-off the dispatcher makes may say the slice's conversation moved from another seat, and carry a "Where I am" note
and a transcript of that conversation. That history is your own earlier work on the slice: carry on from it, and don't
ask anyone to repeat it.

A seat's part in a slice ends when the slice is released, as before: when a row tells you the judge, or the lead, has
released the slice, add your retrospective note and close your row on it. A row still blocked on `external:dispatch`
when the slice is released is the dispatcher's to close, and its seat may never wake on it again, so add a
retrospective note whenever something cost you time, before you send the request. The dispatcher starts seats fresh:
a seat never relaunches itself.

### Who asks for whom

These replace the rows one seat sends another, and the clerk's assignment, in "Which seats a slice holds":

- **Builder:** QA with `qa --commit <sha>`; after QA's first PASS, the review pair with `review --commit <sha>`. A new
  commit after findings goes to `qa`, then to `review` again. It tells the judge the slice is done with `judge`, and
  asks the lead a scope question with `lead`.
- **QA:** its results go back to the builder with `builder`, the findings in the body; a NOT-CLEAR goes to the judge
  with `judge`.
- **Code reviewers:** record their verdicts with `rig proof add` as before, and send findings back with `builder`. The
  two reviewers stay independent: neither is ever told the other's findings before recording its own.
- **Judge:** a routine judged slice goes on with `release`, and the dispatcher picks the release manager, keeping a
  mission's slices together. A hard or risky slice goes to the lead with `lead`. Each round's fixes go out as `builder`
  requests.
- **Lead:** its answer goes back as a seat request to the role that asked: `judge`, `builder` or `planner`.
- **Planner:** takes its work as `--work <id>`, and hands its cut or answer to the lead with `lead`.
- **Release manager:** a combined check of several open pull requests in one repository is `qa --work <id>`.
- **Clerk:** hands each locked slice in the ready set on with `builder --slice <mission>/<slice> --kind
  <backend|frontend>` and its brief, a rebase that must wait for another pull request to merge with
  `builder --after-merge <owner>/<repo>#<number>`, and a clear goal to a planner with `planner --work <the goal's row>`.

The dispatcher never pairs two reviewers on one runtime on its own: before any review would use two reviewers on one
runtime, it asks the default person, through the lead, and the slice waits for the answer. The seat dispatcher's row says how
to record the default person's answer: run the command it names, then close the row. The team setting
"One-runtime review pairs while a runtime is out" is not read.

### Shelving, and the seats that aren't shelved

Builders, QA seats, code reviewers and judges each shelve one conversation for each slice, a slice's two reviewers one
each; a planner one for each row of work it takes. A planner that asks a person blocks its row on that decision as
"Asking the person" in its role file says and ends its turn: the dispatcher shelves it, and gives the conversation
back to a planner when the answer comes.

The lead, its peer, the clerk and the release managers aren't shelved. A release manager is no longer started fresh
after each slice it delivers: it hands over at 85% context like the other long-lived seats ("Fresh seats and
long-lived seats"), and the dispatcher may also start it fresh while it is idle and holds no slice, so keep in the
record what a wake would need.

## Taken issues

An issue with an assignee is taken: someone is working on it outside this team, such as the person fixing it on their
own machine. The team leaves a taken issue alone, and stops building one that is taken while it works on it. Check an
issue with:

```sh
gh issue view <issue link> --json assignees --jq '[.assignees[].login] | join(", ")'
```

Nothing printed means nobody has taken it. The only exception is a ticket the planner claimed for its own `wayfinder`
map, which `wayfinder` assigns as it works: that one is the team's.

A slice's `SPEC.md` lists the issues it answers under `issues:`. Since someone may take one at any time, they are
checked:

- by the planner, before it plans an issue;
- by the clerk, before it hands a slice on, and at each time-limit check for every open build;
- by the release manager, before it first publishes a slice.

A seat that finds one taken sends the lead a row naming the slice, the issue and who has it. The lead stops the slice,
or has it re-cut without that issue, and tells the person who set the slice's goal.

## Slices the judge passes to the lead

The judge sends a routine slice straight to a release manager. It passes a slice to the lead instead, with the proof
and what it recommends, when any of these holds:

- a disagreement between the builder and a reviewer or QA is still not settled after one fix round;
- QA records NOT-CLEAR on one of the slice's commits: it couldn't tell;
- the recorded proof doesn't show an item of the proof contract directly: nothing recorded shows it at the commit,
  only a message, an inference or a check of something else;
- the slice is marked risky, as the team settings' "Risky slices" says. By default its SPEC's frontmatter says
  `risky: true`.

The judge checks each slice against this list, and the lead decides the slices it passes; their role files say how.

## A docs-only fix

A fix commit is docs-only when it answers only non-blocking findings (CONCERNING ones and suggestions) and changes
only documentation: no code, test or configuration, no guidance or skill a seat reads and acts on, and nothing an item
of the proof contract covers. When unsure, it isn't docs-only.

A docs-only fix goes only to the seat that raised the finding it answers, and to QA as well when it touches something
QA's proof covered. Its commit row says it is docs-only and names the lines it changed. The other seats' PASSes at the
commit before it carry forward once the judge has read the diff and agrees. Every other fix commit goes to QA and then
to both reviewers.

With seats dispatched, the builder sends a docs-only fix with `review`, its body saying it is docs-only, naming the
finding it answers and the review that raised it (`rev1-r1` or `rev1-r2`), and with `qa` first when it touches what
QA's proof covered. The reviewer whose finding it doesn't answer records nothing, and sends `builder` saying so.

## A conflict-only rebase

A rebase is conflict-only when `git range-diff` shows the slice's commits unchanged except where it resolved
conflicts with the new base. When unsure, it isn't conflict-only. Whatever checks it, a conflict whose resolution needs
a judgement about someone else's change goes to the lead first.

The team setting "A conflict-only rebase is checked by" says what checks one: `one reviewer`, by default, or `CI and
the judge`.

### One reviewer

Once QA passes it, a conflict-only rebase goes to one reviewer, not a pair: one of the slice's earlier pair when it is
free, otherwise any free reviewer. It reviews the range-diff and each resolved conflict against both sides, not the
whole slice. The builder's commit row says it is a conflict-only rebase and names the files whose conflicts it
resolved. The pair's PASSes at the commit before the rebase carry forward once that reviewer has passed the rebase and
the judge has read the range-diff and agrees. A resolution that changes what either side does is still conflict-only
when it keeps both sides' intent, and the reviewer says how; when it doesn't, the rebase goes to a pair.

With seats dispatched, the builder sends a conflict-only rebase with `review`, its body saying it is conflict-only and
naming the files it resolved. The `rev1-r1` reviewer reviews it; the `rev1-r2` reviewer records nothing, and sends
`builder` saying so.

### CI and the judge

Read only while "Builders open a draft pull request" is on: CI at the rebased commit stands in for QA's run. With that
setting off, with "CI runs on the draft" off, or in a repository whose CI doesn't run on the draft, a conflict-only
rebase goes as "One reviewer" says.

1. **The builder** pushes the rebased commit to the slice's pull request and, once its CI is green ("Waiting on CI"),
   hands it straight to the judge, with no QA and no reviewer. Its row says it is a conflict-only rebase, names the
   commit before the rebase, the files whose conflicts it resolved and the CI run, and holds the output of
   `git range-diff <old base>..<old head> <new base>..<new head>`. Red CI from the change is a fix, handed on where the
   slice stands.
2. **The judge** reads CI at the commit and runs the range-diff itself. When only the resolved conflicts changed, and
   each resolution keeps what both sides do, it carries QA's and the pair's PASSes at the commit before the rebase
   forward, with no delta check, and judges the slice at the rebased commit, citing the range-diff and the run.
3. **Anything else goes back.** When the slice's own diff changed beyond the resolved conflicts, or a resolution changes
   what either side does, the judge sends the rebase back to the builder, which hands it on as a fix: to QA, then to
   both reviewers.

With seats dispatched, the builder sends it with `judge --commit <sha>`, never `qa` or `review`, so no QA seat or
reviewer is asked; the judge sends one it doesn't carry forward back with `builder`. With seats not dispatched, the
builder hands it to the judge with a row and asks the clerk for no reviewer, and the slice's QA seat stays parked
until the judge has judged; one the judge sends back gets a pair as a rebase that changed the slice's own diff does.

## Drafts, CI and review rounds

Four team settings change how a slice moves between building, QA, review and the judge. "Builders open a draft pull
request", "Review fixes go straight to the reviewers" and "Blocking review rounds before the judge steps in" are off by
default, and with those three off the team works as the rest of this file and the role files say. "CI runs on the
draft" is on by default, and read only while "Builders open a draft pull request" is on. While one changes the rules,
where this section and a role file differ, this section wins.

### A draft pull request from the first check

With "Builders open a draft pull request" on, and "CI runs on the draft" on as by default, CI runs on every commit while
QA and the reviewers work, rather than once the slice is judged:

- **The draft.** At its first hand-off to QA, the builder pushes the slice's branch and opens its pull request as a
  draft, one in each repository its `SPEC.md` lists, with the repository's usual tools (`git push`, then
  `gh pr create --draft`). Its title says what a user gets; its body says it is a draft so that CI runs, and that the
  release manager writes the description once the slice is judged. The builder records each link in the slice progress
  (`Draft: <pull request link>`), and pushes every later commit to the draft before handing it on: a rebase with
  `git push --force-with-lease`, and only to a branch this team opened.
- **CI's result.** Each push runs the repository's CI, which is the full suite for that commit. QA reads it rather than
  running what it covers. The builder reads it for each commit it hands to the reviewers, waiting as "Waiting on CI" in
  "Waits" says, and reads it again each time it picks the slice up. A run that is red from the change sends the slice
  back to the builder: the fix is a new commit, handed on where the slice stands. A run that is red from something
  outside the change, such as a flaky test or an outage, is re-run once (`gh run rerun <run> --failed`), and the row
  says so.
- **A verdict counts only at green CI.** The reviewers don't wait for CI: they review a commit while its CI runs. A
  review's PASS counts only at a commit whose CI is green. The builder tells the judge the slice is done only once both
  reviews and CI have passed at one commit, and the judge reads CI at that commit before it judges.
- **Publishing** marks the draft ready instead of opening a pull request. Everything else the release manager does
  when it publishes still happens: the title, the description, the merge gate, the labels and the links.
- **A repository whose CI doesn't run on a draft:** when no check has started on a pushed commit 10 minutes after the
  push (`gh pr checks <pull request link>`), the builder records that in the slice progress, and the slice goes on as
  "A draft that runs no CI" says. A repository with no CI at all goes on as though "Builders open a draft pull request"
  were off, keeping its draft: QA runs its layers, a review fix goes through QA, and verdicts count without CI.

### A draft that runs no CI

With "CI runs on the draft" off, the builder opens the draft and pushes each commit to it as "A draft pull request from
the first check" says, but the repositories' CI skips drafts, so a fix round costs no CI and nothing waits on CI until
the release manager marks the draft ready:

- **No CI in the loop.** The builder pushes each commit to the draft before it hands it on, and waits on no CI. QA runs
  its layers itself, as its guidance says for a slice with no draft. The builder runs the tests the change can reach,
  and QA and the reviewers read that run rather than repeat it ("One wide run for each commit, the builder's" in "One
  machine, shared"). A review's PASS counts at its commit, and the judge judges without CI.
- **CI runs once, when the draft is marked ready.** Once the slice is judged and has passed any check together, the
  release manager publishes the draft and marks it ready, which runs the repository's CI, its full suite, once. It
  waits on that run as "Waiting on CI" says, and tells the person the pull request is ready only once the run is green.
- **A red run from the change** goes back to draft (`gh pr ready --undo <pull request link>`), so the fix round runs no
  CI either. The release manager records the run in the slice progress and sends the failure straight to the slice's
  builder, naming each failing test and the commit, with the log excerpt. The builder runs those tests first, then the
  tests its fix can reach, fixes them in a new commit and hands it on as a fix for review findings: straight to both
  reviewers while "Review fixes go straight to the reviewers" is on, otherwise to QA first. The judge judges again at
  the fix, and the release manager marks the draft ready again, which runs CI again. A red run from something outside
  the change is re-run once, as the release manager's "Watch CI" says.
- **After the pull request is ready,** a push runs CI as on any ready pull request, such as a rebase the clerk asks
  for, and the release manager watches it.

### Review fixes go straight to the reviewers

With "Review fixes go straight to the reviewers" on, QA and the reviewers each see a slice in one stretch. It is read
only while "Builders open a draft pull request" is on, since CI on each fix stands in for QA's checks; with "CI runs on
the draft" off, the builder's run of the tests the fix can reach, which both reviewers check, stands in for them, and
CI runs once the draft is marked ready.

1. **Build and QA, until QA passes.** A fix for QA's findings always goes back to QA.
2. **Then build and review.** A fix for review findings, or for a red CI run once QA has passed, goes straight to both
   reviewers together, as one round, with no QA. "A docs-only fix" and "A conflict-only rebase" still choose which
   reviewers see it. A rebase goes to QA first, as before, unless "A conflict-only rebase" sends it to the judge.
3. **The judge closes it out.** Once both reviews have passed at one commit, with green CI there while "CI runs on the
   draft" is on, the judge reads what the slice's own diff changed since QA's last PASS: `git diff <QA's commit> <the
   commit>`, or `git range-diff` when the slice was rebased in between. When it changed only tests, docs or proof files, the judge carries QA's PASS forward,
   citing that diff. When it changed any production code, the judge asks QA for a **delta check**: only that diff, and
   the rows of the spec and its proof contract the diff touches, not a full sweep. QA records it at the commit and
   tells the judge. A BLOCKING delta check goes to the builder, whose fix goes to QA and then to both reviewers.
   Then the judge judges as before.

### When the judge steps in

"Blocking review rounds before the judge steps in" sets how many review rounds may block before the judge gives the
builder one direction. A review round is both reviews of one commit, and it blocks when either review records
BLOCKING. This is apart from "Disagreement rounds before the person is asked", which counts only rounds where the
builder and a reviewer or QA disagree; the findings here may be ones the builder agrees with and keeps not quite
fixing.

Once a slice's blocking rounds reach the setting, the builder doesn't start the next fix. It sends the judge the
findings of each blocking round and the fix it made for each, by commit. The judge reads them against the code and
gives one direction: what the findings have in common, and the cases the next fix must cover, such as "this is one
rule: mark every field; these are the fields". It records the direction in the slice progress
(`Direction after review round <n>: <direction>`) and sends it to the builder, whose next fix follows it. Each later
round that blocks goes to the judge the same way. When the setting is none, as by default, the judge doesn't step in.

### Who asks for whom in these rounds

With seats dispatched:

- **The builder** sends a review fix with `review --commit <sha>`, not `qa`. While "CI runs on the draft" is on, after
  a `review` request it blocks its row on `external:ci`, timed as "Waiting on CI" says, rather than on
  `external:dispatch`: the dispatcher shelves it and brings the conversation back when the wake fires. Once CI is
  green, or once it has sent a fix for a red run, it blocks on `external:dispatch` as usual. When the reviews reach it
  first, the dispatcher closes that waiting row, so it reads CI at the commit then. With "CI runs on the draft" off, it
  blocks on `external:dispatch` straight away. To have the judge step in, it sends `judge`, summary
  `"<slice>: review round <n> blocked; direction wanted"`.
- **The release manager**, with "CI runs on the draft" off, sends a red run from the change to the slice's builder
  with `builder --slice <mission>/<slice>`, the failing tests and the commit in the body.
- **The judge** sends its direction with `builder`, and a delta check with `qa --commit <sha>`, its body naming the
  diff and the rows to check.
- **QA** sends a delta check's result back with `judge`, not `builder`.

With seats not dispatched, the same moves are rows: the builder hands a review fix to both reviewers as commit rows and
waits on CI before it blocks on their rows; it asks the judge for a direction with a row and blocks on it, and the
judge hands that row back with the direction; the judge gives the slice's QA seat a row for a delta check, blocks on
it, and QA closes it with its result.

## Fresh seats and long-lived seats

With seats dispatched, the dispatcher starts every seat fresh, never the clerk: builders, QA seats, code reviewers,
judges and planners are shelved between steps, and a release manager is long-lived ("Dispatched seats"). When the
setting is off, as by default:

**Builders, QA seats, code reviewers and planners start fresh for each piece of work.** Once such a seat has closed its
rows on a slice (a planner: its row on the work it took) and holds no other claimed row, the clerk relaunches it:

```sh
rig seat launch <seat> --fresh --stop --reason "<slice> done"
```

It keeps its address and gets its start steps again, but remembers nothing of the slice. So before you close your row,
put whatever the next seat would need into the record: the slice progress, the spec or the proof. A seat never
relaunches itself.

**The release manager starts fresh after each slice it delivers.** It holds a parked row on each pull request it
waits on, so the clerk relaunches it once it has closed its row on a delivered or stopped slice, holds no pending or
in-progress row and is idle. Its parked rows carry over: each wakes the new session as it would have woken the old
one, and its continuation says what to resume. So, as for the seats above, keep in the record what you would need
when one wakes.

**The lead, its peer, the clerk and the judge are long-lived:** they hold work across slices. Each of them, and the
release manager, since a run of slices may never leave it free, registers one reminder on its own session when it
starts, unless `rig watchdog list` already shows it:

```sh
rig watchdog register --policy context-usage-threshold --target-session <your session> --registered-by <your session> \
  --interval-seconds 600 --threshold-percent 85 \
  --message "Context at 85%: hand this seat over (retiring-and-inheriting-a-seat)."
```

When it fires, hand the seat to a fresh successor as OpenRig's `retiring-and-inheriting-a-seat` skill says, rather
than waiting for compaction. The reminder covers one session, so the successor registers its own.

**A runtime can stop mid-turn,** on a quota or a provider's content filter, and the seat that takes the row over has
only what you left on disk. So keep your work on a slice there as you go, in a folder of your own in the slice's
proof folder, `<workspace>/missions/<mission>/slices/<slice>/proof/<member id>-<short commit>-work`: each fault or
scratch script, its log with the exit status and summary line, the commit and worktree it ran on, and your findings so
far, written down as you reach them. In slice 156 a reviewer's quota ran out after its fault runs and a successor
checked them from the scripts and logs it had kept; in 157 a filter stopped a reviewer that had kept one reproducer,
and the review started again. A seat that takes over a row reads that folder first.

## Worktrees

Every worktree the team makes lives outside the repository's clone, under the workspace its missions live in:
`<workspace>/worktrees/<repository>/<name>`, where `<workspace>` is `$OPENRIG_WORK_ROOT` when it's set, as OpenRig
itself reads it, and otherwise `rig config get workspace.root`. A worktree inside the clone, such as under its `.worktrees/`, sits below the clone's own config files, and a build that walks up the
tree for one (a `tsconfig.json`, for example) reads the clone's and can fail or check the wrong settings.

- **A slice's worktree** is `<workspace>/worktrees/<repository>/<slice>`: the clerk names it as `worktree_path`, and
  the builder makes it.
- **A seat's own worktree of a commit,** for QA or review, is `<workspace>/worktrees/<repository>/<slice>-<member
  id>-<short commit>`, so no two seats share one.
- **A fault worktree** is the worktree it faults, with `-faults` on the end, at the same commit. Fault runs and scratch
  tests edit only there, so lint, typecheck, test runs and your sub-agents in the first worktree read the commit as it
  is. In slices 132, 156 and 157 a fault edit or a scratch test in the worktree they were reading made each check run
  again; a scratch test under `tests/` is in typecheck's path too.

Make one from the clone, at a fresh base: `git -C <clone> fetch origin`, then
`git -C <clone> worktree add <path> <commit>`, or for a new slice
`git -C <clone> worktree add -b <branch> <path> origin/<base branch>`. A fresh worktree has no dependencies: install
them the way the repository documents it (its install target, and its pinned tool versions) before its first check, or
that check fails for a reason that isn't the change. QA and the reviewers remove their own with `git worktree remove`
once their row closes. The release manager removes a slice's worktree, and its local branch, once the slice is
delivered ("Close the slice" in its role file). Each seat removes its own fault worktrees once its row on the slice
closes.

## One machine, shared

Seats often run on one machine, so a fixed port and the machine's capacity are shared too.

- **Fixed ports.** Before you start a server on a fixed port, check nothing is listening on it
  (`lsof -iTCP:<port> -sTCP:LISTEN`). If something is, use another port where the repository lets you choose one;
  otherwise wait for it, as "Waits" says, and never stop another seat's process.
- **Full suites run on CI.** Locally, run the repository's quick checks (its build, lint, typecheck and fast test
  target) and the test files that bear on the change, even where those start a container. Never run its full suite:
  the pull request's CI runs that, and on a shared machine two at once make both time out with a failure that says
  nothing about the change. Where the repository's `AGENTS.md` names its local test commands, those are the ones, and
  where it names a command that runs the tests a change can reach, such as `make test-changed`, that is how the
  builder runs the tests that bear on the change, as the next item says; when that command would run everything, run
  what the `AGENTS.md` says to for that case, or the change's own test files, and leave the rest to CI.
  Only for a repository with no CI on its pull requests does QA run the full suite, one run at a time across the rig:
  if another seat's run is going (`docker ps`, or the process list), wait for it rather than starting yours beside it.
- **One wide run for each commit, the builder's.** The tests a change can reach (the command the repository's
  `AGENTS.md` names for them, such as `make test-changed`, or else the test files that bear on the change) run once
  for each commit, by the builder that made it, before it hands the commit on: a fix's commit and a rebased commit as
  much as the first. The builder keeps that run's log in its work folder ("A runtime can stop mid-turn" in "Fresh seats
  and long-lived seats"), with the command, the commit, the exit status and the summary line, and names the log in the
  commit row. QA and the reviewers don't run that command again. Each reads the builder's log and checks that it ran
  the repository's command at the commit in hand and passed: a log that is missing, at another commit or red is
  BLOCKING, and goes back to the builder. Each runs the slice's own tests instead: the test files the commit adds or
  changes, and any test a check or finding of its own needs. In slice 147 the builder, QA and both reviewers each ran
  `make test-changed` at one commit, 13 to 14 minutes a run under the test lock and about half of the review on Codex,
  while CI ran the same tests in under 5 minutes.
- **One test run at a time for each seat, with at most two workers.** A seat, its sub-agents included, starts no test
  run while another of its own is going, and a parallel runner (`pytest -n`, a runner's workers) takes at most two.
  Several runs from one seat at once loaded a shared machine past its cores, and their containers timed out. Where
  the rig gives a test lock (a command on the seats' PATH that queues test runs), run every test command through it.
- **Shell habits that cost reruns.** Each of these cost a seat a rerun or a wait that never ended:
  - Wait on a process by its PID, or on a file it writes when done. `pgrep -f` and `pkill -f` match the shell running
    them, so a wait loop on a pattern never ends.
  - Read a run's result from its exit status and its summary line. Grepping its log for "failed", or reading only its
    first or last lines, misses failures reported in other words or elsewhere in the output: a lint run piped through
    tail hid its errors.
  - Pytest's exit status 5, "no tests ran", is a failed run, never a pass: a filter (`-k`, a path, a marker) that
    matched no tests reports no failures and tests nothing.
  - A fault run (an edit made to show a test turns red) runs in a fault worktree ("Worktrees"), and prints
    `git diff --stat` before the tests run, to show the edit applied. An edit that didn't apply ran the tests against
    the unchanged code, and the run proved nothing.
  - A fault run also shows the test ids it ran (`pytest -v`, or the runner's own list), and reads its red from the
    assertion it aimed at. Aim it at a test that runs the real code: a test that stubs or mocks out the code under
    fault stays green whatever the edit does. Run it without an xfail mark or a wrapper that turns a failure into a
    pass, since either reports the fault as expected. Four fault runs in one retrospective proved nothing this way.
  - Run a command that may outlast your tool's foreground limit (Claude Code's is 10 minutes) in the background with
    its log in a file, rather than letting the limit cut it off, and end your turn with your row blocked on it ("On a
    run of your own" in "Waits"), never a loop or a sleep that waits for it.
  - A script that edits code to test it (a mutation or fault run) sets `PYTHONDONTWRITEBYTECODE=1`: an edit of the
    same size within the same second reuses the old bytecode, and the run tests the code you didn't mean to.
  - Give `rig proof add --candidate-sha` the full `git rev-parse` output: it stores a typo unchecked.

## Proof in a workspace of the rig's own

`rig scope` and `rig proof add` read `$OPENRIG_WORK_ROOT`, but `rig proof show` and `rig proof judge` ask the daemon,
which resolves a scope under its own `workspace.root`. So when `$OPENRIG_WORK_ROOT` is set to a workspace the daemon's
catalog knows as a project, prefix the scope with that project's id wherever this guidance writes
`<mission>/slices/<slice>` for either: `rig proof show <project>:<mission>/slices/<slice>` and
`rig proof judge <project>:<mission>/slices/<slice>#<item> ...`. Without it they answer `scope_missing`. The rig's
settings or its own files name the project; if nothing does and you get `scope_missing`, ask the lead.

## Waits

Every wait is a queue block with a wake or on another row, never a loop of checks. Block on the row whose closing is
the thing you wait for:

- **On a row:** block on it (`--on <qitemId>`), which clears when that row closes. Claiming it doesn't. A seat's
  answer, a decision of the lead's, a slice's release: each has a row that closes when it comes, so wait on that row.
- **On `external:` only when no row stands for the wait:** CI, a merge, the person, another team:
  `rig queue block <row> --on external:<what> --wake-after <time> --continuation "<what to check when it fires>"`.
- **On a run of your own:** a test run of yours, or any command you left going in the background, is a wait like
  the others. Before your turn ends while it runs, block your row on it, with a wake as the backstop:
  `rig queue block <row> --on external:test-run --wake-after 15m --continuation "read <log>: exit status and summary"`.
  Your runtime's notice that the command finished wakes you, and a later block or hand-off moves the row on; where the
  runtime gives no notice, the wake does. If the wake comes first, the run is still going while its log has no exit
  status: block again. A row left in progress meanwhile reads as parked, since `rig parked` counts a seat idle at its
  prompt with an open row as stopped, whatever runs in its background: on 17 Dec 2026 two builders each read parked
  for the whole of their test runs.
- **A merge names its pull request:** `external:merge:<owner>/<repo>#<number>`, such as `external:merge:acme/api#42`,
  one pull request to a gate. For several, block on the first still open and, when it wakes, on the next. Something
  outside the seats may clear these gates as soon as the pull request merges or closes, with `rig queue resolve`,
  which wakes the row with the news, so name the pull request exactly. Your own `--wake-after` stays as the backstop.
- **Paused work holds no rows:** a pause lives in its mission's status and progress, not in the queue (the lead's
  "Stop and pause"). Close a row whose work is paused, rather than blocking it.

Block on what the work itself waits for, not on whatever is busy now: a slice that waits for another to merge blocks
on the release manager's row for that slice, or on that pull request's merge gate, not on a builder's row that may
close first. A block on a row still takes a `--wake-after` as a backstop, in case its seat forgets to close it: within
a slice (a builder's commit rows and rebase row, QA's and the reviewers' parked slice rows) it is 15m. Waits outside a
slice keep their own times, such as the release manager's CI and merge waits and the lead's 24h on a goal.

With seats dispatched, two more rules hold:

- **A seat request is `external:dispatch`:** the row you block on it waits with a week's backstop, `168h`, as
  "Dispatched seats" says, since the dispatcher, not a seat, moves it on.
- **A wait on a person has a short timer, and its wake reminds them:** 4h on the lead's rows, 2h on a planner's. When
  it fires with no answer, send the person a one-line reminder of the question, on the same row or channel, and block
  again; don't do the work again or ask anew. A wait on something inside the team keeps its long backstop: its own
  event wakes it.

When a wake fires, run `rig queue show <row> --full --json` first, then check, and block again or carry
on. A row you hold while it still waits is blocked again before your turn ends: a claimed row left open trips the
stuck sweep, which tells the lead.

### Waiting on CI

Don't poll CI. Block your row on it with a wake, timed from how long the workflow usually takes:

```sh
rig queue block <row> --on external:ci --wake-after <wait> --continuation "check CI on <pull request link> at <commit>"
```

Work out each wait like this:

1. **Its usual time.** Take the median duration (`updatedAt` minus `startedAt`) of the workflow's last 10 successful
   runs: `gh run list --workflow <workflow file> --status success --limit 10 --json startedAt,updatedAt`. The median,
   so one stuck or very fast run doesn't skew it. With several workflows on the pull request, time the slowest. Work
   it out once per pull request, record it in the slice progress so a later session keeps it ("CI median for <pull
   request link>: <seconds>s, from <workflow file>"), and reuse it for every wait after, through fix commits and
   re-runs.
2. **The first wait** is the median minus how long the current run has already been going (its `startedAt`, from
   `gh run list --commit <commit> --json startedAt,workflowName,status`; a re-run keeps its first `createdAt` but
   gets a new `startedAt`). A pull request opened 2 minutes into a 4-minute run waits about 2 minutes.
3. **Still running at the wake:** wait about a quarter of the median, not a whole median again.
4. **A new run starts over.** A fix commit, or a re-run of a flaky job, goes back to step 2 for that run.
5. **Stuck:** a run going for more than three times the median, or 15 minutes if that's longer, is stuck. Say so on the
   pull request and tell the lead, rather than waking again.
6. **No history:** for a new workflow, or one with no successful runs, count its median as 15 minutes.

Never wait less than 2 minutes. When the wake fires, run `rig queue show <row> --full --json`, then check the run
(`gh run list --commit <commit> --json status,conclusion,url,workflowName`).

## Rows and their summaries

Every row a seat makes or hands on (`rig queue create`, `rig queue handoff`, `rig queue handoff-and-complete`) has a
`--summary`: one line saying what the row is about and what it needs, such as `"<slice>: <what>"`. It is what every
listing shows, so a row without one can't be told from the others without opening it.

A decision goes in a row, never only in a closing note. When a seat is blocked on a row you hold and you answer it,
hand the row back to that seat with the answer in its body, so the waiting seat wakes and reads it there:

```sh
rig queue handoff-and-complete <the row> --to <the seat blocked on it> --summary "<slice>: <decision in a line>" \
  --body-file <your decision and why>
```

An answer you put in the record instead, such as a line in the slice progress or a judgement, needs only a closing
note saying where it is.

A row that reaches you but is meant for another seat, you hand on to that seat with `rig queue handoff`, with no
note back to whoever sent it.

## Earlier sessions

When the record falls short, a seat's earlier sessions can still answer. `rig ask <rig> "<question>" --seat <seat>`
searches every session the seat has had, and `rig ask <rig> "<question>" --wake <member>@<rig>@<n>` asks one past
session directly (1 is the newest) and lets it rest again. Put what you learn into the record, so nobody asks twice.
