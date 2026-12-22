---
term: "Partial completion"
kind: "process"
plain: "Some effects persist even though the entire operation did not succeed."
does: "Record success, failed, skipped and unknown separately. For a record created before its attachment fails, retry the attachment against the existing ID. If both actions must succeed together, document the compensating action and what happens if that fails too."
ask: "Can users recover only the failed work without repeating a successful side effect?"
cues: ["Record saved", "Same record ID"]
sources: [{"work": "workflow-partial", "quote": "you can configure your event source mapping to make only the failed messages visible again.", "flag": "The excerpt supports the underlying behaviour. The paths and audit questions are illustrative."}, {"work": "workflow-errors", "quote": "review the rows containing errors on the import results page", "flag": "The excerpt supports the underlying behaviour. The paths and audit questions are illustrative."}, {"work": "workflow-batch", "quote": "If an operation fails but retrieves partial data", "flag": "The excerpt supports the underlying behaviour. The paths and audit questions are illustrative."}]
links: [{"rel": "see also", "to": "jobs"}, {"rel": "see also", "to": "nested"}]
aka: ["partial success", "selective retry", "compensation"]
at: [-1.59, -0.375, 0.06]
---
