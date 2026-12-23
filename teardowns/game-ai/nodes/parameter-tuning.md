---
term: Parameter tuning
aka: [calibration, balance pass, weight fitting]
kind: process
plain: "Changing thresholds, weights, curves, delays and budgets against evidence until the AI's behaviour meets its target."
does: "Turns a working architecture into a consistent opponent whose choices stay within the intended challenge and style."
ask: "Which parameter explains the observed failure, and what test protects the other behaviours when it changes?"
cues: ["A parameter table with before and after values", "A curve or weight editor beside a match result", "A/B runs comparing one controlled change", "A holdout report for seeds, maps or positions absent from the tuning set"]
trouble: "Many coupled values change at once, a local fix creates a new exploit, or tuning targets only the easiest metric; a change wins on the cases used to choose it and fails on held-out seeds, maps or positions."
at: [0.0, -0.34, 0.08]
variants:
  - label: "Method"
    items:
      - id: tune-hand
        name: "By hand"
        plain: "A designer changes values and watches the result. Choose it when the target is a feeling, which is hard to write down as a formula. It needs a great deal of testing."
        sources:
          - work: dill-what-is-game-ai
            page: "p. 5"
            quote: "How do you write a heuristic function to maximize “fun” or “excitement” or “cool attitude?”"
          - work: van-waveren-quake-iii-arena-bot
            page: "Section 8.2, p. 51"
            quote: "Getting all the values of the characteristics right, and in balance can be a time consuming task, which requires lots of testing."
      - id: tune-evolve
        name: "Evolution in bot matches"
        plain: "Let bots with different values fight, rank them, mix the best and change the result a little. Choose it when matches run faster than real time and the ranking measures what you want. Values drift towards whatever you rank by, so ranking by wins breeds winners."
        sources:
          - work: van-waveren-quake-iii-arena-bot
            page: "Section 9.4, p. 56"
            quote: "Repeating the whole process many times would be quite time consuming if it were not possible to scale the time in Quake III Arena."
          - work: van-waveren-quake-iii-arena-bot
            page: "Section 9.4, p. 56"
            quote: "the fuzzy relations of the bots will tend to have specific properties and characteristics based on the rankings, which were used for the genetic selection."
      - id: tune-learn
        name: "Learning from match results"
        plain: "Use the outcomes of bot matches to change which strategy the AI tries first. Choose it when you have several workable strategies and cannot tell which is best. Keep designers able to overrule it, because learning takes control out of their hands."
        sources:
          - work: straatman-killzone-3-bots
            page: "Section 29.8, p. 389"
            quote: "However, deciding between strategies is harder. We have used reinforcement learning to adapt branch ordering and preconditions in the commanders’ HTN domain based on the outcomes of bot versus bot games."
            flag: "Described under future work, not as part of the shipped game."
          - work: dill-what-is-game-ai
            page: "p. 5"
            quote: "If we relinquish that control to a machine learning algorithm, it becomes much more difficult to ensure that we get the results we want."
sources:
  - work: graham-utility-theory
    page: "Section 9.5"
    quote: "The key to utility theory is to understand the relationship between the input and the output, and being able to describe that resulting curve."
  - work: dawe-behavior-selection-algorithms
    page: "Section 4.5, Utility Systems"
    quote: "The trick is to juggle all the models to encourage the most reasonable behaviors to shine when it is most appropriate."
  - work: hastie-tibshirani-friedman-elements-statistical-learning
    page: "Section 7.1, p. 222"
    copy: true
    quote: "Ideally, the test set should be kept in a “vault,” and be brought out only at the end of the data analysis. Suppose instead that we use the test-set repeatedly, choosing the model with smallest test-set error. Then the test set error of the final chosen model will underestimate the true test error, sometimes substantially."
---
