---
term: Catch-up mechanics
aka: [rubber banding, leader penalties]
kind: knob
plain: A negative feedback rule makes it harder for the leader to extend the lead and easier for opponents to catch up.
does: Keeps trailing players in the game while the snowball runs.
ask: Does the catch-up help those behind without punishing good play?
pattern: pattern-catch-up
links:
  - {to: kingmaking, rel: see also}
variants:
  - label: "Rule"
    items:
      - id: catch-known-tech
        name: "Cheaper known technology"
        plain: "Research on a technology goes faster when rivals you have met already have it. Choose it to keep trailing empires in touch without taking anything from the leader. An empire that has met nobody gets no help."
        sources:
          - work: civfanatics-technology-research
            quote: "Multiply 0.30 by the number of KNOWN, LIVING civilizations, who have the tech."
          - work: civfanatics-technology-research
            quote: "It can be VERY important to establish contact with all the other civilizations in order to speed your beakers applied count."
            flag: "the advice on when to choose it is inferred"
      - id: catch-bash
        name: "Rivals turn on the leader"
        plain: "Weaker players attack whoever is ahead. People do it without a rule. A computer empire that does it because you are winning annoys most players: see Rival empires. It becomes a fault when attacking the leader is the normal move whatever your own position, because then nobody wants to lead."
        sources:
          - work: costikyan-davidson-tabletop
            page: "Lewis Pulsipher, The Three Player Problem, p. 12"
            quote: "Leader Bashing is simply the tendency to attack whoever is ahead. This is a necessary component of multi-sided conflict games, though generally absent from race games. It becomes a problem when the typical thing to do is to attack whoever is in the lead, regardless of one’s own position."
            copy: true
          - work: costikyan-davidson-tabletop
            page: "Lewis Pulsipher, The Three Player Problem, p. 13"
            quote: "it makes sense to try to be slightly behind the leader near the end of the game."
            copy: true
          - work: soren-johnson-old-world-the-end
            quote: "most people hate it when the AIs automatically declare war on the human as the player gets close to winning."
sources:
  - work: schreiber-game-design-concepts-feedback
    page: Feedback Loops
    quote: "If one player gets in the lead, a negative feedback loop makes it easier for the opponents to catch up (and harder for a winning player to extend their lead)."
at: [0.55, -0.045, 0.02]
---
