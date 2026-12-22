---
term: "Long-running operations"
kind: "process"
plain: "The request is accepted now and produces a result later."
does: "Trace queued, running, complete and failed states using a stable run identifier. Reopen the result after closing the tab. Show progress only when measurable. Record who can download output and when it expires."
ask: "What evidence distinguishes a finished export from a request that merely started?"
cues: ["Run 42 queued", "Retrieve result"]
sources: [{"work": "workflow-jobs", "quote": "To poll the long-running operation until it finishes, follow these steps:", "flag": "The excerpt supports the underlying behaviour. The paths and audit questions are illustrative."}, {"work": "workflow-batch", "quote": "After creation, check the status field to track progress.", "flag": "The excerpt supports the underlying behaviour. The paths and audit questions are illustrative."}]
links: [{"rel": "see also", "to": "notify"}, {"rel": "see also", "to": "output"}]
aka: ["background processing", "asynchronous jobs"]
at: [-1.59, 0.125, 0.06]
---
