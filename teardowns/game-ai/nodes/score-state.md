---
term: "Playing from ahead or behind"
aka: [extreme advantage or disadvantage, protecting a lead, comeback play, losing position, when to resign]
kind: process
plain: "How the AI changes its aims when it is clearly winning or clearly losing."
does: "Stops an AI from throwing away a lead, and from making hopeless moves when it is behind."
ask: "Does this position call for safety, patience or risk, and is it time to stop?"
cues: ["A team in the lead stops attacking and guards what it holds", "A losing side makes strange moves that are easy to answer", "A computer player resigns once it has no army and no workers"]
trouble: "The AI plays carelessly when the win looks certain, or makes moves that are trivially refuted when it is losing."
at: [0.35, -0.2, 0.03]
links:
  - {to: goal-selection, rel: see also}
  - {to: evaluation-function, rel: see also}
  - {to: retreat, rel: see also}
  - {to: pattern-catch-up, rel: see also}
variants:
  - label: "Response"
    items:
      - id: state-protect
        name: "Protect the lead"
        plain: "Defend what you hold and avoid unclear fights. Choose it when you win if nothing changes. The score alone does not say so: in its Capture and Hold mode, Killzone 3 asks for a lead and for two of the three areas before it only defends."
        sources:
          - work: straatman-killzone-3-bots
            page: "Section 29.6.1, p. 387"
            quote: "if a faction is ahead in score and owns two of the three areas, it can decide to only generate defend objectives for the areas it has already captured."
          - work: baudis-dynamic-komi
            page: "Section 2, p. 3"
            quote: "a strong human in position of large advantage will seek to solidify their position, defend the last remaining openings for attack and avoid complex sequences with unclear result"
            flag: "The page cited is a 2011 draft. A later version appeared in ICGA Journal 34(3)."
      - id: state-press
        name: "Press for what you need"
        plain: "Go for the objective that would change the result. Choose it when you lose if nothing changes, for example when the clock favours the other side. In Killzone 3's Capture and Hold mode, the commander starts with orders to capture all three areas. It may drop to defence alone once it is ahead and holds two of them."
        sources:
          - work: straatman-killzone-3-bots
            page: "Section 29.6.1, p. 387"
            quote: "the class for the Capture and Hold mode needs objectives for attacking or defending the three conquerable areas. Initial objectives will be created to capture all three areas, but if a faction is ahead in score and owns two of the three areas, it can decide to only generate defend objectives"
            flag: "The source describes Killzone 3's rule. The general condition is this map's inference."
      - id: state-wait
        name: "Wait for mistakes"
        plain: "Play patiently and catch up bit by bit. Strong Go players do this when they give a large handicap. Choose it when you are far behind an opponent weaker than you are."
        sources:
          - work: baudis-dynamic-komi
            page: "Section 2, p. 3"
            quote: "if a strong human player is faced with extreme disadvantage in a handicap game, they tend to play patiently and wait for opponent mistakes to catch up gradually"
            flag: "The page cited is a 2011 draft. A later version appeared in ICGA Journal 34(3)."
      - id: state-complicate
        name: "Complicate"
        plain: "Set up positions that are hard to read. Choose it when you are behind an equal opponent. A search that only maximises its chance to win does this badly: its trick is often a move that its own simulations misjudge."
        sources:
          - work: baudis-dynamic-komi
            page: "Section 2, p. 3"
            quote: "in even games, they usually try to set up difficult-to-read complications."
            flag: "The page cited is a 2011 draft. A later version appeared in ICGA Journal 34(3)."
          - work: baudis-dynamic-komi
            page: "Section 2, p. 3"
            quote: "in reality it tends to be rather the move the random simulations mis-evaluate the most, ending up making trivially refutable moves."
            flag: "The page cited is a 2011 draft. A later version appeared in ICGA Journal 34(3)."
      - id: state-change-plan
        name: "Change the plan"
        plain: "Switch strategy when nothing has happened for a while. Quake III's team leader may switch between passive and aggressive orders after four minutes in which nobody took a flag. The test never reads the score, so a side that is ahead may switch too."
        sources:
          - work: id-software-quake-iii-arena-source
            page: "ai_team.c, BotTeamAI"
            url: "https://raw.githubusercontent.com/id-Software/Quake-III-Arena/master/code/game/ai_team.c"
            quote: "if (bs->lastflagcapture_time < FloatTime() - 240) { bs->lastflagcapture_time = FloatTime(); //randomly change the CTF strategy if (random() < 0.4) { bs->ctfstrategy ^= CTFS_AGRESSIVE;"
          - work: id-software-quake-iii-arena-source
            page: "ai_cmd.c, BotMatch_CTF"
            url: "https://raw.githubusercontent.com/id-Software/Quake-III-Arena/master/code/game/ai_cmd.c"
            quote: "if (match->subtype & ST_GOTFLAG) { … bs->lastflagcapture_time = FloatTime();"
      - id: state-resign
        name: "Resign"
        plain: "End a game that cannot be won. The Age of Empires II guide waits five minutes, then tests for no soldiers and almost no villagers. The test is stricter at the harder levels, and it never fires while a person is an ally."
        sources:
          - work: aoe2-cpsb-guide
            page: "How to resign gracefully, p. 94"
            quote: "The following code detects resign conditions and sets goal 1 to 19 as a signal to a different group of rules to start resigning. The resign condition is difficulty-dependent."
          - work: aoe2-cpsb-guide
            page: "How to resign gracefully, p. 94"
            quote: "(game-time > 300) (soldier-count == 0) (unit-type-count villager < five-percent-pop) (nand (players-stance any-human ally) (stance-toward any-human ally) )"
          - work: aoe2-cpsb-guide
            page: "How to resign gracefully, p. 95"
            quote: "(unit-type-count villager == 0) (nand (players-stance any-human ally) (stance-toward any-human ally) ) (not (can-train villager) )"
sources:
  - work: baudis-dynamic-komi
    page: "Section 2, p. 2"
    quote: "they do not adapt well to extreme situations, i.e. when faced with extreme advantage or extreme disadvantage."
    flag: "The page cited is a 2011 draft. A later version appeared in ICGA Journal 34(3)."
  - work: baudis-dynamic-komi
    page: "Section 2, p. 3"
    quote: "carelessly engage in sequences with high danger of mistakes; it will maximize the win expectation"
    flag: "The page cited is a 2011 draft. A later version appeared in ICGA Journal 34(3)."
---
