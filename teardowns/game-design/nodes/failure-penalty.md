---
term: Failure and retry
aka: [what happens when you die, death penalty, game over, punishment for failing]
kind: knob
plain: "What the game takes when the player fails, and how far back they start again. Failing at a task and being punished for it are two separate settings."
does: "Sets what a mistake costs, and gives players a reason to change their approach."
ask: "How much play does one mistake cost, and do players think the mistake was theirs?"
cues:
  - A health bar, a row of lives or a game-over screen
  - A checkpoint or a save point before a hard stretch
  - How much ground is covered again after a death
range: "From losing a little health to losing the whole run. Every penalty ends up as play that has to be done again."
trouble: "Players reload until the dice agree, or they blame the game for a failure they could not have avoided."
at: [0, -0.02, 0.14]
links:
  - {to: choice-risk-stakes, rel: controls}
  - {to: randomness, rel: see also}
  - {to: difficulty, rel: see also}
  - {to: choice-visibility, rel: see also}
variants:
  - label: What failure takes
    items:
      - id: failure-takes-health
        name: Some health
        plain: "A mistake uses up part of a bar and play goes on. Choose it when players should survive small errors and still feel the danger grow."
        sources:
          - work: jesper-juul-fear-of-failing
            quote: "Energy punishment: Loss of energy, bringing the player closer to life punishment."
      - id: failure-takes-life
        name: A life
        plain: "A mistake costs one try from a limited stock, and an empty stock ends the game. Choose it when a fixed number of mistakes is the challenge. Downloadable casual games moved away from it, towards energy bars and timers."
        sources:
          - work: jesper-juul-fear-of-failing
            quote: "Life punishment: Loss of a life (or “retry”), bringing the player closer to game termination."
          - work: jesper-juul-fear-of-failing
            quote: there is a movement from life punishment to energy punishment, with many games featuring energy bars, timers, or other types of soft evaluations of player performance
      - id: failure-takes-ground
        name: The way back from a checkpoint
        plain: "The player starts again from a marked point and repeats what came after it. Choose it when the stretch is worth practising. When the repeated part teaches nothing, players feel stuck."
        sources:
          - work: jesper-juul-fear-of-failing
            quote: "Setback punishment: Having to replay part of the game; losing abilities."
          - work: jesper-juul-fear-of-failing
            quote: Players still feel responsible for failing, but they are less likely to feel stuck in the game, being forced to replay a part of the game.
            flag: Juul says this of casual games, which avoid setbacks; the advice for other games is an inference
      - id: failure-takes-run
        name: The whole run (permadeath)
        plain: "The player starts again from the beginning. Choose it when every run plays differently, so a new start brings new choices. It fits badly with one long story, and games with strong stories often avoid it. Slay the Spire softens it: failed runs still earn points towards new cards."
        sources:
          - work: pc-gamer-slay-the-spire-designer-interview
            quote: In a roguelike you're always restarting from ground zero and in a deck building game you're always starting from ground zero again and building a new deck every time. You have a reason to be trying new things, trying out new deck combinations.
          - work: wikipedia-permadeath
            quote: games with a strong narrative element frequently avoid permadeath
          - work: wikipedia-slay-the-spire
            quote: Completed or failed runs contribute points towards unlocking new characters or new relics and cards
      - id: failure-changes-story
        name: The story goes on without them
        plain: "A character dies and the story carries on, as in Heavy Rain. Choose it when living with the result is the point. Someone has to write every outcome, so the work grows with each branch."
        sources:
          - work: wikipedia-permadeath
            quote: also use permadeath mechanic as the game will adapt to these changes and story continues forward
          - work: sam-kabo-ashwell-standard-patterns-in-choice-based
            page: Sorting Hat
            quote: the author may end up effectively having to write several different games
            flag: said of stories that split into separate branches; applying it to deaths is an inference
  - label: When the game saves
    items:
      - id: save-anywhere
        name: Any time
        plain: "Players save when they like and go back when they like. Choose it when stopping at any moment and trying things out matter most. If a roll decides the result, players can reload until it succeeds."
        sources:
          - work: wikipedia-saved-game
            quote: "Games designed this way encourage players to 'try things out', and on regretting a choice, continue from an earlier point on."
          - work: ian-schreiber-level-5-probability-and-randomness
            quote: nothing stops the player from saving just before they have to make a big random roll
      - id: save-with-seed
        name: Any time, with the same luck
        plain: "The save keeps the list of random numbers to come, so a reload gives the same result. Choose it to stop rerolls without limiting saves. Civilization III did this, and enough players missed the old trick that it became an option."
        sources:
          - work: soren-johnson-water-finds-a-crack
            quote: With Civ 3, we introduced a feature that preserved the game’s random seed in the save game file, guaranteeing that individual combats would play out the same way regardless of how many times the player reloaded the game.
          - work: soren-johnson-water-finds-a-crack
            quote: We solved this problem by turning this feature into an option on game start.
      - id: save-at-points
        name: At set places
        plain: "The game saves only at marked spots. Choose it when getting through a stretch in one go is the test. Players who have to stop early lose their progress, so keep the spots close together."
        sources:
          - work: wikipedia-saved-game
            quote: to attempt to make the game more challenging by forcing the player to rely on their skills instead of on the ability to retry indefinitely
          - work: ian-schreiber-level-5-probability-and-randomness
            quote: the honest players now complain that your save system won’t let them walk away when they want, that the game holds them hostage between save points
      - id: save-on-exit
        name: On leaving only
        plain: "The game saves when the player quits and removes that save on return. Choose it with a whole-run penalty: players can stop at any time and still cannot undo a death. A crash or a power cut can wipe out honest progress."
        sources:
          - work: wikipedia-saved-game
            quote: suspend saves are erased when the player resumes the game. … if the player were to die in the game, their save file is deleted and the game must be restarted.
          - work: ian-schreiber-level-5-probability-and-randomness
            quote: a save system where the player can save any time, but it erases their save when they start, so they can’t do the old save/reload trick. This seems to work… until the power goes out
sources:
  - work: jesper-juul-fear-of-failing
    quote: Failure can be described as being unsuccessful at some task in a game, and punishment is what happens to the player as a result.
  - work: jesper-juul-fear-of-failing
    quote: all failures eventually translate into setbacks, and the player’s use of time and energy is the most fundamental currency of games
  - work: jesper-juul-fear-of-failing
    quote: failure serves the deeper function of making players readjust their perception of a game
  - work: jesper-juul-fear-of-failing
    quote: Players clearly prefer feeling responsible for failing in a game; not feeling responsible is tied to a negative perception of a game.
    flag: small online study of 85 players
  - work: ian-schreiber-level-5-probability-and-randomness
    quote: finding the perfect save system is one of those general unsolved problems in game design
deeper: The next level would hold respawn delay, what carries over between runs, limited saves, and failure in co-op and competitive play.
---
