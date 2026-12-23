---
term: Game feel
aka: [tight controls, responsiveness, juice, "how it handles"]
kind: concept
plain: "How it feels to control something in the game from moment to moment: how fast it answers, how it moves, and how picture and sound confirm it."
does: "Makes acting pleasant in itself, whatever the goal is. Players spend more time on this than on anything else in the game."
ask: "Is moving around enjoyable before there is anything to win?"
cues:
  - Movement that answers the press at once
  - A jump that still works just after the ledge ends
  - Dust, sound or shake when something lands
range: "Celeste lets you wall jump from 2 pixels away, about a quarter of a tile."
trouble: "Something is off by a little, and players dislike the controls without being able to say why."
at: [0.2, 0.16, 0.14]
links:
  - {to: feedback-signals, rel: see also}
  - {to: failure-penalty, rel: see also}
  - {to: difficulty, rel: see also}
variants:
  - label: Forgiveness
    items:
      - id: forgive-late-press
        name: Late press (coyote time)
        plain: "The jump still works for a short time after the avatar has run off the ledge. Choose it when players press too late and feel the game ignored them."
        sources:
          - work: maddy-thorson-celeste-and-forgiveness
            page: 1. Coyote Time
            quote: You can still jump for a short time after leaving a ledge.
      - id: forgive-early-press
        name: Early press (jump buffering)
        plain: "A jump pressed just before landing is kept and fires on touchdown. Choose it when players press too early, as they do when jumps follow one another."
        sources:
          - work: maddy-thorson-celeste-and-forgiveness
            page: 2. Jump Buffering
            quote: If you press and hold the jump button a short time before landing, you will jump on the exact frame that you land.
      - id: forgive-clipped-corner
        name: Clipped corner (corner correction)
        plain: "A jump that catches the edge of a block is moved aside so it carries on. Choose it when the timing was right and the position was a little off."
        sources:
          - work: maddy-thorson-celeste-and-forgiveness
            page: 4. Jump Corner Correction
            quote: If you bonk your head on a corner, the game tries to wiggle you to the side around it.
      - id: forgive-wide-target
        name: Wider reach
        plain: "The move works from a few pixels away. Make the reach wider for harder moves: Celeste allows more distance for its hardest wall jump than for the plain one."
        sources:
          - work: maddy-thorson-celeste-and-forgiveness
            page: 9. Even Wider Super Wall-Jump Window
            quote: this is a more precise and demanding maneuver so we let you do it from even further away
sources:
  - work: steve-swink-game-feel-the-secret-ingredient
    quote: It’s mostly subconscious, a combination of sights, sounds, and instant response to action.
  - work: steve-swink-game-feel-the-secret-ingredient
    quote: the feel of a game -- the thing the player will spend the most time experiencing
  - work: steve-swink-game-feel-the-secret-ingredient
    quote: If it’s off by just a little bit, a game’s goose is cooked.
  - work: maddy-thorson-celeste-and-forgiveness
    page: 8. Wide Wall-Jump Window
    quote: You can actually wall jump 2 pixels from a wall. (That sounds tiny but this is a 320x180-resolution game so that’s a quarter of a tile)
  - work: maddy-thorson-celeste-and-forgiveness
    quote: everything is fudged a tiny bit in the player’s favor. I think that this is a big reason why Celeste can feel kind even though it’s very difficult
deeper: "The next level would hold Swink's six parts of feel: input, response, context, polish, metaphor and rules."
---
