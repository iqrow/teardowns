---
term: Try-fail cycle
aka: ["yes-but, no-and", complications]
kind: loop
plain: "The character tries to solve a problem, and the result creates the next one. Mary Robinette Kowal sorts the results into four, from “yes, but” to “no, but”."
does: "Drives the middle of the book: each failure raises the stakes for the next try."
ask: How does this failure make things worse?
cues:
  - "A try that ends in failure"
  - "The failure creates the next problem"
  - "Each attempt raises the stakes"
trouble: "Each problem is solved cleanly, so the middle sags. Or things still get worse in the last quarter, and the end drags."
at: [0.2375, 0.15, 0.012]
pattern: pattern-boosting-engine
loop:
  type: reinforcing
  through: [scene-goal, scene-conflict, scene-disaster, stakes]
variants:
  - label: "Outcome of a try"
    items:
      - id: try-yes-but
        name: "Yes, but"
        plain: "A step towards the goal, then a reversal. Kowal switches away from it about three quarters of the way through."
        sources:
          - work: writing-excuses-the-soggy-middle
            page: "transcript, Mary Robinette"
            quote: "Yes, that means a step towards the goal, but means a reversal."
          - work: writing-excuses-the-soggy-middle
            page: "key points"
            quote: "At the three-quarter mark, change yes-but, no-and to yes-and, no-but."
      - id: try-no-and
        name: "No, and"
        plain: "A step away from the goal, and it gets worse. Kowal switches away from it about three quarters of the way through, unless the story is heading for an unhappy ending."
        sources:
          - work: writing-excuses-the-soggy-middle
            page: "transcript, Mary Robinette"
            quote: "No means that you took a step away from the goal. And is a continuation."
          - work: writing-excuses-the-soggy-middle
            page: "transcript, Mary Robinette"
            quote: "if I’m heading towards an unhappy ending, where I can start like really doubling down on those failure points"
      - id: try-yes-and
        name: "Yes, and"
        plain: "A success that brings a bonus. Choose it in the last quarter of a story with a happy ending."
        sources:
          - work: writing-excuses-the-soggy-middle
            page: "transcript, Mary Robinette"
            quote: "yes-and. So that it’s a continuation in the direction that they’re going. It’s like they get some success, and they get a bonus action."
          - work: writing-excuses-the-soggy-middle
            page: "transcript, Mary Robinette"
            quote: "So I start to look for places where I can give them little bits of success if I’m heading towards a happy ending"
      - id: try-no-but
        name: "No, but"
        plain: "A failure that still gives something useful. Choose it in the last quarter, when the story has to start closing."
        sources:
          - work: writing-excuses-the-soggy-middle
            page: "transcript, Mary Robinette"
            quote: "Or, I’ll give them a no, they move away from that, but they get a bonus action."
          - work: writing-excuses-the-soggy-middle
            page: "key points"
            quote: "At the three-quarter mark, change yes-but, no-and to yes-and, no-but."
sources:
  - {work: mary-robinette-kowal-et-al-middles-and-conflicts, page: transcript, quote: "Try-fail cycles start when the character tries something to solve a problem, and fails"}
  - work: writing-excuses-the-soggy-middle
    page: "key points"
    quote: "At the three-quarter mark, change yes-but, no-and to yes-and, no-but."
---
