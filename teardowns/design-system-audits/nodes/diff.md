---
term: Audit findings and prioritisation
aka: [audit report, gap register]
kind: part
plain: A register of differences with a decision attached to each.
does: Use one row per cause and link affected occurrences. Separate observed behaviour, current expectation, user effect, proposal and acceptance evidence.
ask: Could someone disagree with our proposal and still reproduce the finding?
cues: [F03 links O17, Cause and owner]
children: [baseline, cause, risk, decision, coverage]
at: [-1.71, -0.575, 0.07]
variants:
  - label: Where to act
    items:
      - id: product
        name: Product
        plain: The shared control works. Remove the local override.
        sources:
          - work: uswds-migration-guide
            quote: search your codebase for use of a key class name associated with that component
            flag: The excerpt supports the underlying practice. Examples, proposed fields and workflows are illustrative.
      - id: system
        name: System
        plain: A library defect reproduces across consumers. Fix the shared source.
        sources:
          - work: gov-uk-contribution-criteria
            quote: design resources are consistent with the styles, components and patterns
            flag: The excerpt supports the underlying practice. Examples, proposed fields and workflows are illustrative.
      - id: guidance
        name: Guidance
        plain: The implementation is sound but the example omits recovery.
        sources:
          - work: brad-frost-atomic-design
            url: https://atomicdesign.bradfrost.com/chapter-5/
            page: Chapter 5
            quote: an attractive, easy-to-use style guide with helpful accompanying documentation
            flag: The excerpt supports the underlying practice. Examples, proposed fields and workflows are illustrative.
      - id: research
        name: Research
        plain: Evidence conflicts. Observe the task before choosing a rule.
        sources:
          - work: gov-uk-contribution-criteria
            quote: shown to work with a representative sample of users, including those with disabilities
            flag: The excerpt supports the underlying practice. Examples, proposed fields and workflows are illustrative.
sources:
  - work: w3c-wcag-em
    quote: clear issue descriptions, steps to reproduce, severity of the findings
    flag: The excerpt supports the underlying practice. Examples, proposed fields and workflows are illustrative.
---
