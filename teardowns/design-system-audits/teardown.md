---
title: Design system audits
prompt: How do we audit a design system or recover one from a brownfield product?
root: audit
assembly:
  - title: Set the boundary
    text: Select a task, roles and environments. Record exclusions and protect evidence.
    adds: [boundary, sample, journey, team, privacy]
    makes: scope
  - title: Publish the evidence
    text: Freeze occurrence IDs, families, variants and unknowns. Stop here for the first brownfield handoff.
    adds: [capture, families, styles, states, trace]
    makes: inventory
  - title: Identify the rule
    text: Pin the existing reference. Without one, mark gaps and record conventions as provisional. Draft the full reference at step seven.
    adds: [principles, tokens, alias, component, patterns, content, layout]
    makes: system
  - title: Compare equivalent tasks
    text: Compare like contexts and trace differences across assets, code and production.
    adds: [visual, parity, identity, behavior, exception]
    makes: compare
  - title: Test the complete experience
    text: Exercise recovery with keyboard and assistive technology. Include people who use them.
    adds: [focus, contrast, semantics, errors, research]
    makes: access
  - title: Write the diff
    text: Attach evidence to the applicable rule. Record user harm even where no rule exists.
    adds: [baseline, cause, risk, decision, coverage]
    makes: diff
  - title: Propose the system
    text: Publish a separate candidate reference, old-to-new map and pilot. Give every proposed change an acceptance condition.
    adds: [merge, gap, replacement, pilot, migration]
    makes: target
  - title: Assign follow-up
    text: Agree on owners, version support, migration dates and the next review.
    adds: [intake, adoption, outcome, drift, reuse, review]
    makes: govern
  - title: Hand over the audit
    text: Deliver the dated inventory, versioned reference, findings register and proposed migration together. Keep the original observations intact for the next comparison.
    adds: [scope, inventory, system, compare, access, diff, target, govern]
    makes: audit
---

Start with a task someone needs to finish. Capture what shipped, find the rule in force and write the proposal separately. Without an existing system, deliver the inventory before proposing a reference. All examples and counts are illustrative.
