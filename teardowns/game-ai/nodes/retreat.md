---
term: "Retreat"
aka: [disengage, fall back, withdrawal]
kind: knob
plain: "A threshold or policy that disengages a unit or group when continuing the fight costs more than preserving the force."
does: "Preserves future options, breaks losing contact and moves the force toward safer ground or a better fight."
ask: "How much danger, loss or positional disadvantage is enough to abandon this engagement?"
cues: ["A retreat marker appears behind the group", "Units turn away while maintaining spacing or cover", "The threat gauge crosses a visible withdrawal line"]
range: "Quake III's bot loses its will to fight below 60 health, unless it holds quad damage, and it always retreats with the flag."
trouble: "The force stays until destroyed, retreats from every contact or oscillates at the boundary."
pattern: pattern-hysteresis
deeper: "Danger thresholds, morale, safe destinations, re-engagement conditions, commitment and hysteresis."
sources:
  - work: orkin-three-states-and-a-plan
    page: "Simple Squad Behaviors, p. 14"
    quote: "If the player throws a grenade, and invalidates the new cover position, the A.I. may re-evaluate his goals and decide it’s a higher priority to flee than to follow orders. In this case, the A.I. flees and ends up somewhere unexpected, so the squad behavior fails."
  - work: jack-tactical-position-selection
    page: "Section 26.5.2, p. 11"
    quote: "We can, of course, retreat from a goal in the same way by using a negative weight or requiring a negative directness."
  - work: id-software-quake-iii-arena-source
    page: "ai_dmq3.c, BotAggression"
    url: "https://raw.githubusercontent.com/id-Software/Quake-III-Arena/master/code/game/ai_dmq3.c"
    quote: "//if the bot is very low on health if (bs->inventory[INVENTORY_HEALTH] < 60) return 0;"
  - work: id-software-quake-iii-arena-source
    page: "ai_dmq3.c, BotWantsToRetreat"
    url: "https://raw.githubusercontent.com/id-Software/Quake-III-Arena/master/code/game/ai_dmq3.c"
    quote: "//always retreat when carrying a CTF flag"
at: [0.42, -0.18, 0.03]
---
