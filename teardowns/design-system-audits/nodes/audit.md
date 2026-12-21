---
term: Design system audit
kind: product
plain: A review packet links the interface people use, the rules in force and a proposed next release.
does: Read one finding across all three. A checkout can match its library perfectly while both hide keyboard focus.
ask: What should change in the product, the system or both?
cues: [Observed / Required / Proposed, Linked evidence and owner]
children: [scope, inventory, system, compare, access, diff, target, govern]
variants:
  - label: Starting point
    items:
      - id: documented
        name: Existing system
        plain: Freeze the supported release. Compare shipped use against its rules, then open a separate change request for rules that fail users.
        sources:
          - work: gov-uk-contribution-criteria
            quote: it’s clearly documented which version of GOV.UK Frontend it supports
            flag: The excerpt supports the underlying practice. Examples, proposed fields and workflows are illustrative.
      - id: brownfield
        name: Brownfield
        plain: Deliver the observed inventory with uncertainty first. Then write a candidate system and migration map. Leave current conformance blank where no rule exists.
        sources:
          - work: 18f-interface-audit
            quote: Interface audits can also help you establish and document a design system
            flag: The excerpt supports the underlying practice. Examples, proposed fields and workflows are illustrative.
sources:
  - work: 18f-interface-audit
    quote: Interface audits can also help you establish and document a design system
    flag: The excerpt supports the underlying practice. Examples, proposed fields and workflows are illustrative.
---
