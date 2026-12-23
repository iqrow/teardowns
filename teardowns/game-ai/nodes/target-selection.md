---
term: "Target selection"
aka: [targeting, threat prioritisation, focus fire]
kind: process
plain: "The process of choosing which enemy, point or objective a unit should affect next."
does: "Concentrates limited attacks where their timing, safety and expected value support the current tactical goal."
ask: "Which target changes the fight most, and what rule makes that choice stable enough for the group to coordinate?"
cues: ["A target marker moves between visible enemies", "Several units converge on one marked target", "The marker changes when threat, distance or vulnerability changes"]
trouble: "Units split damage, chase a low-value target or select a target that cannot be reached before the fight changes."
deeper: "Candidate sets, reachability, value, threat, focus-fire coordination, tie-breaking and target memory."
variants:
  - label: "Rule"
    items:
      - id: target-closest
        name: "Closest"
        plain: "Choose the nearest valid enemy when distance and immediate contact are the main concern. It is simple, and it wastes shots when another target would fall or matter sooner."
        why: "The shared feature is a distance-first rule, not a particular unit type or map."
        sources:
          - work: jack-tactical-position-selection
            page: "Section 26.5.2, p. 10"
            quote: "An obvious basis for our query would be a weight based on inverse distance to the goal."
          - work: churchill-rts-combat-search
            page: "Section 3.1"
            quote: "Using the Attack-Closest strategy units will attack the closest opponent unit within weapon’s range if it can currently fire."
            flag: "The source defines the rule. Its weakness is this map's reading of why the paper tests smarter rules."
      - id: target-weakest
        name: "Weakest"
        plain: "Choose the vulnerable enemy whose removal can be secured quickly. Lowest health is a common reading of “weak”. When every unit picks the same victim, some shots are spent on a target that is already dead."
        why: "The shared feature is prioritisation by vulnerability, not by the target's visual identity."
        sources:
          - work: robertson-watson-rts-review
            page: "Section 1.1, p. 2"
            quote: "individual units can be controlled to attack a weak enemy unit or avoid an incoming attack."
          - work: churchill-rts-combat-search
            page: "Section 3.1"
            quote: "units attack an opponent unit with the lowest hp within range when able."
          - work: churchill-rts-combat-search
            page: "Section 5"
            quote: "units will not attack an enemy unit which has been assigned lethal damage this round."
      - id: target-threat
        name: "Threat"
        plain: "Choose the enemy whose current or projected danger to the force is greatest. Divide danger by the health left and the score also says how soon the danger can be removed. In a simplified combat model, that rule is the best possible for one unit against several."
        why: "The shared feature is danger-first selection, whether danger comes from range, damage or a special ability."
        sources:
          - work: mark-modular-influence-maps
            page: "Section 30.1, p. 2"
            quote: "Determining the relative threat that an agent was under at a given moment"
          - work: churchill-rts-combat-search
            page: "Section 5"
            quote: "units attack an opponent unit u with the highest dpf( u ) / hp( u ) value within range when able. This choice leads to optimal play in 1 vs. n scenarios"
      - id: target-focus
        name: "Focus"
        plain: "Choose a shared target so several units combine their damage or control. It needs shared information: each unit must know who is already being shot, or the group fires more than it takes to kill."
        why: "The shared feature is deliberate concentration of multiple agents, not merely choosing the nearest enemy."
        sources:
          - work: mark-modular-influence-maps
            page: "Section 30.7.2, p. 15"
            quote: "By finding the highest point on the working map, we know that it is the center of concentration of the forces of the faction we are checking."
          - work: churchill-rts-combat-search
            page: "Section 5"
            quote: "NOK-AV is the only script in our set that exhibits true collaborative behaviour by sharing information about unit targeting."
      - id: target-objective
        name: "Objective holder"
        plain: "Choose the enemy who holds what the match is about, such as the flag. A Quake III bot leaves its current enemy for a nearer one, or for a farther one only if that one carries a flag. Once it fights a flag carrier it stays on him."
        sources:
          - work: id-software-quake-iii-arena-source
            page: "ai_dmq3.c, BotFindEnemy"
            url: "https://raw.githubusercontent.com/id-Software/Quake-III-Arena/master/code/game/ai_dmq3.c"
            quote: "BotEntityInfo(curenemy, &curenemyinfo); if (EntityCarriesFlag(&curenemyinfo)) return qfalse;"
          - work: id-software-quake-iii-arena-source
            page: "ai_dmq3.c, BotFindEnemy"
            url: "https://raw.githubusercontent.com/id-Software/Quake-III-Arena/master/code/game/ai_dmq3.c"
            quote: "//if this entity is not carrying a flag if (!EntityCarriesFlag(&entinfo)) { //if this enemy is further away than the current one if (curenemy >= 0 && squaredist > cursquaredist) continue;"
sources:
  - work: jack-tactical-position-selection
    page: "Section 26.4.8, p. 10"
    quote: "Regarding results as objects in the world, rather than just points, allows us to consider reusing the architecture for a host of other AI and gameplay applications: from choosing which of our squad mates to signal for assistance, to prioritizing between opponents in target selection, to finding nearby objects to interact with."
at: [0.36, 0.31, 0.03]
---
