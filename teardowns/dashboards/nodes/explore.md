---
term: Exploration cycle
kind: loop
plain: Look at the whole, narrow to a group, inspect cases and return to compare another group.
does: Keep the comparison period fixed while moving between channels. Record a possible explanation and look for an exception.
ask: Can you get back to exactly the view that raised the question?
cues: [Selected slice, Return path to overview]
trouble: Back drops the date range and the comparison starts over.
at: [-1, 0.5, 0.09]
loop:
  type: cycle
  through: [metrics, filters, drill, analysis]
sources:
  - work: microsoft-drillthrough-in-power-bi-reports
    quote: navigate from a summary view to a detailed report page filtered to a specific context … This button allows users to return to the original page
---
