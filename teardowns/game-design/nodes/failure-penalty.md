---
term: Failure and retry
aka: [what happens when you die, death penalty, permadeath, game over, savescumming]
kind: knob
plain: "What the game takes when the player fails, and how far back they start again. Failing at a task and being punished for it are two separate settings."
does: "Sets what a mistake costs, and gives players a reason to change their approach."
ask: "How much play does one mistake cost, and do players think the mistake was theirs?"
cues:
  - A health bar, a row of lives or a game-over screen
  - A checkpoint or a save point before a hard stretch
  - How much ground is covered again after a death
range: "From losing a little health to losing the whole run. Most penalties end up costing the player time: ground to cover again or abilities to win back."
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
            flag: Juul defines the punishment; when to choose it is an inference
      - id: failure-takes-life
        name: A life
        plain: "A mistake costs one try from a limited stock, and an empty stock ends the game. Choose it when a fixed number of mistakes is the challenge. Downloadable casual games moved away from it, towards energy bars and timers."
        sources:
          - work: jesper-juul-fear-of-failing
            quote: "Life punishment: Loss of a life (or “retry”), bringing the player closer to game termination."
            flag: Juul defines the punishment; when to choose it is an inference
          - work: jesper-juul-fear-of-failing
            quote: there is a movement from life punishment to energy punishment, with many games featuring energy bars, timers, or other types of soft evaluations of player performance
      - id: failure-takes-ground
        name: Ground since the checkpoint
        plain: "The player starts again from a marked point and repeats what came after it. Choose it when the stretch is worth practising. When the repeated part teaches nothing, players feel stuck."
        sources:
          - work: jesper-juul-fear-of-failing
            quote: "Setback punishment: Having to replay part of the game; losing abilities."
          - work: jesper-juul-fear-of-failing
            quote: Players still feel responsible for failing, but they are less likely to feel stuck in the game, being forced to replay a part of the game.
            flag: Juul says this of casual games, which avoid setbacks; the advice for other games is an inference
      - id: failure-takes-character
        name: One character, for good (permadeath)
        plain: "A member of the team dies and is gone for the rest of the game, while the others play on. Choose it when players lead a group and should weigh the risk to each one. Players can load an earlier save to get the character back, so decide how the game saves at the same time. Into the Breach softens it: the pilot dies, the machine returns for the next battle, and a new pilot can usually be bought or found."
        sources:
          - work: wikipedia-permadeath
            quote: If these characters fall in combat, the character is considered dead for the remainder of the game. It is possible to return to a previous save game state in these games before the death of the character
          - work: game-developer-reimagining-failure-into-the-breach
            quote: So when a mech is destroyed its pilot dies, taking with them their bonuses, but the mech will return for the next battle with an AI pilot which can’t earn XP. … you’ll likely be able to buy or find a new pilot anyway.
          - work: wikipedia-permadeath
            quote: When their actions have repercussions, they must make more strategic and tactical decisions.
            flag: when to choose it is an inference
      - id: failure-takes-run
        name: The whole run
        plain: "The player starts again from the beginning, often called permadeath too. Choose it when every run plays differently, so a new start brings new choices. It fits badly with a fixed story, and games with strong stories often avoid it. Hades gets round that by moving its story on after each death. In Slay the Spire, failed runs still earn points towards new cards."
        sources:
          - work: pc-gamer-slay-the-spire-designer-interview
            quote: In a roguelike you're always restarting from ground zero and in a deck building game you're always starting from ground zero again and building a new deck every time. You have a reason to be trying new things, trying out new deck combinations.
          - work: wikipedia-permadeath
            quote: games with a strong narrative element frequently avoid permadeath
          - work: waypoint-how-hades-made-a-genre-accessible
            quote: Hades flips things around by sending players back to the beginning, while still advancing the story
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
        plain: "The save keeps the seed for the random numbers, so repeating the same actions after a reload gives the same result. Choose it to discourage rerolls without limiting saves. Players can still do something else first and get another roll. Civilization III did this, and enough players missed the old trick that it became an option."
        sources:
          - work: soren-johnson-water-finds-a-crack
            quote: With Civ 3, we introduced a feature that preserved the game’s random seed in the save game file, guaranteeing that individual combats would play out the same way regardless of how many times the player reloaded the game.
          - work: soren-johnson-water-finds-a-crack
            quote: We solved this problem by turning this feature into an option on game start.
          - work: ian-schreiber-level-5-probability-and-randomness
            quote: First, that doesn’t eliminate the problem, it just makes it a little harder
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
        plain: "The game saves when the player quits and removes that save on return. Choose it with a whole-run penalty: players can stop at any time and cannot simply go back after a death. Copying the save file still gets round it, and a crash or a power cut can wipe out honest progress."
        sources:
          - work: wikipedia-saved-game
            quote: suspend saves are erased when the player resumes the game. … if the player were to die in the game, their save file is deleted and the game must be restarted. … It is possible to cheat the system by copying and reusing suspend save files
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
deeper: The next level would hold respawn delay, what carries over between runs, limited saves, and failure in co-op and competitive play.
---
