---
term: Corrective feedback
kind: loop
plain: Detect the gap, intervene and check the same measure again.
does: Assign the case and send a reply. Check that the case leaves the overdue list. The total might still rise if more cases became overdue in the meantime.
ask: What observation proves the intervention helped?
cues: [Overdue count before action, New count after reply]
trouble: Closing a notification hides an unanswered case.
at: [1, -0.3, 0.09]
loop:
  type: balancing
  through: [threshold, triage, action, feedback, metrics]
sources:
  - work: gov-uk-how-to-set-performance-metrics-for-your
    quote: measure the effect of a specific course of action you’ve chosen to follow
---
