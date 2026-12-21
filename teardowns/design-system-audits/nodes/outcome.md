---
term: Outcome monitoring
kind: measure
plain: A repeated measure tied to the original user problem.
does: Track failed retries per attempted recovery alongside release version and traffic mix. Compare equivalent windows and investigate confounders before attributing improvement.
ask: Did blocked retries decline for the affected users?
cues: [Before and after rates, Release marked]
at: [-1.71, 0.16, 0.07]
links:
  - {rel: see also, to: research}
sources:
  - work: uswds-design-principles
    quote: How have these metrics performed over the life of the service
    flag: The excerpt supports the underlying practice. Examples, proposed fields and workflows are illustrative.
---
