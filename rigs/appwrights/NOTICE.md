# Notice

Appwrights is derived from this repository's Shipwrights team (`rigs/shipwrights`, version 2.8.0), which is built on
Workshop with a review pair (`rigs/workshop-review-pair`) from
[mvschwarz/openrig-world](https://github.com/mvschwarz/openrig-world) at commit
`d544888b4c9973164e7986d7e0344a7ceca89a8c`, Copyright the OpenRig authors, licensed under the Apache License 2.0. The
licence is in `LICENSE`. Shipwrights' `NOTICE.md` lists what it changed from Workshop; these files change Shipwrights':

| File here | Shipwrights' file | What changed |
|---|---|---|
| `rig.yaml` | `rig.yaml` | Named `appwrights`; nine seats by default: `orch.lead`, `orch.clerk` and `orch.planner-1`, `dev.builder-1`, `quality.qa-1`, `review.reviewer-1`, `review.reviewer-2` and `review.judge-1`, and `release.manager-1`. Builders, QA seats, code reviewers, planners, judges and release managers grow as Shipwrights' do; no peer or frontend builder, and one clerk that doesn't grow. The clerk observes the lead, the planners and the release managers. |
| `configurations.yaml` | `configurations.yaml` | The nine seats; the recommended preset puts the lead, clerk, planner, builder and `reviewer-1` on Claude Code, and QA, `reviewer-2`, the judge and the release manager on Codex. |
| `settings.md` | `settings.md` | Adds "Slices in flight" (2), "Slices ready ahead" (2) and "Heavy suites at once" (2); one-runtime review pairs are on; the planner marks risky slices, and native dependencies, app build configuration and skipped iOS proof are risky too. |
| `CULTURE.md` | `CULTURE.md` | The builder opens a slice's pull request as a draft at its first commit, and the release manager marks it ready once the judge has judged it. |
| `startup/context.md` | `startup/context.md` | The clerk hands the person's goal to the planner, which cuts it. |
| `startup/team-shape.md` | `startup/team-shape.md` | Nine seats, of which builders, QA seats and code reviewers grow, and planners, judges and release managers rarely; slices in flight and slices ready ahead; the earlier slice comes first; the clerk picks the least-busy seats, and a builder never builds two slices at once; a slice's pull request is a draft from its first commit; heavy suites run up to a setting at once; security advisories are checked by version, and a seat a content filter flagged is relaunched fresh; what a pair does while a runtime's plan is out. |
| `startup/lead-first-move.md` | `startup/lead-first-move.md` | The planner sorts and cuts each goal; the lead tells the person and asks their questions. |
| `startup/slice-spec.md` | `startup/slice-spec.md` | No slice kind; the proof contract opens with a **Platforms** line (`web`, or `web + iOS` with a reason) and names its seed. Signed-in screens are proven on the web when the repository's QA can sign in there. |
| `startup/review-pair-*.md` | `startup/review-pair-*.md` | The pair is two code reviewers on different runtimes; both send their findings to the judge, which sends the builder one list; the release manager reports both reviews in the pull request. |
| `agents/appwrights/agent.yaml` | `agents/shipwrights/agent.yaml` | Roles `lead`, `clerk`, `planner`, `builder`, `qa`, `code-reviewer`, `judge` and `release-manager`, one profile per runtime each; version 0.1.0. |
| `agents/appwrights/guidance/lead.md` | `lead.md` | The lead is the seat the person talks to: the planner's questions and news reach the person through it. It decides the slices the judge passes it, and offers the person the planner's survey when asked to find work. |
| `agents/appwrights/guidance/planner.md` | `planner.md` | Long-lived; also locks the specs it writes and hands them to the clerk, keeps "Slices ready ahead" met, and sends the lead what the person should hear. |
| `agents/appwrights/guidance/clerk.md` | `clerk.md` and `peer.md` | The clerk hands goals to a planner, keeps to the slices in flight, tells a planner when too few slices are ready, gives each slice the least-busy builder, QA seat and review pair, and watches the lead, the planners and the release managers, relaunching one after 10 minutes down and telling the person if it is still down 10 minutes later. Only a mission's row stays open until the mission is complete: a lead's fix or rebase is handed off to the builder, closing the lead's row, and the clerk checks its own open rows before each turn ends. |
| `agents/appwrights/guidance/builder.md` | `builder-backend.md` and `builder-frontend.md` | Full-stack builders; the Expo and React Native skills; the web export at phone width for UI changes; says when a change needs a new app build. Opens the slice's pull request as a draft at its first commit and pushes every commit; runs install, lint, typecheck and unit tests before each handoff; answers the judge's one list in one fix commit; rebases only on a conflict, or when the slice it is stacked on merges. No impeccable. |
| `agents/appwrights/guidance/qa.md` | `qa.md` | Web first, and iOS on Expo's simulators when the spec's Platforms line asks for it. Checks the proof contract, the tests for what changed and the rig's smoke run, leaving the full suite to CI, and its PASS includes CI's run at the commit. |
| `agents/appwrights/guidance/judge.md` | `judge.md` | Both reviewers' findings come to the judge, which sends the builder one list of what must change and records the optional ones for the pull request. |
| `agents/appwrights/guidance/release-manager.md` | `release-manager.md` | Long-lived; publishes a pull request the builder opened as a draft, by writing its description, adding its risk labels and marking it ready; lists the judge's optional findings under "Left for later"; closes the drafts of stopped slices. |
| `agents/appwrights/guidance/code-reviewer.md` | `code-reviewer.md` | Sends its findings to the judge, not the builder. |
| `README.md` | `README.md` | Rewritten for this team. |

`skills.md` is this team's own. `agents/appwrights/vendor/` holds copies of other people's skills, each unchanged from
the source and commit its row in `skills.md` names. Each keeps its own licence, which sits beside it in its folder, and
none of this team's Apache-2.0 licence applies to them. The Trail of Bits skills are CC-BY-SA-4.0: their copies, and any
changed copy you share, keep that licence and its attribution.
