---
term: "Attack slots"
aka: [attack tokens, attack tickets, kung-fu circle, battle circle, grid capacity]
kind: knob
plain: "A limit on how many enemies may attack the same player at once. The others wait their turn at a distance."
does: "Keeps a crowd of enemies beatable and shows the player which of them is about to strike."
ask: "How many attackers can this player handle at once, and does a heavy attacker count the same as a light one?"
cues: ["Enemies ring the player while one or two strike", "An attacker gives up its place after a blow and another steps in", "Waiting enemies stand further out"]
range: "One attacker at a time, a few, or a budget of weights that grows with the difficulty level."
trouble: "A beginner is overwhelmed by simultaneous attacks, or a fast fight drags because only one enemy may attack."
at: [0.27, 0.05, 0.03]
links:
  - {to: squad-coordination, rel: see also}
  - {to: difficulty-levels, rel: see also}
variants:
  - label: "Limit"
    items:
      - id: slots-one
        name: "One at a time"
        plain: "One enemy attacks while the rest wait, as in a martial arts film. Choose it where the player should focus on a single opponent. It can be too strict for fast combat."
        sources:
          - work: dawe-kung-fu-circle
            page: "Section 28.2, p. 370"
            quote: "This is a simple algorithm to write and employ, and can make sense in games where focusing on a single opponent is desirable. However, this restriction may be too strict for a game with quick-flowing combat."
      - id: slots-weighted
        name: "Weighted capacity"
        plain: "Give each creature and each attack a weight, and admit them while the total fits the player's capacity. Choose it when enemies differ in strength: a plain count treats a troll like a soldier."
        sources:
          - work: dawe-kung-fu-circle
            page: "Section 28.2, p. 370"
            quote: "A naïve approach might be to simply allow two or three enemies to attack simultaneously, but this will not account for different enemy types or the relative strength of their attacks."
          - work: dawe-kung-fu-circle
            page: "Section 28.3, p. 370"
            quote: "For our example, we’ll say that the soldier’s grid weight is 4 and the player’s grid capacity is 12."
      - id: slots-by-range
        name: "Separate pools"
        plain: "Count ranged and melee attackers apart. Choose it when the player should face a fixed number of both at the same time."
        sources:
          - work: cooper-simultaneous-enemy-attacks
            page: "attack-ticketed games"
            quote: "Sometimes ranged attackers and melee attackers don’t use tickets in the same reservation slots, allowing a fixed number of both to harry the player simultaneously."
      - id: slots-none
        name: "No shared limit"
        plain: "Each enemy decides for itself when to attack. Choose it when the placement of enemies, or the player's power to move them, already limits the attacks. A horde that does get round the player is held back only by each enemy's own rules, such as its cooldown between attacks."
        sources:
          - work: cooper-simultaneous-enemy-attacks
            page: "free-attacker games"
            quote: "These games manage concurrency through encounter and level design."
          - work: cooper-simultaneous-enemy-attacks
            page: "free-attacker games"
            quote: "Every enemy has its own individual rules for when and why they would attack the player, usually boiling down to proximity and cooldowns between attacks."
          - work: cooper-simultaneous-enemy-attacks
            page: "free-attacker games"
            quote: "If there is a horde of enemies around the player, all of them will make decisions as to whether to attack independently from one another."
sources:
  - work: dawe-kung-fu-circle
    page: "Section 28.1, p. 369"
    quote: "inexperienced players may become overwhelmed by the sheer number of enemies attacking simultaneously, and so these games typically restrict opponents to attacking one at a time."
  - work: dawe-kung-fu-circle
    page: "Section 28.3.1, p. 372"
    quote: "will stand outside the approach circle, awaiting their chance to step in. This helps the player to determine which creatures are immediate melee threats."
  - work: dawe-kung-fu-circle
    page: "Section 28.5, p. 373"
    quote: "As the player increased the difficulty in Reckoning, we scaled up the grid and attack capacities accordingly."
---
