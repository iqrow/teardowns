---
term: Drift correction
kind: loop
plain: A balancing loop reduces recurrent divergence.
does: Compare against a reviewed baseline, isolate the cause, repair it and repeat the comparison. Review intended changes before accepting a new baseline.
ask: Which local fix keeps recurring?
cues: [Repeated diff, Approved baseline]
at: [-1.71, -0.085, 0.07]
loop:
  type: balancing
  through: [visual, cause, decision, migration]
sources:
  - work: storybook-visual-tests
    quote: If the changes aren't intentional, fix the story and rerun the tests
    flag: The excerpt supports the underlying practice. Examples, proposed fields and workflows are illustrative.
---
