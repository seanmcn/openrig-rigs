# Team settings

These settings shape how the team works. Every seat reads this file at start and at
refocus, so a change reaches a seat at its next start or refocus. To change one, edit its
default here, or ship your own copy of this file in its place.

| Setting | Default | Read by |
| --- | --- | --- |
| Slices in flight | 2 | clerk |
| Slices ready ahead | 2 | planner, clerk |
| Heavy suites at once | 2 | builder, qa, code-reviewer |
| Disagreement rounds before the person is asked | 2 | judge, lead |
| Confirm each triage result with the person | off | planner |
| Slice time limit | 4 working hours | clerk, lead |
| One-runtime review pairs while a runtime is out | on | clerk |
| Risky slices | `risky: true` in the spec | planner, judge, lead |
| Seats are dispatched | off | every seat |
| Seat request command | none | every seat |

- **Slices in flight.** How many slices may be handed on at once. With the default and one
  builder, one slice is being built while another is in QA, review or judging; the clerk holds
  the rest in the queue. A slice is in flight from its build row until the judge has judged it
  and released its seats, so one waiting on a merge doesn't hold a place. A team grown to
  several builders sets about two for each builder.
- **Slices ready ahead.** How many slices the clerk could hand on right now, beyond the ones
  in flight, so a builder that frees up always has one to take. A slice counts only when it
  is locked and in its mission's ready set (`rig scope mission graph <mission>`). Each time
  the clerk hands a slice on or releases one's seats, it tells the planner when fewer count,
  and the planner cuts the next. The planner never cuts further ahead than this: a spec
  written long before it is built goes stale. When "Seats are dispatched" is on, neither
  this setting nor "Slices in flight" is read: the rig that provides the seat dispatcher
  bounds the slices in flight in each repository, and the clerk hands on every slice in a
  mission's ready set.
- **Heavy suites at once.** How many heavy suites may run at once across the rig. The rig's
  own files name which of a repository's suites are heavy; where they name none, its full
  suite and any suite that starts containers are.
- **Disagreement rounds before the person is asked.** How many fix rounds a disagreement
  between the builder and a reviewer or QA may go before the lead takes it to the person,
  with both sides' case. The judge settles the first round, and passes a disagreement
  still not settled after it to the lead.
- **Confirm each triage result with the person.** When on, the planner has the lead ask the
  person to confirm each triage result before it becomes a slice. When off, the result
  becomes a slice straight away.
- **Slice time limit.** How long a slice's build may run before the lead looks at it,
  counted in working hours from when the clerk created the build row, or, when "Seats are
  dispatched" is on, from when the clerk sent the slice's seat request for a builder. Each
  time its reminder wakes it, the clerk counts the working hours of every open build, and
  passes the lead only a build past the limit.
- **One-runtime review pairs while a runtime is out.** When on, while one runtime's plan has
  reached its usage limit, its reviewer runs on the other runtime with that runtime's profile
  ("While a runtime is out" in "This team's shape"), so the pair shares a runtime and slices keep
  moving. The two reviewers then run different models, and the pull request says so. Pairs go
  back to one of each by themselves once the plan resets. When off, a slice waits for both
  runtimes. When "Seats are dispatched" is on, this setting is not read: the seat dispatcher
  asks the person, through the lead, before any review runs on one runtime.
- **Risky slices.** How a slice is marked risky, so the judge passes it to the lead whatever
  its proof shows, and the repository's own merge rules hold it for the person. The planner
  adds `risky: true` to the frontmatter of a slice's `SPEC.md` when the slice changes
  authentication or sign-in, permissions, secrets, payments, personal data, a database
  migration or deletion, a native dependency or anything that needs a new app build, the
  app's build or EAS configuration, or a deploy or CI workflow, or when its iOS proof was
  skipped or failed. A rig may name more, or fewer, in its own copy of this file.
- **Seats are dispatched.** When on, seats ask for a role rather than a named seat, and
  the rig's seat dispatcher chooses the seat when it is needed and shelves each worker
  seat's conversation between steps, as "Dispatched seats" in "This team's shape" says.
  The clerk then no longer assigns or relaunches worker seats. Turn it on only in a rig
  that runs a seat dispatcher, and set "Seat request command" with it. When off, the clerk
  assigns every seat a slice holds, as "Which seats a slice holds" says.
- **Seat request command.** The command a seat runs to send a seat request to the rig's
  seat dispatcher, such as `<seat request command> qa --slice <mission>/<slice> ...`. The
  rig that provides the dispatcher names it here, and its program also takes
  `flagged <seat>` in place of `request`, for a seat a content filter stopped ("Security
  advisories and content filters" in "This team's shape"). It has no default, and is read
  only while "Seats are dispatched" is on.
