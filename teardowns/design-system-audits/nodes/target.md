---
term: Design system rationalisation
aka: [rationalization, future state, to be]
kind: part
plain: A proposal for what to preserve, combine, replace or retire.
does: For brownfield work this is the second deliverable. Rank families by user need, reuse, evidence and migration risk. Publish candidate decisions separately until approved.
ask: What is the smallest shared system that supports real tasks?
cues: [Current → proposed mapping, Retirement candidates]
children: [merge, gap, replacement, pilot, migration]
at: [-1.71, -0.82, 0.07]
variants:
  - label: Disposition
    items:
      - id: keep
        name: Keep
        plain: Retain a proven solution and document its scope.
        sources:
          - work: gov-uk-contribution-criteria
            quote: evidence to show that it’s better than the existing version
            flag: The excerpt supports the underlying practice. Examples, proposed fields and workflows are illustrative.
      - id: merge
        name: Merge
        plain: Unify implementations that serve the same job.
        sources:
          - work: gov-uk-contribution-criteria
            quote: It does not replicate something already in the Design System
            flag: The excerpt supports the underlying practice. Examples, proposed fields and workflows are illustrative.
      - id: extend
        name: Extend
        plain: Add a compatible state to an existing control.
        sources:
          - work: gov-uk-contribution-criteria
            quote: useful for many teams or services
            flag: The excerpt supports the underlying practice. Examples, proposed fields and workflows are illustrative.
      - id: replace
        name: Replace
        plain: Pilot a better contract before retiring the old one.
        sources:
          - work: gov-uk-contribution-criteria
            quote: evidence to show that it’s better than the existing version
            flag: The excerpt supports the underlying practice. Examples, proposed fields and workflows are illustrative.
      - id: local
        name: Local
        plain: Keep a specialised solution with an owner and review date.
        sources:
          - work: gov-uk-button
            quote: Only use warning buttons for actions with serious destructive consequences
            flag: The excerpt supports the underlying practice. Examples, proposed fields and workflows are illustrative.
sources:
  - work: 18f-interface-audit
    quote: choosing one of the existing approaches found on the site
    flag: The excerpt supports the underlying practice. Examples, proposed fields and workflows are illustrative.
---
