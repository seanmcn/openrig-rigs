# openrig-rigs

Teams of agents for [OpenRig](https://github.com/mvschwarz/openrig), and the words their docs and guidance use.

## Language

### Teams and seats

**Team**:
A set of seats, their guidance, their skills and their settings, shipped as one folder under `rigs/` and installed as
a bundle.
_Avoid_: crew

**Team version**:
A numbered release of a team, which a person installs and pins to.
_Avoid_: bundle version, release (alone)

**Team skill**:
A skill a team ships in its own folder: one it wrote, or a copy of another source's skill taken unchanged at a pinned
commit. Each profile selects the team skills its seats use.
_Avoid_: bundled skill; user-level skill (for one installed in a person's home folder, which no team relies on)

**Rig**:
A team installed and running under OpenRig, under its own name, such as `shipwrights` in `rig down shipwrights`.
_Avoid_: team (for the running instance)

**Seat**:
One agent session in a rig, with its own role guidance and runtime.
_Avoid_: member, agent, node, session

**Seat id**:
A seat's name, written `orch-lead`. In `rig.yaml` and `--seat` flags it is `orch.lead` (pod.member), and as a session
it is `orch-lead@shipwrights` (seat id at rig).

**Pod**:
A group of seats with one job in a rig, such as `dev` for the builders or `review` for the code reviewers. A role that
can grow numbers its seats in its pod, such as `dev-backend-1`.

**Profile**:
A seat's role on one runtime in a team's `agent.yaml`: which guidance, skills and startup files a seat gets, and the
model and effort it suggests. A role has one profile per runtime, such as `planner-claude` and `planner-codex`, which
share its guidance.
_Avoid_: profile (for a Codex config profile; say "Codex profile")

**Model tier**:
A class of model by price and capability: top, upper, workhorse, lower or budget. A team's README suggests one for
each role.
_Avoid_: tier (that is a queue row's deadline class)

**Preset**:
A named choice of runtime for every seat, from a team's `configurations.yaml`, such as `recommended`.

**Peer**:
The `orch-peer` seat, the lead's watchdog: it restores the lead after a handover and relaunches it when its seat is
down. It never drives.
_Avoid_: peer (for any other seat; say "the other seats")

**Clerk**:
The seat that takes the person's goals and does the lead's routine coordination by fixed rules, such as
`orch-clerk-1`: it routes each clear goal, and the lead's work for a planner, to a free planner, gives each slice its
seats once the lead locks its spec, relaunches seats when their part is done, keeps the roster and records deliveries.
When unsure, it hands the question to the lead, as it does a goal that is unclear, a question, or one it can't tell
the team should take on.
_Avoid_: coordinator, dispatcher (the seat dispatcher is a program, not the clerk)

**Judge**:
The seat that judges each slice from the record, such as `review-judge-1`: it compares the review pair's findings,
judges each item of the proof contract at its commit against the spec the lead locked, and sends a routine slice
straight to the release manager. It passes the lead only the hard or risky slices, which Shipwrights lists in its
`startup/team-shape.md`. The lead may overrule it, giving a reason.
_Avoid_: arbiter, approver

**Overlay**:
A person's own changes on top of a pinned team: their settings, their skills in place of some of the team's, and
their own startup files.
_Avoid_: layer

**Person**:
Someone the rig works for, who sets its goals and decides what merges. A rig may work for several people. Docs written
to them say "you". Guidance written for seats says "the person" for the one who set a goal, when it is about that goal's
work, and otherwise for the **default person**, OpenRig's name for whoever gets what isn't addressed to anyone; it says
"a person" for what any of them may do.
_Avoid_: user (which means the end user of the software being built), operator

### The work

**Mission**:
A person's goal, cut into slices and the dependencies between them.

**Slice**:
One deliverable change: one pull request in each repository it touches, merged in the order its spec lists them.
_Avoid_: piece, ticket

**Spec**:
A slice's `SPEC.md`: what a user gets, when it's done, what's out of scope, what it depends on, and its proof contract.
The lead **locks** it before the slice is built.
_Avoid_: brief; approve (for locking a spec)

**Kind**:
What a slice changes: UI, backend or both. It decides which builder takes the slice. One builder builds each slice, so
a slice of both kinds goes to one frontend builder; the planner cuts both kinds of work as two slices when it can.
_Avoid_: type, area

**Taken issue**:
An issue with an assignee: someone outside the team is working on it, such as the person on their own machine. The
team doesn't plan a taken issue, and the lead stops a slice whose issue is taken while it is built. A ticket the
planner's own `wayfinder` map assigned isn't taken.
_Avoid_: claimed issue (a claim is a seat taking a queue row)

**Proof**:
What a seat records about a slice at one commit, mostly QA and each reviewer, with a verdict. A builder's screenshots
are proof too.
_Avoid_: evidence

**Verdict**:
The word a proof ends in. **PASS**: it showed what the slice promised. **BLOCKING**: it must change before the slice
can go on. **CONCERNING**: it passes, but something should change, or be argued. **NOT-CLEAR**: the seat couldn't tell,
and the judge passes it to the lead to decide.

**Fresh seat**:
A builder, QA seat, code reviewer or planner, which the clerk relaunches with a new session after each piece of work:
it keeps its address and remembers nothing of earlier slices. The release manager is relaunched the same way after
each slice it delivers, keeping its parked rows. The lead, its peer, the clerk and the judge are **long-lived**
instead, and hand over to a fresh successor near a full context. With seats dispatched, the seat dispatcher starts
seats fresh instead, shelving each worker seat's conversation between steps, and the release manager is long-lived.
_Avoid_: reset, recycled seat

**Review pair**:
The two code reviewers the clerk names for a slice, on different runtimes, who review the same commits independently.
With seats dispatched, a slice's pair is two reviewer conversations the seat dispatcher gives to free reviewers.
_Avoid_: reviewer pair, review team

**Proof contract**:
The part of a slice's spec that says what proof the slice needs before it can be judged.

**Judgement**:
A decision on one item of a slice's proof contract at one commit, accepted or rejected with a reason: the judge's, or
the lead's on a slice passed to it. It is made again after any change to that commit.
_Avoid_: judge (for the decision; that is the seat)

**Merge gate**:
The top of a slice's pull request: whether it can merge, its review and test status at the published commit, how hard
it is to undo, and its blast radius.
_Avoid_: gate (alone)

**Delivered**:
A slice's last state: its pull requests are merged and the release manager has approved it for delivery. A mission
closes when its last slice is delivered.
_Avoid_: done, shipped

**Slice progress**:
A slice's running notes in OpenRig's work tree, where each seat adds its retrospective.
_Avoid_: PROGRESS

### Dispatched seats

These hold only in a rig whose team setting "Seats are dispatched" is on.

**Seat request**:
A request for a role, not a named seat, to take a slice's next step, sent with the rig's seat request command.
_Avoid_: assignment, ticket

**Seat dispatcher**:
A program the rig provides, not a seat, that turns each seat request into an ordinary hand-off row to a free seat of
that role, chosen when it is needed, and starts seats fresh.
_Avoid_: dispatcher seat, clerk (the clerk is a seat, and no longer assigns seats when they are dispatched)

**Shelve**:
What the seat dispatcher does to a worker seat that has sent a seat request and is idle: it saves the seat's
conversation for that slice and starts the seat fresh. Any seat of the same role may pick the conversation up later, so
a conversation belongs to its slice, not to a seat.
_Avoid_: park (that is a queue row's wait), suspend

### Drafts and review rounds

**Review round**:
Both reviews of one commit. It **blocks** when either review records BLOCKING.
_Avoid_: review cycle

**Delta check**:
QA's check of only what a slice's diff changed since QA's last PASS, and the rows of its spec that change touches,
which the judge asks for once both reviews pass. Only while "Review fixes go straight to the reviewers" is on.
_Avoid_: re-check, partial QA

### OpenRig

**Kernel operator**:
The OpenRig seat a person talks to first, which starts teams and hands each one the person's goal.
_Avoid_: operator (alone), installer

**Queue row**:
One unit of work handed to a seat on OpenRig's queue; it is claimed, blocked or closed.
_Avoid_: queue item, ticket

**Park**:
To block a queue row you still hold, naming what it waits on and a wake (`rig queue block <row> --on … --wake-after …`),
so it waits without OpenRig's stuck sweep reporting it as stalled.
_Avoid_: sleep, idle

**Orchestrator**:
The seat a seat's stuck or unclaimed queue rows escalate to: the source of its `delegates_to` edge in `rig.yaml`. In
Shipwrights it is the lead, for every seat but the lead and its peer.
_Avoid_: parent, manager

**Handoff**:
The body of a queue row that hands work on: what the work is, where it lives and what the receiving seat needs.
_Avoid_: handoff (for the row itself; say "queue row")

**Roster**:
A team's published list of its seats, each with what its role does and when to ask it, which anyone finds with
`rig roster find`. The clerk curates it.
_Avoid_: directory

**Tier**:
A queue row's deadline class: `routine` is 4 hours and `deep` is 24.
_Avoid_: deadline (for the class)
