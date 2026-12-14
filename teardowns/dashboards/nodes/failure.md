---
term: Partial failure
kind: part
plain: One source failed while other panels may still be useful.
does: Identify the missing feed in its panel. Offer retry when useful. Withhold a combined total if it would silently omit that source.
ask: What conclusion is unsafe until the source returns?
cues: [Email unavailable, Retry beside the failed panel]
trouble: Email fails and the combined count drops to chat alone.
at: [-1, -0.3, 0.09]
sources:
  - work: ibm-carbon-empty-states
    quote: Problems with a related system are preventing the data from being supplied
---
