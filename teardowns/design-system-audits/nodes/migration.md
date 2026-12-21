---
term: Migration plan
kind: process
plain: An ordered route from old uses to the supported version.
does: Map old names and props to replacements, identify consumers, ship compatibility guidance, migrate in waves and keep a rollback path. Retire only after checking remaining usage.
ask: Who still depends on the old API?
cues: [v1 → v2 mapping, Last consumer tracked]
at: [-1.71, -0.33, 0.07]
sources:
  - work: uswds-migration-guide
    quote: We deprecated the $theme-site-max-width variable. We’re using $theme-grid-container-max-width instead.
    flag: The excerpt supports the underlying practice. Examples, proposed fields and workflows are illustrative.
---
