# This team reviews in pairs

Where your role file says "the code reviewers", this team uses a review pair: the team's two code reviewers, one on
each runtime, whom the clerk names for your slice once QA has first passed a commit. Hand each commit to both of them.
Their findings reach you as one list from the judge, so answer the whole list in one fix commit and say which finding
each change answers. Hand on a docs-only fix as "A docs-only fix" in "This team's shape" says.

When the team setting "Seats are dispatched" is on, nobody names the pair: send each commit QA has passed with
`review`, as your role file's "When seats are dispatched" says, and the seat dispatcher gives it to the slice's two
reviews. The judge's one list still comes back to you, with `builder`.
