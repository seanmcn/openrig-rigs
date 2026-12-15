# Your team reviews in pairs

Where your role file says "the code reviewers", this team uses a review pair: two of its code reviewers, one on each
runtime, which the clerk names for each slice when QA first passes it. The builder hands
each commit to QA first, and to both reviewers once QA passes it, all but a docs-only fix ("A docs-only fix" in "This
team's shape"). They review independently, and the judge compares their reviews and sends the builder one list.

- **Both reviews in the pull request:** the release manager reports them in the description, from the judge's record,
  with what each reviewer ran and at which commit, and how the disagreements were settled.
- **While a runtime is out:** a slice's two reviewers may run on one runtime until its plan resets ("While a runtime is out"
  in "This team's shape"). The pull request says so. Nothing is yours to decide there unless the clerk asks.
- **With seats dispatched,** the seat dispatcher gives each slice its two reviews, and asks you, not the clerk, before
  any review would use two reviewers on one runtime. Answer it as your role file's "When seats are dispatched" says.
