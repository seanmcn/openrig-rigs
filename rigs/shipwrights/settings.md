# Team settings

These settings shape how the team works. Every seat reads this file at start and at
refocus, so a change reaches a seat at its next start or refocus. To change one, edit its
default here, or ship your own copy of this file in its place.

| Setting | Default | Read by |
| --- | --- | --- |
| Disagreement rounds before the person is asked | 2 | judge, lead |
| Confirm each triage result with the person | off | planner |
| Slice time limit | 4 working hours | clerk, lead |
| One-runtime review pairs while a runtime is out | off | clerk |
| Risky slices | `risky: true` in the spec | planner, lead, judge |
| Seats are dispatched | off | every seat but the peer |
| Seat request command | none | every seat but the peer |
| Retrospective batches come from the rig | off | lead |
| Builders open a draft pull request | off | builders, QA, code reviewers, judge, release manager |
| CI runs on the draft | on | builders, QA, code reviewers, judge, release manager |
| Review fixes go straight to the reviewers | off | builders, QA, judge |
| Blocking review rounds before the judge steps in | none | builders, judge |
| A conflict-only rebase is checked by | one reviewer | builders, clerk, QA, code reviewers, judge |

- **Disagreement rounds before the person is asked.** How many fix rounds a disagreement
  between the builder and a reviewer or QA may go before the lead takes it to the person
  who set the slice's goal, with both sides' case. The judge settles the first round, and passes a disagreement
  still not settled after it to the lead.
- **Confirm each triage result with the person.** When on, the planner asks the person who
  set the goal to confirm each triage result before it becomes a slice. When off, the result becomes a
  slice straight away.
- **Slice time limit.** How long a slice's build may run before the lead looks at it,
  counted in working hours from when the clerk created the build row, or, when "Seats are
  dispatched" is on, from when the clerk sent the slice's seat request for a builder. Each time its
  reminder wakes it, the clerk counts the working hours of every open build, and passes
  the lead only a build past the limit.
- **One-runtime review pairs while a runtime is out.** When on, the clerk may pair two code
  reviewers on one runtime while every reviewer on the other runtime has reached its usage
  limit, so slices keep moving when one runtime's accounts have run out. The two must run
  different models, at least one of them a model tier above the builder's, and the pull request
  says so. The clerk checks at every new pairing, so pairs go back to one of each by
  themselves once the other runtime has room. When off, a slice with no pair on
  different runtimes waits, as "No free pair" in "This team's shape" says. With the
  suggested models, two reviewers on one runtime share a model, so to use this, give one
  of them another model in your copy of `rig.yaml`. When "Seats are dispatched" is on, this
  setting is not read: the seat dispatcher asks the default person, through the lead, before
  any review runs on one runtime.
- **Risky slices.** How a slice is marked risky, so the judge passes it to the lead
  whatever its proof shows. By default the planner adds `risky: true` to the frontmatter
  of a slice's `SPEC.md` when the slice changes authentication, permissions, secrets,
  payments, personal data, a data migration or deletion, or a deploy or CI workflow, and
  the lead checks it when it locks the spec. To mark risky slices another way, such as a
  label on the slice's issue or a risk label the repository defines, say so here.
- **Seats are dispatched.** When on, seats ask for a role rather than a named seat, and
  the rig's seat dispatcher chooses the seat when it is needed and shelves each worker
  seat's conversation between steps, as "Dispatched seats" in "This team's shape" says.
  The clerk then no longer assigns or relaunches worker seats. Turn it on only in a rig
  that runs a seat dispatcher, and set "Seat request command" with it. When off, the clerk
  assigns every seat a slice holds, as "Which seats a slice holds" says.
- **Seat request command.** The command a seat runs to send a seat request to the rig's
  seat dispatcher, such as `<seat request command> qa --slice <mission>/<slice> ...`. The
  rig that provides the dispatcher names it here. It has no default, and is read only while
  "Seats are dispatched" is on.
- **Retrospective batches come from the rig.** When on, the rig counts the delivered slices itself, and each
  time ten more are delivered sends the lead one row listing them with where each one's progress is. The lead
  keeps no row of its own to count them on, and works through the batch from that row, as "Retrospectives" in
  its guidance says. Turn it on only in a rig that sends those rows. When off, the lead keeps the row and counts
  the deliveries itself.
- **Builders open a draft pull request.** When on, a slice's builder opens its pull request as a draft at its first
  hand-off to QA and pushes each later commit to it, so CI runs while QA and the reviewers work: QA reads CI's result
  rather than running what it covers, a review's PASS counts only at a commit whose CI is green, and the release
  manager marks the draft ready rather than opening a pull request. "Drafts, CI and review rounds" in "This team's
  shape" holds the rules. Turn it on only where the repositories' CI runs on draft pull requests, or with "CI runs on
  the draft" off where it doesn't. When off, nothing is pushed until the release manager publishes.
- **CI runs on the draft.** Whether the repositories' CI runs on each push to a draft pull request. Read only while
  "Builders open a draft pull request" is on. When on, as by default, the rules above hold. When off, for repositories
  whose CI skips drafts so a fix round costs no CI, the draft still opens at the first hand-off to QA and takes every
  later commit, but nothing waits on CI until the release manager marks it ready: the builder runs the tests the
  change can reach and QA and the code reviewers check that run, a review's PASS counts at its commit, and the release
  manager marks the draft ready once the slice is judged, which runs CI once, and tells the person only once that run
  is green. "A draft that runs no CI" in "This team's shape" holds the rules.
- **Review fixes go straight to the reviewers.** When on, once QA has passed a commit, a fix for review findings goes
  straight back to both reviewers with no QA, and the judge, once both reviews pass (with green CI, while "CI runs on
  the draft" is on), asks QA for a delta check of only the production code changed since QA's last PASS. Read only
  while "Builders open a draft pull request" is on. When off, every fix goes through QA before the reviewers see it.
- **Blocking review rounds before the judge steps in.** How many review rounds may block a slice before the judge
  reads the findings and the fixes and gives the builder one direction for the next fix, and again after each later
  round that blocks. This is apart from "Disagreement rounds before the person is asked", which counts only
  disagreements. When none, the judge doesn't step in.
- **A conflict-only rebase is checked by.** What checks a rebase that changed the slice only where it resolved
  conflicts with its new base ("A conflict-only rebase" in "This team's shape"). With `one reviewer`, QA and then one
  code reviewer check it. With `CI and the judge`, the builder hands it straight to the judge, with no QA and no
  reviewer: the judge carries QA's and the pair's PASSes forward once CI is green at it and its own reading of
  `git range-diff` shows only the resolved conflicts changed, each keeping what both sides do, and otherwise sends it
  back as a fix. `CI and the judge` is read only while "Builders open a draft pull request" is on, since it needs CI at
  the rebased commit; with that off, with "CI runs on the draft" off, or in a repository whose CI doesn't run on the
  draft, a conflict-only rebase is checked as with `one reviewer`.
