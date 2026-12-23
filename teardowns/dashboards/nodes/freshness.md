---
term: Data freshness
kind: measure
plain: How recent the observations are. A page can reload now and still show yesterday’s queue.
does: Show the latest covered time beside the affected figures. Mark a delayed feed and say which actions need a fresh check.
ask: If one feed stopped, which number would still look live?
cues: [Cases through 09:42 BST, Feed delayed]
trouble: The page clock advances while the queue stands still.
at: [1, 1.44, 0.09]
links:
  - {to: refresh, rel: see also}
  - {to: failure, rel: see also}
  - {to: reporting-lag, rel: see also}
pattern: context
sources:
  - work: bach-et-al-dashboard-design-patterns
    quote: indicates when the data was last updated
---
