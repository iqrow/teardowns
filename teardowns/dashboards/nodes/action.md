---
term: Row action
kind: part
plain: A control that acts on one named record.
does: Put Assign on the case row. For a bulk operation, show the selection count and scope before confirmation.
ask: Which cases will this change across pages?
cues: [Assign beside ID, Selected count before batch action]
trouble: Selecting a page silently assigns the whole filtered queue.
at: [-2.2, 0.05, 0.09]
sources:
  - work: ibm-carbon-data-table
    quote: Inline actions are functions that might be performed on a specific table row
---
