---
term: Threshold rule
aka: [SLA, breach]
kind: knob
plain: A boundary that changes how a reading is treated.
does: Write the rule in the unit people use. Here a wait of exactly 30 minutes is on time and any longer is late. Evaluate before rounding. Give unknown waits their own state.
ask: What should appear at the boundary and when there is no timestamp?
cues: [Over 30 min rule, Unknown shown separately]
trouble: A rounded 30 min row says overdue with no explanation.
at: [0.9, 0.55, 0.09]
links:
  - {to: baseline, rel: see also}
pattern: context
sources:
  - work: bach-et-al-dashboard-design-patterns
    quote: Thresholds make an explicit judgment about a data point
---
