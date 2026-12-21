---
term: Implementation provenance
kind: process
plain: The route from a rendered element to the code and design assets that produced it.
does: Trace the DOM or native view to package version, wrapper, override and design instance. Flag detached copies. Count unknown origins explicitly.
ask: Could an upstream fix reach this screen?
cues: [Button v2 → wrapper, Local focus override]
at: [-1.71, -0.33, 0.07]
sources:
  - work: uswds-migration-guide
    quote: search your codebase for use of a key class name associated with that component
    flag: The excerpt supports the underlying practice. Examples, proposed fields and workflows are illustrative.
---
