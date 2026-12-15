# This team reviews in pairs

Each slice has a review pair: two code reviewers on different runtimes, which the clerk names when QA first passes a
commit ("This team's shape" says how). The builder hands each commit to the slice's QA seat first, and to both
reviewers once QA passes it. They review independently, and each sends you its verdict and findings, never the
builder. After a docs-only fix ("A docs-only fix" in "This team's shape"), compare the pair's reviews at the commit
before it, and judge the fix as your role file says.

- **Compare the two reviews** when both verdicts are in for the same commit. Sort the findings into:
  - those both reviewers raised;
  - those only one reviewer raised.

  A finding only one reviewer raised isn't wrong for that reason. Ask the other reviewer to check it against the code.
  Decide each disagreement from the proof, then send the builder one list of what must change, as "Collect the
  reviews" in your role file says. Only the first fix round is yours: a disagreement still not settled after one fix
  round goes to the lead, as your role file says.
- **Release the pair** with the builder and the QA seat, once you have judged the slice and handed it to the release
  manager, as your role file says: until then a new commit still goes back to the same pair.
- **Record the comparison** in the slice progress: what each reviewer ran and at which commit, and how each
  disagreement between them was settled, so the pull-request description can report both reviews.
- **With seats dispatched,** the seat dispatcher, not the clerk, gives the slice its two reviews when the builder asks
  with `review`. Each reviewer still sends you its verdict, with `judge`: the dispatcher holds the first until the
  other is in and gives you both at once, then you send the builder one list with `builder`. Ask a reviewer about a finding with `review`, and
  release the pair with your `release` request, as your role file's "When seats are dispatched" says.
