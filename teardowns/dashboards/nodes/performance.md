---
term: Dashboard performance
kind: measure
plain: How long it takes before readers can trust and use the result.
does: Measure from the filter change to the last affected view settling. Try a busy period on a slow connection. Move rarely used views to detail if they delay the main decision.
ask: Which panel holds up the first useful action?
cues: [Results ready before secondary detail, Visible wait on a slow panel]
trouble: People press Apply again because one panel still shows the old scope.
at: [1, 0.5, 0.09]
sources:
  - work: tableau-best-practices-for-effective-dashboards
    quote: Too many views can also interfere with the performance of your dashboard after it's published
---
