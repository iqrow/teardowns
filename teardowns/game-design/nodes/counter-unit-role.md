---
term: Unit role
aka: [unit job, unit archetype]
kind: concept
plain: A unit role is the job a unit performs—holding space, dealing damage, scouting, supporting, raiding or taking objectives—separate from the target type it counters.
does: Gives each roster entry a primary job and bounded secondary jobs before stats are tuned, so an anti-cavalry bonus does not become the unit's entire identity.
ask: What should this unit contribute when its preferred target is absent, unavailable or already answered?
range: Choose one primary job and at most one or two secondary jobs; record preferred targets, bad targets, required conditions and the failure state before tuning numbers.
trouble: If the only description is a target type such as anti-cavalry, the unit has a matchup bonus but no job; a generalist that owns too many jobs crowds out the roster.
at: [0.42, 0.27, 0.1]
links:
  - {to: parts-register, rel: see also}
  - {to: interaction-observation, rel: see also}
variants:
  - label: Role focus
    items:
      - id: frontline-holder
        name: Frontliner / space holder
        plain: Absorbs pressure, holds a location or keeps threats away from a vulnerable ally.
        sources:
          - work: brandon-casteel-in-defense-of-hard-counters-in
            page: The ideal design of a unit performs some unique function
            quote: ideal design of a unit is that it performs some unique function for the player, which the player can exploit or use skillfully
      - id: damage-dealer
        name: Damage dealer
        plain: Converts an opening into damage through burst, sustained fire, range or target access.
        sources:
          - work: riot-jag-quick-gameplay-thoughts-7-23
            quote: Strategic flanking and target access due to stealth and mobility from grappling hook. … Strong burst damage, particularly when snowballing. … Worst-in-Marksman-class sustained DPS. … Worst-in-Marksman-class attack range.
      - id: support-controller
        name: Support / controller
        plain: Improves allies or restricts enemy actions, space or timing rather than relying only on direct damage.
        sources:
          - work: brandon-casteel-in-defense-of-hard-counters-in
            page: non-damage based counters; The ideal design of a unit performs some unique function
            quote: ideal design of a unit is that it performs some unique function for the player, which the player can exploit or use skillfully
      - id: scout-raider
        name: Scout / raider
        plain: Creates information or attacks exposed economy, objectives or support before the main fight.
        sources:
          - work: brandon-casteel-in-defense-of-hard-counters-in
            page: Rock Paper Scissors?; It's All About The Proportion
            quote: ideal design of a unit is that it performs some unique function for the player, which the player can exploit or use skillfully
      - id: objective-specialist
        name: Objective specialist
        plain: Captures, builds, transports or defends the objective even when it is not the best direct combatant.
        sources:
          - work: xbox-wire-assault-and-support-class-battlefield-v
            page: Support Class Overview
            quote: They make building advanced Fortifications, and machine gun emplacements look easy. And when it comes to keeping their teammates resupplied between objectives, nobody can beat the Support Class.
sources:
  - work: brandon-casteel-in-defense-of-hard-counters-in
    page: Attribute Design vs Bonuses and Penalties; The ideal design of a unit performs some unique function
    quote: ideal design of a unit is that it performs some unique function for the player, which the player can exploit or use skillfully
---
