---
term: "Navigation context preservation"
kind: "process"
plain: "Back, a breadcrumb and a direct link can have different destinations."
does: "Compare entry from a saved filter, a second parent and an external link. Back should follow the relevant history. A breadcrumb describes hierarchy. Specify a fallback when the original list no longer exists. Check selection, pagination, scroll and keyboard focus."
ask: "Could two people open the same record and reasonably expect different return destinations?"
cues: ["Filtered queue", "Row 27 focused"]
sources: [{"work": "workflow-context", "quote": "resetting scroll to the top, scroll position will be restored for back/forward button navigation.", "flag": "The excerpt supports the underlying behaviour. The paths and audit questions are illustrative."}, {"work": "workflow-deep", "quote": "The Back button, however, does take you back to the other app.", "flag": "The excerpt supports the underlying behaviour. The paths and audit questions are illustrative."}]
links: [{"rel": "see also", "to": "hierarchy"}, {"rel": "see also", "to": "navigation"}]
aka: ["deep links", "breadcrumbs", "return destinations"]
at: [-1.59, 0.125, 0.06]
---
