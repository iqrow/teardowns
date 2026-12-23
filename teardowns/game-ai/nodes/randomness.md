---
term: Randomness
aka: [nondeterminism, weighted choice, stochastic selection]
kind: knob
plain: "A controlled chance of choosing among several reasonable options instead of always taking the same top choice."
does: "Adds variety and makes behaviour harder to exploit without granting the AI permission to choose nonsense."
ask: "Where may chance enter, and what stops a low-scoring or unsafe action from winning?"
cues: ["Two good options chosen in different runs", "A weighted-choice trace showing the candidate set", "The same situation producing varied but plausible actions"]
range: "Deterministic top choice, weighted choice among the best few options, or stochastic search with a bounded random seed."
trouble: "The opponent repeats a solved script, or randomness selects an action that the player can see is wrong."
at: [-0.68, 0.3, 0.08]
links:
  - {to: mixed-strategy, rel: see also}
variants:
  - label: "Selection"
    items:
      - id: pick-best
        name: "Always the best"
        plain: "Take the highest score. Choose it where strength is the point, as in chess. A character that does this can look robotic, because the same situation is likely to bring the same act."
        sources:
          - work: graham-utility-theory
            page: "Section 9.6"
            quote: "A chess AI should definitely choose the highest scoring move."
          - work: graham-utility-theory
            page: "Section 9.6"
            quote: "choosing the absolute best action can feel very robotic due to the likelihood that the action will always be selected in that situation."
      - id: pick-weighted
        name: "Weighted by score"
        plain: "Give every option a chance in proportion to its score. Use it only when every option on the list is acceptable. With weak options on the list, the AI sooner or later picks one."
        sources:
          - work: graham-utility-theory
            page: "Section 9.6"
            quote: "Your AI agents will behave reasonably well most of the time, but every now and then, they’ll choose something utterly stupid."
      - id: pick-top
        name: "One of the best few"
        plain: "Drop all but the top scores, then pick among those by weight. Choose it for characters that should vary and still look sensible."
        sources:
          - work: graham-utility-theory
            page: "Section 9.6"
            quote: "This can either be a tuned value, such as choosing from among the top five scoring actions, or it can be percentile based where you take the highest score and also consider things that scored within, say, 10% of it."
      - id: pick-no-repeat
        name: "Without repeats"
        plain: "Throw away a result that would look wrong after the last ones, such as the same line again, and draw once more. Filter too hard and the result stops being random."
        sources:
          - work: isla-halo-2-ai
            page: "one-off"
            quote: "pick in a random or prioritized way but never repeat the same choice."
          - work: rabin-game-ai-pro
            page: "ch. 3, §3.3.2"
            url: "https://www.gameaipro.com/GameAIPro/GameAIPro_Chapter03_Advanced_Randomness_Techniques_for_Game_AI.pdf"
            quote: "if the elimination of numbers is too overzealous, it can hurt the integrity of the randomness"
sources:
  - work: graham-utility-theory
    page: "Section 9.6"
    quote: "You can get the best of both worlds by taking a subset of the highest scoring actions and choosing one of those with a weighted random."
  - work: dill-what-is-game-ai
    page: "p. 6"
    quote: "we need to ensure that our random choices are all still reasonable."
  - work: rabin-game-ai-pro
    page: "ch. 3, §3.1 Introduction"
    url: "https://www.gameaipro.com/GameAIPro/GameAIPro_Chapter03_Advanced_Randomness_Techniques_for_Game_AI.pdf"
    quote: "We depend on it for variation in our games, using it to keep our gameplay fresh and our NPCs from becoming predictable"
  - work: rabin-game-ai-pro
    page: "ch. 3, §3.3.2 Randomness Doesn’t Look Random: The Fix"
    url: "https://www.gameaipro.com/GameAIPro/GameAIPro_Chapter03_Advanced_Randomness_Techniques_for_Game_AI.pdf"
    quote: "When generating a random sequence of numbers, if the next number will hurt the appearance of randomness, pretend that you never saw it and generate a new number"
  - work: rabin-game-ai-pro
    page: "ch. 3, §3.4 Perlin Noise for Game AI"
    url: "https://www.gameaipro.com/GameAIPro/GameAIPro_Chapter03_Advanced_Randomness_Techniques_for_Game_AI.pdf"
    quote: "This “smooth” nature of randomness means that we don’t get wild jumps from one random number to another, which can be a very desirable trait."
---
