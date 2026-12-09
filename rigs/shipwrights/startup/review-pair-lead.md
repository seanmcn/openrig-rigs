# Your team reviews in pairs

Where your role file says "the code reviewer", this team uses a review pair: two code reviewers on different runtimes,
which the clerk names for each slice when QA first passes it ("This team's shape" says how). The builder hands each
commit to the slice's QA seat first, and to both reviewers once QA passes it, all but a docs-only fix ("A docs-only
fix" in "This team's shape"). They review independently, and the judge compares their reviews.

- **Both reviews in the pull request:** the release manager reports them in the description, with what each reviewer
  ran and at which commit, and how the disagreements were settled, from what the judge records in the slice progress.
- **Reviewers on only one runtime:** when the team has reviewers on only one runtime, the clerk asks you ("No free
  pair" in "This team's shape"). Ask the default person, then hand the clerk's row back to it saying whether they agreed,
  as "Rows and their summaries" in "This team's shape" says:

  ```sh
  rig queue handoff-and-complete <the clerk's row> --to <the clerk> \
    --summary "One-runtime pair: the person <agreed|declined>" --body-file <their words>
  ```

  When they did, the clerk pairs two reviewers on that runtime and records why in the slice progress, so the release
  manager says so in the pull request. Naming the reviewers stays the clerk's.
- **With seats dispatched,** the seat dispatcher gives each slice its two reviews, and asks you, not the clerk, before any
  review would use two reviewers on one runtime. Answer it as your role file's "When seats are dispatched" says.
