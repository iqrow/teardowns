---
term: Time window
kind: knob
plain: The start and end of the period each value covers.
does: Compare Monday morning with the same hours last Monday or wait for two complete days. Label partial periods and the time zone.
ask: Does today include the afternoon being counted in yesterday’s total?
cues: [Through 10 am BST, Same hours last Monday]
trouble: A half-finished day looks like a collapse.
at: [-1, -0.3, 0.09]
pattern: context
sources:
  - work: microsoft-tips-for-designing-a-great-power-bi
    quote: Make sure time frames are distinct and consistent
deeper: Check a worked case with late arrivals, missing observations and groups of unequal size.
---
