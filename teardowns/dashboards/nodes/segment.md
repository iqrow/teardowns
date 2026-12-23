---
term: Segmentation
aka: [breakdown, drill by group, mix shift, Simpson’s paradox]
kind: part
plain: Break an overall result into groups that could behave differently.
does: Suppose chat stays at 5% late and email at 15%. If email’s share of cases grows from a quarter to half, the overall late rate rises from 7.5% to 10% even though neither channel got slower.
ask: Does the trend hold inside each group?
cues: [Email and chat rows, Case volume next to each rate]
trouble: A change in channel volume looks like a change in service.
at: [-2, -1.1, 0.09]
links:
  - {to: small-numbers, rel: see also}
sources:
  - work: gov-uk-how-to-set-performance-metrics-for-your
    quote: Using segments correctly will help you identify and understand trends
deeper: Check a worked case with late arrivals, missing observations and groups of unequal size.
---
