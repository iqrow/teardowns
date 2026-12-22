---
term: "Escalation"
kind: "process"
plain: "An unacknowledged request can pass to another responder after a deadline."
does: "Compare an ordinary reminder with a transfer of responsibility. PagerDuty stops escalating on acknowledgement. Track acknowledgement and resolution separately and inspect a late reply from the first owner."
ask: "What stops the clock, and what proves the underlying work is complete?"
cues: ["Waiting", "Acknowledged"]
sources: [{"work": "workflow-escalate", "quote": "Once a responder acknowledges, the policy stops escalating and PagerDuty stops sending notifications.", "flag": "The excerpt supports the underlying behaviour. The paths and audit questions are illustrative."}]
links: [{"rel": "see also", "to": "handoff"}]
aka: ["deadlines", "delegation"]
at: [-1.59, -0.375, 0.06]
---
