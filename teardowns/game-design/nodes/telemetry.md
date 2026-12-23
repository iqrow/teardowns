---
term: Play data (telemetry)
aka: [analytics, game metrics, tracking what players do]
kind: measure
plain: "A log the game keeps of what players did: what they picked, where they died, who won."
does: "Tests a belief about balance or difficulty against many plays, where a designer's own play and a few complaints would mislead. The numbers do not say how the game feels."
ask: "What do I want to know that I could not find out by playing the game myself?"
cues:
  - Counts, rates and maps drawn from many plays
  - A question the numbers were gathered to answer
range: "Slay the Spire logged every choice from an early prototype. The team began with three graphs and later had at least 90."
trouble: "An average looks healthy and hides the players at the extremes. Or a number moves and nobody can say why."
at: [0.48, -0.24, 0.12]
links:
  - {to: playtest, rel: see also}
  - {to: choice-dominance-check, rel: see also}
  - {to: difficulty, rel: see also}
variants:
  - label: Reading
    items:
      - id: reading-pick-rate
        name: Pick rate
        plain: "How often players take an option when it is offered. Look here for options nobody wants: an unused card is hardly in the game. It does not say whether the ones they take help them win."
        sources:
          - work: game-developer-how-slay-the-spires-devs-use-data
            quote: how often a player picks a card when given the choice (too low and it’s “basically not a card in our game at that point”)
      - id: reading-winning-share
        name: Share of winning decks
        plain: "How often an option turns up in winning play. Look here for options that are too strong. Read it beside the pick rate, because an option everyone takes turns up in most wins. A win rate asks the reverse: how often play with the option wins. Both can mislead when something else is behind the wins, such as who picks it."
        sources:
          - work: game-developer-how-slay-the-spires-devs-use-data
            quote: how often a card appears in a winning deck (too high and you know that card is overpowered)
            flag: the comparison with the pick rate is an inference
          - work: pc-gamer-slay-the-spire-designer-interview
            quote: there's a lot of things that are maybe conflated with something else, and so you're being driven to a misleading conclusion
      - id: reading-death-map
        name: Death map
        plain: "Every death drawn on the level, so the bad spots glow. Look here when one stretch may be too hard. Busy places collect more deaths, so compare them with the number of visits. The map leaves out why players die, so watch someone play that spot."
        sources:
          - work: mike-ambinder-valves-approach-to-playtesting
            page: p. 32
            quote: Heatmap of Death Concentrations
            flag: comparing deaths with visits is standard practice, not on the slide
          - work: ian-schreiber-level-7-advancement-progression-and
            quote: looking at how often players die or are otherwise set back, where these failures happen, how long it takes players to get through a level
          - work: mike-ambinder-valves-approach-to-playtesting
            page: p. 35
            quote: Miss nuance (lacking context)
sources:
  - work: game-developer-how-slay-the-spires-devs-use-data
    quote: the team created a metric server to track every decision a player made
  - work: game-developer-how-slay-the-spires-devs-use-data
    quote: to have a specific question in mind when looking at the data that you couldn’t answer just by playing the game.
  - work: game-developer-how-slay-the-spires-devs-use-data
    quote: The first time we made our metrics, we had three graphs; now we have at least 90.
  - work: game-developer-how-slay-the-spires-devs-use-data
    quote: The numbers are really useful but they’re not telling us how things feel
  - work: mike-ambinder-valves-approach-to-playtesting
    page: p. 35
    quote: Averages hide extreme examples … Miss nuance (lacking context)
deeper: The next level would hold which events to log, sample size, splitting players by skill, and consent to being tracked.
---
