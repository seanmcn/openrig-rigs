# This team's shape

Every seat reads this. It names the team's roles, which of them can have more seats, and how to find a role's seats.
Seats are found by role, never by a name you remember: the team may have grown since this file was written.

| Role | Profiles | Pod | Seats in the default team | Can grow | Also does |
| --- | --- | --- | --- | --- | --- |
| Lead | `lead-claude`, `lead-codex` | `orch` | `lead` | No | the seat the person talks to |
| Clerk | `clerk-claude`, `clerk-codex` | `orch` | `clerk` | No | the watchdog of the lead, the planners and the release managers |
| Planner | `planner-claude`, `planner-codex` | `orch` | `planner-1` | Yes, rarely needed | keeps the slices ready ahead |
| Builder | `builder-claude`, `builder-codex` | `dev` | `builder-1` | Yes | every kind of slice: API, database, policy and the app; opens its pull request as a draft |
| QA | `qa-claude`, `qa-codex` | `quality` | `qa-1` | Yes, with the builders | web and iOS proof, and CI's run at each commit |
| Code reviewer | `code-reviewer-claude`, `code-reviewer-codex` | `review` | `reviewer-1` on Claude Code, `reviewer-2` on Codex | Yes, keeping both runtimes | |
| Judge | `judge-claude`, `judge-codex` | `review` | `judge-1` | Yes, rarely needed | sends the builder one list from both reviews |
| Release manager | `release-manager-claude`, `release-manager-codex` | `release` | `manager-1` | Yes, rarely needed | merges where the repository allows |

Each role has one profile per runtime: the `-claude` one for a seat on Claude Code, the `-codex` one for a seat on
Codex. Both carry the same guidance; they differ only in the model and effort they suggest. A seat keeps its role
whichever runtime it runs on. The default team has one builder, one QA seat and one review pair. A rig grows the
builders, QA seats and code reviewers its work needs, and rarely needs a second planner, judge or release manager; the
lead and the clerk stay one seat each.

## Find a role's seats

```sh
rig ps --nodes --rig <rig> --json --full
```

lists every seat with its `profile` and `runtime`, among its other fields. (`--fields` can't ask for a seat's
profile, so take it from `--full`.) A role's seats are the ones with either of its profiles; use the addresses it gives
(`canonicalSessionName`).

## Add a seat

Only a role marked "Yes" above grows. A grown seat takes the next number in its role's pod, such as `builder-2` in
`dev` after `builder-1`, the same profile and start files as the role's other seats on its runtime, and the role's
edges:

- a `delegates_to` edge from `orch.lead`, so its stuck rows escalate to the lead;
- a line for it in `configurations.yaml`, mapping each runtime to the role's profile there, as the role's other seats
  do;
- for a builder, the `startup/review-pair-builder.md` start file, for a code reviewer,
  `startup/review-pair-reviewer.md`, for a planner, `startup/slice-spec.md`, and for a judge,
  `startup/review-pair-judge.md` and `startup/slice-spec.md`;
- for a planner or a release manager, a `can_observe` edge from `orch.clerk`, which watches it (a planner's goes in the
  `orch` pod's own edges, from `clerk`).

Add a QA seat with each builder, so every builder's slice has QA when it needs it. Add code reviewers two at a time,
one on each runtime, so every review pair can have one of each. One review pair keeps up with about two builders.

To grow a team you haven't launched, add the member to its pod in `rig.yaml`. To grow a running rig, use OpenRig's
`rig add`, which adds a member to an existing pod and takes the full member definition, as `rig.yaml` writes it. Don't
use `rig grow`: it adds only OpenRig's default agent, so the new seat would lose its role's profile, model and runtime.
Put the same member in your copy of `rig.yaml` too, so the seat comes back the next time the rig starts.

To shrink one, the clerk assigns the seat nothing new, and once it holds no open row
(`rig queue list --destination <seat> --state pending,in-progress,blocked`), `rig remove <rig> <pod.member>` takes it
out. A planner, a judge or a release manager holds rows across slices: wait until it holds none, or move them with
`rig remove <rig> <pod.member> --fallback <session>` to another seat of its role, which carries on from the record.
Stop the reminders registered on its session first (`rig watchdog list --json` gives each job's `jobId` and
`targetSession`; `rig watchdog stop <jobId> --reason "seat removed"`). Remove the highest-numbered seat in a pod first,
keep at least one builder, one QA seat, a reviewer on each runtime, and one planner, judge and release manager, and
take the member, its edges and its `configurations.yaml` line out of your copies too. With seats dispatched, the clerk
doesn't choose seats: take the seat out of the seat dispatcher's choice the way the rig that provides it says, then
wait the same way.

## Slices in flight

The team hands on up to the team settings' "Slices in flight" at once. A slice counts from its build row until the
judge's release row, sent once it has judged the slice and handed it to the release manager. The clerk hands on the
next slice in the mission graph's ready set only while fewer than that many are in flight and a builder can take it
(below), and holds the rest. With several builders, set it to about two for each builder. The planner keeps the team
settings' "Slices ready ahead" locked and ready beyond those, so a builder that frees up always has one to take.

With seats dispatched, this section's count doesn't apply: the rig that provides the seat dispatcher bounds the
slices in flight ("Dispatched seats").

A seat may hold rows on more than one slice: a builder building one and answering findings on another that is in
review, QA and the reviewers checking one while the next is built. **The earlier slice comes first:** a fix round on the
slice nearer publishing goes before new work on a later one, so each seat's work drains in order.

## Which seats a slice holds

When the team setting "Seats are dispatched" is on, none of this section's rules for choosing, naming, freeing or
relaunching a seat apply: the seat dispatcher chooses each seat when it is needed, as "Dispatched seats" below says.
When the setting is off, as by default:

The clerk is the only role that assigns seats, by the rules below, but for the release manager, which the judge picks,
so it always knows which seat holds what. The planner decides what is built and in what order, and the lead has the
last word on it; the clerk decides which seats do it. Anything these rules don't settle goes to the lead.

A seat's **open slices** are the slices it holds an open row on
(`rig queue list --destination <seat> --state pending,in-progress,blocked`). Where several seats of a role could take
a slice, the clerk picks the one with the fewest open slices, and the lowest number between equals.

- **Builder:** a builder can take a new slice when it is building none: every slice it holds is already with its review
  pair or later, so no builder ever builds two at once. The clerk names one such builder, the one with the fewest open
  slices.
- **QA:** with the builder, the clerk names the QA seat with the fewest open slices. The builder and QA both hold the
  slice until the judge has judged it, QA parking its row between commits.
- **Review pair:** when QA first records PASS on the slice, the builder asks the clerk, which names two code reviewers
  on different runtimes, each the one with the fewest open slices on its runtime, and sends each a row for the slice.
  They hold it, parked between commits, through every fix round, until the judge has judged the slice and handed it
  to the release manager.
- **After publishing:** a failing CI run or a conflict goes from the release manager to the lead, which decides the
  fix or when to rebase and sends it to the clerk. The clerk gives it to the slice's own builder and QA seat, and to
  its own review pair again when the slice's own diff changes. Their slice progress and their memory of it are there;
  only when one of them has been removed does the clerk name another, by the rules above.
- **Judge:** the clerk names the slice's judge when it hands the slice on: with more than one, the one with the fewest
  open rows. The judge passes the hard or risky slices to the lead (below), and hands the rest to a release manager,
  which publishes them.
- **Release manager:** the judge, not the clerk, gives each judged slice to the release manager that already holds its
  mission's other slices, or else to the one with the fewest open rows, so one release manager sees each mission's
  merge order.
- **Planner:** the clerk hands each goal to the planner with the fewest open rows, the lowest number between equals.
  Later work on a mission, such as a re-cut, goes to the planner that cut it, which the mission's progress names
  ("Planner: <session>").

Every row about a slice names its seats, as the clerk's handoff does: send a slice's rows to its own builder, QA seat,
reviewers and judge, and its release manager once the judge has named one, never to another seat of the same role. A
seat closes its row on a slice when the clerk tells it the judge, or the lead, has released it.

## Dispatched seats

This section applies only when the team setting "Seats are dispatched" is on. Each role file says what changes for it,
under "When seats are dispatched"; where it and the rest of that file differ, it wins.

- **Seat request:** a request for a role, not a named seat, to take a slice's next step.
- **Seat dispatcher:** a program the rig provides, reached through the team setting "Seat request command". It turns
  each seat request into an ordinary hand-off row to a free seat of that role, chosen when it is needed, so seats still
  claim and close rows. It also starts seats fresh, so the clerk no longer assigns or relaunches worker seats.
- **Shelve:** once a worker seat has sent a seat request, or blocked its row on a wait, and is idle, the dispatcher
  records its conversation for that slice, and the seat is free. The seat keeps the conversation until it is given
  other work, and the slice comes back to it while it does; otherwise any seat of the same role may pick it up, as its
  own conversation or as a hand-off carrying a transcript of it. Conversations belong
  to slices, not to seats.

### Send a seat request

`<seat request command>` below stands for the setting's value:

```sh
<seat request command> <role> --slice <mission>/<slice> --summary "<one line>" --body-file <file> \
  [--note-file <file>] [--commit <sha>] [--after-merge <owner>/<repo>#<number>]
```

- **The role** is one of `builder`, `qa`, `review`, `judge`, `release`, `lead` and `planner`. `review` asks for the
  slice's review pair: the dispatcher gives it two separate reviewer conversations on different runtimes, told
  `rev1-r1` and `rev1-r2`, which stay independent as a pair's reviews always do.
- **Work that isn't a slice,** such as a goal for a planner or pull requests checked together, gives `--work <id>` in
  place of `--slice`: the id of the row that carries it.
- `--body-file` holds what the receiving seat needs, as a row's body would; `--note-file` holds your "Where I am" note
  (below); `--commit` names the commit the step is for; `--after-merge` holds the request until that pull request has
  merged, which the dispatcher checks itself.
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

   It doesn't close that row: the dispatcher hands it on or closes it. It never waits for the other role, and never
   checks on it. The wake is only a backstop, and the one longer than "Waits" allows, since the dispatcher, not a
   seat, moves the row on. `--wake-after` takes seconds, minutes or hours: a week is `168h`, and OpenRig refuses `7d`.
4. Works only on the slice its current row names. It never starts a row for another slice in the same conversation:
   the dispatcher switches the seat to it.

A wait inside your own step isn't a seat request. CI at a commit, or an Expo build or workflow, is a block on its own
gate, `external:ci` or `external:expo`; another row, or the person through the lead, is a block on that row. Each keeps
its time from "Waits". Add your "Where I am" note, block, and end your turn: the dispatcher shelves you, and brings the
conversation back when the gate resolves, the row closes or the wake fires.

While you are shelved on another row that is still open, the dispatcher puts your backstop wake off, by blocking your
row on it again with the same wake and continuation, so set the wake "Waits" gives and don't lengthen it. Once a day it
brings you back anyway, saying so. Check that the row you wait on is still being worked: if it is, block again and end
your turn; if nobody works it, get it moving or tell the lead.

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

- **Builder:** QA with `qa --commit <sha>`; after QA's first PASS, the review pair with `review --commit <sha>`. A fix
  commit goes to `qa`, then to `review` again; a docs-only fix as "A docs-only fix" says. A clean rebase goes to `qa`,
  then to `judge --commit <sha>`. A finding it says is wrong, or a disagreement it can't settle, goes to `judge`, and a
  scope question to `lead`.
- **QA:** its results go back to the builder with `builder`, the findings in the body; a NOT-CLEAR goes to the judge
  with `judge`.
- **Code reviewers:** record their verdicts with `rig proof add` as before, and send each verdict and its findings to
  the judge with `judge --commit <sha>`, never to the builder. Neither is ever told the other's findings before
  recording its own.
- **Judge:** the dispatcher holds a commit's first verdict until the other is in and gives the judge both at once;
  it sends the builder one list with `builder`. A routine judged slice goes on with `release`, and the dispatcher picks the release manager,
  keeping a mission's slices together. A hard or risky slice goes to the lead with `lead`.
- **Lead:** its answer goes back as a seat request to the role that asked: `judge`, `builder` or `planner`. Anything
  else for a planner, from a goal the person gave it to a small addition to work under way, goes as
  `planner --work <a row of its own>`, never as a row to a planner's seat.
- **Planner:** takes a goal as `--work <id>`, and hands a goal's row to the lead with `lead`. The clerk and the lead
  aren't dispatched, so it still hands its locked slices to the clerk, and tells the lead what the person should hear,
  as rows.
- **Release manager:** pull requests checked together are `qa --work <id>`; what the record is missing goes to
  `judge`, or `lead` for a slice the lead decided.
- **Clerk:** hands a goal to a planner with `planner --work <the goal's row>`, and each locked slice in the ready set,
  each fix and each rebase to `builder --slice <mission>/<slice>` with its brief. A fix or rebase that waits for another
  pull request to merge goes at once, with `--after-merge <owner>/<repo>#<number>`. Any other hold, such as a deploy
  or another fix, stays a row blocked on the row that ends it ("Waits"), and the request goes when it wakes.

The dispatcher never pairs two reviewers on one runtime on its own: before any review would use two reviewers on one
runtime, it asks the person, through the lead, and the slice waits for the answer. The seat dispatcher's row says how
to record the person's answer: run the command it names, then close the row. The team setting "One-runtime review
pairs while a runtime is out" is not read.

### Shelving, and the seats that aren't shelved

Builders, QA seats, code reviewers and judges each shelve one conversation for each slice, a slice's two reviewers one
each; a planner one for each goal it takes. A seat with only shelved conversations is free, so a builder may take a
new slice while one it built is in review, each in its own conversation. The clerk counts no slices in flight or
ready ahead: the rig that provides the dispatcher bounds the slices in flight in each repository, and the planner cuts
each goal as far as its decisions settle.

The judges and planners are no longer long-lived: the dispatcher starts them fresh, like the other worker seats, so
keep what a slice or a goal needs in the record. The lead, the clerk and the release managers aren't shelved. A
release manager stays long-lived ("Fresh seats and long-lived seats"), and the dispatcher may also start it fresh
while it is idle and holds no slice, so keep in the record what a wake would need.

## While a runtime is out

The person's plans for Claude Code and Codex each have a usage limit. When one is reached, the depot moves that
runtime's seats to the other runtime until it resets, each on its role's profile there, and moves them back after.
OpenRig shows a seat's runtime in `rig ps --nodes`, and `agentActivity.reason` is `usage_limit` while a seat waits on
its limit.

While that lasts, every code reviewer can run on one runtime. With the team setting "One-runtime review pairs while a
runtime is out" on, the clerk pairs two of them anyway and the pair reviews as usual: one seat moved from the other
runtime keeps its role's other profile, so the two still run different models (`code-reviewer-claude` and
`code-reviewer-codex` suggest different ones), and the clerk records why the pair shared a runtime. When both plans are
out, the team waits. With seats dispatched, the setting isn't read: the seat dispatcher asks the person, through the
lead, before any review runs on one runtime ("Dispatched seats").

## Security advisories and content filters

A runtime's provider may screen a conversation for cybersecurity risk. Codex ends a flagged turn with "This content was
flagged for possible cybersecurity risk" (on screen, "This content can't be shown"), and the flag stays with the
conversation: every turn re-sends it, so each later turn fails within seconds, whatever it asks.

- **Advisory fixes are checked by version, never by write-up.** A slice that clears a security advisory or CVE is
  proven by the advisory's ID and fixed version range, which the spec or the package manager's audit
  (`pnpm audit --json`, `npm audit --json`) gives: check that the lockfile resolves each package at or above the fixed
  version, and record the audit before and after as proof. No seat fetches, opens, quotes or asks a subagent to read an
  advisory's description, a CVE entry, a changelog that describes the vulnerability, or a proof-of-concept, and the
  planner writes none of them into a spec. Reproducing the vulnerability is never part of a slice's proof.
- **A flagged seat starts fresh.** A row to it can't help: its turn fails before it reads the row, and it can't say
  so itself. It shows up as a stalled row instead, which the stuck sweep reports to the lead: when a finding names a
  seat, look at its screen first (`tmux capture-pane -p -t <seat> | tail -20`). Once a seat's turn ends on the
  notice, the lead or the clerk, whichever sees it first, relaunches it, without waiting for the slice to finish:

  ```sh
  rig seat launch <seat> --fresh --stop --reason "content filter flagged its conversation"
  ```

  It keeps its address and its open rows, and picks the slice up from the record. Add a line to the slice progress
  saying whose review or check was filtered and restarted, so the pull request's record explains the gap. If the
  fresh seat is flagged again on the same slice, the clerk moves that seat's part of the slice to a seat of the same
  role on the other runtime, as a one-runtime pair when it is a reviewer, and tells the lead.

With seats dispatched, a flagged builder, QA seat, code reviewer, judge or planner is the seat dispatcher's to restart,
since it would otherwise bring the flagged conversation back on another seat. It notices most flags on Codex seats
itself. When you see one it hasn't acted on within two minutes, or one on a Claude Code seat, the lead or the clerk,
whichever sees it first, tells it: run the program the team setting "Seat request command" names, with `flagged` in
place of `request`:

```sh
<the dispatcher's program> flagged <seat>
```

Never run `rig seat launch` on that seat, before or after, and don't move its work by hand. The dispatcher drops the
conversation, starts the seat fresh with its open rows, and adds the line to the slice progress. The slice's next step
in that role starts from the record, so nobody needs the old conversation. On a second flag on the same slice and role,
it gives that step to a seat on the other runtime. It asks the person first, through the lead, when that step is a
review, and tells the lead when no seat of the role runs there. The lead, the clerk and the release managers aren't
shelved, so a flagged one of those is still relaunched and moved as the rule above says.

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
- by the release manager, before it publishes a slice.

A seat that finds one taken sends the lead a row naming the slice, the issue and who has it. The lead stops the slice,
or has the planner re-cut it without that issue, and tells the person.

## A slice's pull request

Each slice has one pull request per repository its `SPEC.md` lists under `repos:`, from its first commit:

- **Draft:** the builder opens it as a draft at the slice's first commit, with the `Closes` lines for its issues and a
  line saying it is in progress. Every later commit is a push to it, so CI runs on each one, and QA's PASS includes
  CI's run at the commit it checked.
- **Published:** once the judge has judged the slice, the release manager writes its description from the record,
  adds its risk labels and marks it ready. From then on, a fix or a rebase comes through the lead and the clerk.
- **Merged:** by the release manager where the repository's `AGENTS.md` allows it, otherwise by the person. The
  release manager then closes the slice.
- **Stopped:** the release manager closes it with a one-line reason and deletes its branch. A paused slice's pull
  request stays open as it is, with a comment saying it is paused.

## Slices the judge passes to the lead

The judge hands a routine slice to the release manager itself. It passes a slice to the lead instead, with the proof
and what it recommends, when any of these holds:

- a disagreement between the builder and a reviewer or QA is still not settled after one fix round;
- QA records NOT-CLEAR on one of the slice's commits: it couldn't tell;
- the recorded proof doesn't show an item of the proof contract directly: nothing recorded shows it at the commit,
  only a message, an inference or a check of something else;
- the proof doesn't cover the platforms the spec's **Platforms** line names, or its iOS proof was skipped or failed;
- the slice is marked risky, as the team settings' "Risky slices" says. Its SPEC's frontmatter says `risky: true`.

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
QA's proof covered. The reviewer whose finding it doesn't answer records nothing, and sends `judge` saying so. One that
answers only QA's findings goes to `qa`, then to `judge`.

## Fresh seats and long-lived seats

With seats dispatched, the dispatcher starts the builders, QA seats, code reviewers, judges and planners fresh, shelving
them between steps, and the clerk relaunches none of them; the lead, the clerk and the release managers stay
long-lived ("Dispatched seats"). When the setting is off, as by default:

**The builder, QA and the code reviewers start fresh once they hold no slice.** When such a seat has closed its rows on
a slice and holds no open row on another (`rig queue list --destination <seat> --state pending,in-progress,blocked`),
the clerk relaunches it:

```sh
rig seat launch <seat> --fresh --stop --reason "<slice> done"
```

It keeps its address and gets its start steps again, but remembers nothing of the slice. So before you close your row,
put whatever the next seat would need into the record: the slice progress, the spec or the proof. A seat never
relaunches itself. While it still holds the next slice, it carries on in the same session.

**The lead, the clerk, the planners, the judges and the release managers are long-lived:** they hold work across
slices. The clerk relaunches the lead, a planner or a release manager if its seat stays down. Each registers one
reminder on its own session when it starts, unless `rig watchdog list` already shows it:

```sh
rig watchdog register --policy context-usage-threshold --target-session <your session> --registered-by <your session> \
  --interval-seconds 600 --threshold-percent 85 \
  --message "Context at 85%: hand this seat over (retiring-and-inheriting-a-seat)."
```

When it fires, hand the seat to a fresh successor as OpenRig's `retiring-and-inheriting-a-seat` skill says, rather
than waiting for compaction. The reminder covers one session, so the successor registers its own. The release manager
holds a parked row on each pull request it waits on, and a planner one on each goal, and those carry over to a
successor.

## Worktrees

Every worktree the team makes lives outside the repository's clone, under the workspace its missions live in:
`<workspace>/worktrees/<repository>/<name>`, where `<workspace>` is `$OPENRIG_WORK_ROOT` when it's set, as OpenRig
itself reads it, and otherwise `rig config get workspace.root`. A worktree inside the clone sits below the clone's own
config files, and a build that walks up the tree for one (a `tsconfig.json`, for example) reads the clone's and can
fail or check the wrong settings.

- **A slice's worktree** is `<workspace>/worktrees/<repository>/<slice>`: the clerk names it as `worktree_path`, and
  the builder makes it.
- **A seat's own worktree of a commit,** for QA or review, is `<workspace>/worktrees/<repository>/<slice>-<member
  id>-<short commit>`, so no two seats share one.

Make one from the clone, at a fresh base: `git -C <clone> fetch origin`, then
`git -C <clone> worktree add <path> <commit>`, or for a new slice
`git -C <clone> worktree add -b <branch> <path> origin/<base branch>`. A fresh worktree has no dependencies: install
them the way the repository documents it (its install target, and its pinned tool versions) before its first check, or
that check fails for a reason that isn't the change. QA and the reviewers remove their own with `git worktree remove`
once their row closes. The release manager removes a slice's worktree, and its local branch, once the slice is
delivered or stopped ("Close the slice" in its role file).

## One machine, shared

The seats run on one machine, so a fixed port and the machine's capacity are shared too.

- **Fixed ports.** Before you start a server on a fixed port, check nothing is listening on it
  (`lsof -iTCP:<port> -sTCP:LISTEN`). If something is, use another port where the repository lets you choose one;
  otherwise wait for it, as "Waits" says, and never stop another seat's process.
- **Heavy suites.** Run no more heavy suites at once, across the rig, than the team settings' "Heavy suites at once".
  The rig's own files name which suites are heavy; where they name none, a repository's full suite and any suite that
  starts containers are. Before you start one, count the runs going (`docker ps`, or the process list); at the limit,
  wait for one to end rather than starting yours beside it: too many at once make them time out, and the failure says
  nothing about the change. Anything else, such as unit tests or a single test file, runs whenever you need it.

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
- **On `external:` only when no row stands for the wait:** CI, an Expo build or workflow, a merge, the person, a
  pause: `rig queue block <row> --on external:<what> --wake-after <time> --continuation "<what to check when it
  fires>"`. A build or workflow that takes minutes is a block with a wake timed from how long it usually takes, never a
  loop that watches its log inside your turn: the seat shows as working while it only waits, and its turn holds the
  slice's next step.

Block on what the work itself waits for, not on whatever is busy now. A block on a row still takes a `--wake-after` as
a backstop, in case its seat forgets to close it: within a slice (the builder's commit rows and rebase row, QA's and
the reviewers' parked slice rows) it is 15m. Waits outside a slice keep their own times, such as the release manager's
CI and merge waits, and are never longer than 1h: a backstop is how a broken chain of rows gets noticed, and a longer
one leaves it unnoticed for that long. QA's wait on CI at a commit is timed like the release manager's.

A slice's work is never parked for longer than 15m on a timer alone. When the lead or the clerk holds it until
something else happens (another slice's fix merges, a deploy goes out, a rebase comes), that is a hold, not the
person's pause: the row asking for it names the row whose closing ends it, and each seat blocks on that row with the
15m backstop, so the hold ends the moment its cause does. A hold that names no row is a question: ask its sender which
row ends it, rather than blocking on `external:` or on someone remembering to say "resume". Only the person's pause
waits on `external:paused`.

With seats dispatched, two more rules hold, and every other wait keeps the times above, a wait on the person included:

- **A seat request is `external:dispatch`:** the row you block on it waits with a week's backstop, `168h`, as
  "Dispatched seats" says. It is the one wait longer than 1h: the dispatcher, not a seat, owns it and moves it on.
- **Only a merge goes into a seat request:** a hold until another pull request merges is the request's
  `--after-merge`, which the dispatcher holds. Any other hold stays a row blocked on the row that ends it, with the 15m
  backstop, as above.

When a wake fires, run `rig queue show <row> --full --json` first, then check, and block again or carry on. A row you
hold while it still waits is blocked again before your turn ends: a claimed row left open trips the stuck sweep, which
tells the lead.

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

A row that replaces one you sent, because what it says changed, names the row it replaces in its body
(`Replaces <qitemId>`), and you close the old one or ask the seat holding it to, so nobody works from a stale row.
That holds for every row, not only commit rows.

A row that reaches you but is meant for another seat, you hand on to that seat with `rig queue handoff`, with no
note back to whoever sent it.

## Earlier sessions

When the record falls short, a seat's earlier sessions can still answer. `rig ask <rig> "<question>" --seat <seat>`
searches every session the seat has had, and `rig ask <rig> "<question>" --wake <member>@<rig>@<n>` asks one past
session directly (1 is the newest) and lets it rest again. Put what you learn into the record, so nobody asks twice.
