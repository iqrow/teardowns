---
term: "Cancellation and recovery"
kind: "process"
plain: "Asking a running operation to stop can race with completion."
does: "Distinguish closing a progress view, requesting cancellation, confirmed cancellation and reversing completed work. Reconcile the final state before offering another run. Surface any results already committed."
ask: "If the operation finishes while the confirmation dialog is open, what does the user see?"
cues: ["Running", "Result available"]
sources: [{"work": "workflow-cancel", "quote": "The server makes a best effort to cancel the operation, but success is not guaranteed.", "flag": "The excerpt supports the underlying behaviour. The paths and audit questions are illustrative."}]
links: [{"rel": "see also", "to": "partial"}]
at: [-1.59, -0.875, 0.06]
---
