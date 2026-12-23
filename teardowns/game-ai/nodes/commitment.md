---
term: Commitment
aka: [hysteresis, inertia, action lock, cooldown]
kind: knob
plain: "A bias or minimum time that keeps the AI on its current choice until another option is clearly better."
does: "Stops dithering between near-equal options while still allowing a genuine change of situation to interrupt the action."
ask: "How much better must a new option be, or how long must the current action last, before it can change?"
cues: ["A target or plan held through small score changes", "A cooldown timer after a choice", "A deliberate transition instead of frame-by-frame switching"]
range: "A small score bonus, a cooldown, a minimum action duration, or commitment until success or failure."
trouble: "Units twitch between two targets, or a plan survives long after it stopped working."
pattern: pattern-hysteresis
links:
  - {to: randomness, rel: see also}
at: [0.68, 0.82, 0.08]
variants:
  - label: "Form"
    items:
      - id: commit-bonus
        name: "Score bonus"
        plain: "Add a fixed weight to the current action. Choose it when a much better option should still break in. A bonus smaller than the usual swing in scores does not stop the flicker."
        sources:
          - work: graham-utility-theory
            page: "Section 9.7"
            quote: "This will cause the AI to tend to remain committed until something truly better comes along."
          - work: isla-halo-2-ai
            page: "choosing by score"
            quote: "with the previous tick's winner given an added bonus to avoid dithering"
            flag: "The warning about a bonus that is too small is this map's inference."
      - id: commit-cooldown
        name: "Cooldown"
        plain: "Weight the new choice very heavily for a while, then let the weight drop. Choose it when a choice needs time to take effect."
        sources:
          - work: graham-utility-theory
            page: "Section 9.7"
            quote: "This weight can revert at the end of the cooldown period, or it can gradually drop as well."
            flag: "The source describes the mechanism. When to choose it is this map's inference."
      - id: commit-lock
        name: "Until finished"
        plain: "Make no new decision until the action ends. Choose it when characters should see things through, as in The Sims Medieval. It is the wrong form for an agent that has to run from sudden danger."
        sources:
          - work: graham-utility-theory
            page: "Section 9.7"
            quote: "Once they chose an action, they would commit to performing that action. Once the Sim completed (or failed to complete) their action, they would choose a new action."
          - work: straatman-killzone-3-bots
            page: "Section 29.4.2, p. 382"
            quote: "it will abort the heal in favor of a self-preservation branch (such as fleeing from the grenade)."
sources:
  - work: graham-utility-theory
    page: "Section 9.7"
    quote: "One solution is to add a weight to any action that you are already currently engaged in. This will cause the AI to tend to remain committed until something truly better comes along."
  - work: graham-utility-theory
    page: "Section 9.7"
    quote: "Another solution is to stall making another decision—either for a period of time or until such time as the current action is finished."
---
