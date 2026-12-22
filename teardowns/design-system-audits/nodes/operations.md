---
term: "Bulk and background work"
kind: "part"
plain: "A request may outlive its screen and may produce a different outcome for each item."
does: "Example audit. Select 100 rows. Exclude 8 ineligible rows. Leave the page. On return, reconcile 89 completed, 2 failed and 1 unknown against 92 submitted. Resolve the unknown before choosing a retry set."
ask: "If the original operator is gone, can another authorised person find the run and finish safely?"
cues: ["100 selected", "1 still unknown"]
sources: [{"work": "workflow-bulk", "quote": "Users can perform a single action or batch actions against selected items.", "flag": "The excerpt supports the underlying behaviour. The paths and audit questions are illustrative."}, {"work": "workflow-batch", "quote": "After creation, check the status field to track progress.", "flag": "The excerpt supports the underlying behaviour. The paths and audit questions are illustrative."}]
links: [{"rel": "see also", "to": "handoff"}, {"rel": "see also", "to": "permission"}]
children: ["bulk", "jobs", "partial", "cancel"]
aka: ["batch processing"]
variants: [{"label": "What persisted?", "items": [{"id": "failed-items", "name": "Item results", "plain": "Use per-item status when independent actions succeed or fail. In a queue the failed items can be returned for processing.", "sources": [{"work": "workflow-partial", "quote": "you can configure your event source mapping to make only the failed messages visible again.", "flag": "The excerpt supports the underlying behaviour. The paths and audit questions are illustrative."}]}, {"id": "failed-export", "name": "Incomplete export", "plain": "A read can yield incomplete output. Shopify exposes partial data after some failures. Label it incomplete before offering a download.", "sources": [{"work": "workflow-batch", "quote": "If an operation fails but retrieves partial data", "flag": "The excerpt supports the underlying behaviour. The paths and audit questions are illustrative."}]}]}]
at: [-1.59, -0.69, 0.06]
---
