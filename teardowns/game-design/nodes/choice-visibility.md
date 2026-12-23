---
term: Information visibility
aka: ["shown, hinted or hidden", telegraphing, enemy intent, showing the odds]
kind: knob
plain: Visibility rules determine which relevant facts are public, privately known, hinted at or hidden. A deterministic game can still have uncertainty because the opponent's state or intentions are unknown.
does: Sets what kind of inference, scouting or bluffing the choice requires.
ask: Which fact am I hiding, and what playable way does the player have to reduce that uncertainty?
cues:
  - Current ammunition or legal moves shown directly
  - Footsteps hinting at an unseen enemy
  - An opponent's intended action withheld
range: Choose visibility per fact, not one visibility setting for the whole game.
trouble: A computer adaptation silently hides rules players could inspect on the tabletop, or an exact preview destroys the intended deduction.
links:
  - {to: rendered-state, rel: see also}
  - {to: planning-information, rel: see also}
variants:
  - label: Visibility policy
    items:
      - id: choice-visible-fact
        name: Explicit
        plain: "Show the fact directly, such as ammunition, legal moves or the odds of a hit. Choose it when a loss should feel like the player's own fault, or when people judge the fact badly on their own. A map full of markers can confuse a new player, so show who is doing what. Slay the Spire began with hidden enemy moves and changed to showing them, because hiding them sat badly with losing the whole run."
        sources:
          - work: daniel-cook-building-tight-game-systems-of-cause
            page: "Hidden information: visible sequences and Triple Town movement opportunities"
            quote: A clear signal of effect that is related to the cause.
          - work: wikipedia-slay-the-spire
            quote: Originally, enemies did not show their next intended action as is common to most turn-based role-playing video games, but this design did not mesh well with the roguelike nature of permadeath.
            flag: one game's experience
          - work: game-developer-road-to-the-igf-into-the-breach
            quote: We wanted to make something where every death felt like your own fault. This lead us to use of telegraphed enemy attacks as a core mechanic.
          - work: game-developer-into-the-breach-ui-design
            quote: You could just see all these damage indicators all over the map … it was very clear, as soon as we handed it to someone else, that we needed to make it very clear who was doing what
          - work: soren-johnson-playing-the-odds
            page: Showing the Odds
            quote: Because humans have such a hard time estimating probability accurately, helping them make a smart decision can improve the experience immensely.
      - id: choice-clued-fact
        name: Clued
        plain: "Give indirect evidence, such as footsteps suggesting an unseen enemy's position. Choose it when working the fact out is the fun."
        sources:
          - work: daniel-cook-building-tight-game-systems-of-cause
            page: Hidden information
            quote: A game like Mastermind is entirely about a hidden code that must be carefully deciphered via indirect clues.
          - work: daniel-cook-building-tight-game-systems-of-cause
            page: "Strength of Feedback: multiplayer FPS footsteps"
            quote: Expert players gain immense satisfaction from being able to predict the location of their opponent by combining knowledge of the levels with tiny hints of where they might be.
      - id: choice-hidden-fact
        name: Concealed
        plain: "Withhold a fact such as an opponent's intended action; let prediction, discovery or bluffing matter. Choose it when guessing or discovering is part of the play. A rule that players must know is the wrong thing to hide."
        sources:
          - work: daniel-cook-building-tight-game-systems-of-cause
            page: Hidden information; Social Complexity
            quote: Hidden information or off screen information.
          - work: daniel-cook-building-tight-game-systems-of-cause
            page: Hidden information
            quote: in computers the rules are often simulated in the background, turning a previously comprehensible system into mysterious gibberish.
sources:
  - work: daniel-cook-building-tight-game-systems-of-cause
    page: Hidden information; Social Complexity
    quote: Visible sequences that are readily apparent.
deeper: Perfect versus imperfect information, asymmetric knowledge, stale observations and the cost of scouting.
---
