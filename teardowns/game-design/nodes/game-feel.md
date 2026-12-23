---
term: Game feel
aka: [tight controls, responsiveness, juice, "how it handles"]
kind: concept
plain: "How it feels to control something in the game from moment to moment: how fast it answers, how it moves, and how picture and sound confirm it."
does: "Makes acting pleasant in itself, whatever the goal is. Where the player steers a character, they spend more time on this than on anything else. Small allowances in the player's favour can make a hard game feel kind."
ask: "Is moving around enjoyable before there is anything to win?"
cues:
  - Movement that answers the press at once
  - A jump that still works just after the ledge ends
  - Dust, sound or shake when something lands
range: "From a plain on or off, as in Donkey Kong, to speed that builds up and fades, as in Super Mario Bros."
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
            flag: the source describes the technique; when to choose it is an inference
      - id: forgive-early-press
        name: Early press (jump buffering)
        plain: "A jump pressed just before landing, and held, fires on touchdown. Choose it when players press too early, as they do when jumps follow one another."
        sources:
          - work: maddy-thorson-celeste-and-forgiveness
            page: 2. Jump Buffering
            quote: If you press and hold the jump button a short time before landing, you will jump on the exact frame that you land.
            flag: that jumps in a row cause early presses is an inference
      - id: forgive-clipped-corner
        name: Clipped corner (corner correction)
        plain: "A jump that catches the edge of a block is moved aside so it carries on. Choose it when the timing was right and the position was a little off."
        sources:
          - work: maddy-thorson-celeste-and-forgiveness
            page: 4. Jump Corner Correction
            quote: If you bonk your head on a corner, the game tries to wiggle you to the side around it.
      - id: forgive-wide-target
        name: Wider reach
        plain: "The move works from a few pixels away. Make the reach wider for harder moves: Celeste allows about 5 pixels for a wall jump made while dashing upward, and 2 for the plain one."
        sources:
          - work: maddy-thorson-celeste-and-forgiveness
            page: 9. Even Wider Super Wall-Jump Window
            quote: this is a more precise and demanding maneuver so we let you do it from even further away (I think it’s 5 pixels, which is more than half a tile!)
          - work: maddy-thorson-celeste-and-forgiveness
            page: 8. Wide Wall-Jump Window
            quote: You can actually wall jump 2 pixels from a wall.
  - label: Part to tune
    items:
      - id: feel-input
        name: The controller
        plain: "What the player holds, and how it maps to the movement. Look here when the controls need explaining: a stick pushed in a circle that turns the character in a circle does not."
        sources:
          - work: steve-swink-game-feel-the-secret-ingredient
            page: 1. Input
            quote: There’s no explanation or instruction needed because the position and motion of the input device correlates exactly to the position and motion of the thing being controlled in the game.
      - id: feel-response
        name: How the game answers
        plain: "How a press becomes movement: speed that builds, or a longer press that jumps higher. Look here when movement feels stiff, because speed is only on or off, or sluggish, because it builds too slowly."
        sources:
          - work: steve-swink-game-feel-the-secret-ingredient
            page: 2. Response
            quote: Mario sped up gradually from rest to his maximum speed, and slowed gradually back down again … The result of all these kinds of nuanced reactions to input was a highly fluid motion
            flag: stiff, sluggish and their causes are an inference
      - id: feel-context
        name: The space around it
        plain: "How far apart things stand for the speed the character moves. Look here when moving feels clumsy, because things are packed too close, or dull, because they are too far apart."
        sources:
          - work: steve-swink-game-feel-the-secret-ingredient
            page: 3. Context
            quote: If objects are packed in, spaced tightly relative to the avatar’s motion, the game will feel clumsy and oppressive, causing anxiety and frustration. As objects get spaced further apart, the feel becomes increasingly trivialized
      - id: feel-polish
        name: Polish
        plain: "Dust, sound, shake and stretch that show how heavy or soft a thing is. Look here when a hit seems to have no weight. It eats time, so add only the effects the idea needs."
        sources:
          - work: steve-swink-game-feel-the-secret-ingredient
            page: 4. Polish
            quote: Polish can include sprays or dustings of particles where things hit or interact, screen shake, view angle shifts, or the squash and stretch of objects colliding. The point is to convey the physical properties of objects through their motion and interaction.
            flag: looking here when a hit has no weight is an inference
          - work: steve-swink-game-feel-the-secret-ingredient
            page: 4. Polish
            quote: As polish is a notorious time sink, you want to limit the amount of time you spend creating effects to those which are crucial
            flag: said of prototypes; the same passage calls polish vital
      - id: feel-metaphor
        name: What it claims to be
        plain: "A car, a horse, a person: people expect each to move in its own way. Look here when players say it does not feel like one."
        sources:
          - work: steve-swink-game-feel-the-secret-ingredient
            page: 5. Metaphor
            quote: People have these built-in, preconceived constructs, mental models about the way certain things move and, by extension, how it should feel to control them.
      - id: feel-rules
        name: Goals to use it on
        plain: "Longer goals, such as a race from one point to another or a climb up a mountain. Look here when moving is fun for a minute and then grows dull."
        sources:
          - work: steve-swink-game-feel-the-secret-ingredient
            page: 6. Rules
            quote: 'Race from point A to point B, scale this tall mountain, rescue five wayward puppies. These kinds of higher order goals define game feel at a different level: sustainability.'
            flag: when to look here is an inference
sources:
  - work: steve-swink-game-feel-the-secret-ingredient
    quote: It’s mostly subconscious, a combination of sights, sounds, and instant response to action.
  - work: steve-swink-game-feel-the-secret-ingredient
    quote: the feel of a game -- the thing the player will spend the most time experiencing
  - work: steve-swink-game-feel-the-secret-ingredient
    quote: If it’s off by just a little bit, a game’s goose is cooked.
  - work: steve-swink-game-feel-the-secret-ingredient
    page: 2. Response
    quote: especially as compared to a game such as Donkey Kong , in which there was no such sensitivity
  - work: maddy-thorson-celeste-and-forgiveness
    quote: everything is fudged a tiny bit in the player’s favor. I think that this is a big reason why Celeste can feel kind even though it’s very difficult
deeper: The next level would hold acceleration and jump curves, camera movement, and measuring the delay between a press and its effect.
---
