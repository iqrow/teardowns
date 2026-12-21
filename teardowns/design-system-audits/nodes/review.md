---
term: Review cycle
kind: loop
plain: A repeatable inventory, decision and follow-up sequence.
does: At a release or scheduled review, replay the fixed sample and add new risks. Reopen regressions and retire expired exceptions.
ask: When will this decision be checked again?
cues: [Release date, Follow-up sample]
at: [-1.71, -0.575, 0.07]
loop:
  type: cycle
  through: [scope, inventory, compare, diff, target, govern]
sources:
  - work: uswds-maturity-model
    quote: Evaluate and improve your product by listening to your audience
    flag: The excerpt supports the underlying practice. Examples, proposed fields and workflows are illustrative.
---
