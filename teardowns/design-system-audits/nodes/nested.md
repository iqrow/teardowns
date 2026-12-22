---
term: "Cross-object workflows"
kind: "process"
plain: "An unfinished task needs a related record that may not exist yet."
does: "Offer search and selection first. If creation is needed, open a bounded child flow. Restore the parent draft and select the new record on success. On cancellation return focus to the original field. Track whether the child survives a later parent failure."
ask: "When the parent is abandoned, who owns the newly created child?"
cues: ["Draft invoice", "Resume invoice"]
sources: [{"work": "workflow-nested", "quote": "When you click “Add another question”, you’ll get a popup window with the “Add question” form.", "flag": "The excerpt supports the underlying behaviour. The paths and audit questions are illustrative."}]
links: [{"rel": "see also", "to": "creation"}, {"rel": "see also", "to": "partial"}]
aka: ["related record", "sub-resource"]
at: [-1.59, 0.625, 0.06]
---
