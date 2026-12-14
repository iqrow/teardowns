---
term: Refresh cadence
kind: knob
plain: How often the page asks for new observations.
does: Match the interval to the feed and the decision. If the source publishes hourly, polling every second cannot make it more current.
ask: Will rows move just as someone tries to select a case?
cues: [Refresh interval, Manual refresh]
trouble: An updating clock implies the underlying data just changed.
at: [-1, 1.4, 0.09]
sources:
  - work: grafana-dashboard-best-practices
    quote: Avoid unnecessary dashboard refreshing to reduce the load on the network or backend
---
