---
term: Visual regression
kind: process
plain: A difference between a known rendering and a new one.
does: Hold content, viewport, fonts, state and theme constant. Overlay the images, inspect computed values and trace differences before updating the baseline.
ask: Is this a changed token, fallback font or intentional revision?
cues: [Baseline and new crop, Highlighted edge pixels]
at: [-1.71, 0.65, 0.07]
sources:
  - work: storybook-visual-tests
    quote: compare those snapshots to baselines — last known “good” snapshots
    flag: The excerpt supports the underlying practice. Examples, proposed fields and workflows are illustrative.
---
