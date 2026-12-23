---
term: Filter update timing
aka: [batch, instant]
kind: knob
plain: When a changed control takes effect.
does: Refresh immediately for a cheap single choice. For costly combinations, collect edits behind Apply and distinguish pending choices from the scope of the visible results.
ask: If a user changes three controls quickly, which combination produced this chart?
cues: [Apply button, Pending changes labelled]
trouble: The heading changes while the results still belong to the previous query.
at: [-2, -1.1, 0.09]
links:
  - {to: performance, rel: see also}
variants:
  - label: When results change
    items:
      - id: instant
        name: Instant
        plain: Refresh after a single choice. Choose it when people change one filter at a time. Wrong when each refresh is slow.
        sources:
          - work: ibm-carbon-filtering
            quote: This method returns results after each individual selection is made
          - work: ibm-carbon-filtering
            quote: This is a good solution for when the user is only selecting from one category or the user is expected to only make one filter selection.
      - id: batch
        name: Batch
        plain: Collect several changes before a slow query. Choose it when people set several filters together, or when the data comes back slowly.
        sources:
          - work: ibm-carbon-filtering
            quote: Use a batch filter when all filters are applied together
          - work: ibm-carbon-filtering
            quote: The batch filter works best when the user is making several filtering selections across different categories … Batch filtering is also a good solution for slow data-return speeds.
sources:
  - work: ibm-carbon-filtering
    quote: Batch filtering is also a good solution for slow data-return speeds
---
