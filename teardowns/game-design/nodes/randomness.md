---
term: Randomness
aka: [luck, chance, dice and cards, RNG]
kind: knob
plain: "Randomness puts chance into a game through dice, shuffled cards, generated maps or percentage rolls."
does: "Makes each play different, so players must adapt to what they are given. It also narrows the gap between beginners and experts."
ask: "Does chance act before the player decides or after, and how long do they have to respond to bad luck?"
cues:
  - Dice, a shuffled deck or a hit percentage on screen
  - A map or a row of cards that differs every game
range: "From no chance at all, as in chess, to nothing but chance, as in snakes and ladders. More chance does not always mean less skill: each hand of poker is highly random, yet we still think of it as a game of skill. Early luck feels fairer than late luck."
trouble: "A player makes the best choice, loses to one roll and feels cheated. Or there is so much noise that nobody can tell what worked."
links:
  - {to: choice-risk-stakes, rel: controls}
  - {to: choice-visibility, rel: see also}
  - {to: failure-penalty, rel: see also}
variants:
  - label: Where chance falls
    items:
      - id: chance-before-choice
        name: Before the choice (input randomness)
        plain: "Chance sets the problem and the player answers it: a generated map, a dealt hand, a row of face-up cards. Choose it when players should win or lose on their answer. If the new fact arrives too late to plan around, it works like a roll after the choice."
        why: "The player learns the result before deciding. A die thrown at the start of a turn counts too."
        sources:
          - work: keith-burgun-randomness-and-game-design
            quote: this type of randomness informs the player before he makes his decision.
          - work: soren-johnson-playing-the-odds
            page: Where Luck Fails
            quote: an initial random distribution of cards that establishes the game’s ‘terrain’ followed by a luck-free series of tricks which determines the winners and losers.
          - work: keith-burgun-randomness-and-game-design
            quote: Input randomness, when put up close enough to the player so that he can't plan around it, is basically output randomness.
      - id: chance-after-choice
        name: After the choice (output randomness)
        plain: "The player commits, then a roll decides what happens: a chance to hit, a dice battle. Choose it when coping with things going wrong is part of the game. It can slow turns down, and a player can choose well and still lose."
        sources:
          - work: keith-burgun-randomness-and-game-design
            quote: Output randomness is noise injected between the player's decision and the outcome.
          - work: soren-johnson-playing-the-odds
            page: Where Luck Fails
            quote: Often, handling contingencies are a core part of the game design, but game speed is an important factor too, so designers should be sure that the trade-off is worthwhile.
          - work: keith-burgun-randomness-and-game-design
            quote: You may have played perfectly, and still lost.
            flag: Burgun argues that strategy games should never use it; other designers disagree
  - label: How it is drawn
    items:
      - id: draw-independent
        name: Separate rolls
        plain: "Each roll ignores the ones before it, as with dice. It is the simple default, because nothing has to be tracked. Long streaks still happen, and they make players doubt the numbers."
        sources:
          - work: ian-schreiber-level-4-probability-and-randomness
            quote: Each die roll is what we call independent, meaning that previous rolls do not influence later rolls.
          - work: ian-schreiber-level-5-probability-and-randomness
            quote: Long streaks make people nervous and make them question whether the numbers are actually random.
      - id: draw-without-replacement
        name: A deck that runs down (shuffle bag)
        plain: "Each result is taken out until the deck or bag is empty, so the totals come out even. Choose it when knowing what is left should be a skill, or when dice feel too streaky. Modern Tetris games deal their seven pieces this way. The last draws can be worked out in advance, which spoils it where every draw should surprise."
        sources:
          - work: ian-schreiber-level-4-probability-and-randomness
            quote: Each card that you remove changes the probability of the next card in the deck.
          - work: soren-johnson-playing-the-odds
            page: Showing the Odds
            quote: These games are won by players who understand the proper ratio of rares to commons, knowing that each card will be drawn exactly once each time through the deck. This concept can be extended to other games of chance by providing, for example, a virtual “deck of dice” that ensures the distribution of die rolls is exactly even.
          - work: tetris-wiki-random-generator
            quote: The Random Generator generates a sequence of all seven tetrominoes (I, J, L, O, S, T, Z) in a random order, as if the pieces were drawn from a bag.
      - id: draw-adjusted
        name: Odds that bend after failure (pity timer)
        plain: "Each failure raises the chance of success next time, so long losing streaks become rare. A streak is certain to end only if the chance climbs to 100%. Choose it when a long run of bad luck would spoil the game. Some designers object, because it teaches players a false idea of chance."
        sources:
          - work: ian-schreiber-level-5-probability-and-randomness
            quote: If the player gets a failure, we can make the next failure less likely, cumulatively; this makes long streaks of losses unlikely, and super-long streaks impossible.
            flag: the 100% condition is our arithmetic
          - work: ian-schreiber-level-5-probability-and-randomness
            page: A Question of Professional Ethics
            quote: If we bend the rules of probability in our games to reinforce players’ flawed understanding of how probability works, are we not doing a disservice to our players?
          - work: wikipedia-gacha-game
            quote: Soft pity increases the base drop rate incrementally after a player reaches a designated pull threshold without receiving a high-rarity item.
            flag: soft pity starts only after a set number of failures
sources:
  - work: soren-johnson-playing-the-odds
    quote: One of the most powerful tools a designer can use when developing games is probability, using random chance to determine the outcome of player actions or to build the environment in which play occurs.
  - work: soren-johnson-playing-the-odds
    page: Leveling the Field
    quote: luck makes a game more accessible because it shrinks the gap – whether in perception or in reality – between experts and novices.
  - work: pc-gamer-slay-the-spire-designer-interview
    quote: the randomisation pushes you into new directions with your deck, you're forced to adapt to what you're given.
  - work: ian-schreiber-level-5-probability-and-randomness
    page: "But First… Luck Versus Skill"
    quote: all games fall along some kind of continuum between two extremes of “100% skill-based” (like Chess or Go) and “100% luck-based” (like Chutes & Ladders or Candyland)
  - work: ian-schreiber-level-5-probability-and-randomness
    page: "But First… Luck Versus Skill"
    quote: Meanwhile, each hand of Poker is highly random, but we still think of it as a game where skill dominates.
  - work: soren-johnson-playing-the-odds
    page: Where Luck Fails
    quote: Unlucky rolls feel the fairest the longer players are given to react to them before the game’s end. Thus, the earlier luck plays a role, the better for the perception of game balance.
  - work: soren-johnson-playing-the-odds
    page: Where Luck Fails
    quote: when randomness becomes just noise, the luck simply detracts from the player’s understanding of the game.
deeper: The next level would hold probability arithmetic, the spread of a single roll against the sum of many, and checking odds by simulation.
---
