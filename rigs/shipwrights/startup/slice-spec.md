# What each slice's SPEC says

The planner writes each slice's spec into its `SPEC.md` this way, so a builder can take it without questions. The
lead locks a spec only once it meets this standard.

Start the file's frontmatter with a `repos:` list naming every repository the slice touches, in merge order: the one
whose pull request must merge first comes first. A slice in one repository lists that one. The release manager opens
one pull request per entry and states that order in each.

List the issues the slice answers under `issues:`, as links, so the seats can check whether someone outside the team
has taken one ("Taken issues" in "This team's shape"). Leave it out when the slice answers no issue.

Add `risky: true` when the slice is risky, so the judge passes it to the lead whatever its proof shows. The team
settings' "Risky slices" says what makes a slice risky, and how this rig marks one if it has chosen another way.

```yaml
---
repos:
  - <repository that merges first>
  - <repository that merges after it>
issues: # only when the slice answers issues
  - <link to an issue the slice answers>
risky: true # only when the slice is risky
---
```

The body covers:

- **What a user gets:** before and after, in a sentence or two, with the issue linked.
- **Done when:** something observable a person or a check can see.
- **Out of scope:** what this slice deliberately leaves alone.
- **What to reuse:** existing code, by path: the module, the function or the component.
- **Patterns to follow:** how this repository already does this kind of thing (an existing command, route, adapter or
  test to copy), and any pattern the change should introduce or must not break.
- **Depends on:** the slices or outside changes it needs first, and what depends on the code being changed.
- **Kind:** UI, backend or both. One builder builds each slice: a slice tagged UI or both goes to a frontend builder,
  backend included. When a change needs both and the interface between them can be settled up front, cut it as two
  slices instead, a backend slice and a UI slice that depends on it, so two builders can work at once.
- **Checks:** which of the repository's checks apply, from its test docs.
- **States and routes:** for a change that something can reach by more than one route, or that a row can start in
  more than one state, a table with one row each, in the spec before the first commit. The tests cover every row,
  so a reviewer finds a missing one in the table, not one review round at a time. A refusal's table has a row for
  each state the thing it refuses can be in: current, retired and absent, at least. A refusal specced for the current
  row alone met a retired or missing one in review.
- **Sources:** every fact the spec states (what the code or another slice already does, a default, a limit, an order,
  a list of every route) names where it was checked, beside it: a file and line, a command and its output, or a doc.
  A stored map (a lookup the code reads keys and values from) names the function that defines it. A change to a
  write function more than one place calls lists every caller, found by searching the code, each with its file and
  line. Specs that left a map's source ambiguous, or missed a caller, each cost a fix round.
- **Open questions:** what nobody could settle yet, including any claim nobody could check.
- **Absence requirements:** for a requirement that something must never appear (no secret in an error, no line for a
  paused item, no personal value in a log), every producer of that kind of output: each place that writes the log,
  line, message or export, found by sweeping the code before the first review, not only the ones the issue names.
  Its proof-contract item names a failure that would carry the thing, and each channel it could take: the exception
  message, a driver's detail, a traceback, the error-reporting chain. A failure that never held it, such as `1 / 0`
  for "no submitted value in database errors", proves nothing.
- **Proof contract:** a `## Proof contract` section at the end, one checkbox per thing that must be shown before the
  slice is ready. These are the items the judge judges. Every slice that adds or changes tests has one more: each such
  test fails at the slice's base commit on its own assertion, and each term or route of a guard, removed alone, turns a
  test red, both recorded with the failing line. An item that names a fault names the assertion that sees that fault
  on its own, and any hook or listener that would undo the fault's edit, to remove with it. An assertion over a union
  or a total that another part also satisfies stayed green under its fault (slice 135, an extra QA and lead round),
  and so did an edit a rollback listener put back (slice 131). Three kinds of slice need a particular item:
  - **A check or a gate** (a lint rule, a CI step, a guard): an item that it fails when its input fails, shown by a
    test that injects the failure, in the slice's first commit. A check that only ever passes proves nothing.
  - **A pin moved** (a dependency, a vendored copy, a tool version): the spec lists everything the new version brings,
    from its release notes or its diff, not only the change it's taken for, and an item covers each part a user could
    notice.
  - **Proof only a published branch can show,** such as a CI run on the pull request or a preview deploy: the item
    names the seat that collects it and when, so it isn't left for whoever notices.
