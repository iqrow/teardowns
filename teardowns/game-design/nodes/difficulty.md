---
term: Difficulty
aka: [how hard the game is, easy mode, challenge level]
kind: knob
plain: "How hard the game feels to one player: the skill and power it demands, less the skill and power that player brings."
does: "Keeps the challenge between too easy and too hard for the people who actually play."
ask: "Hard for whom, and who is allowed to change it?"
cues:
  - A choice of easy, normal or hard before play starts
  - Enemies with more health or damage in the same place
  - An offer to lower the difficulty after several deaths
range: "Schreiber's sum: perceived difficulty = (skill challenge + power challenge) − (player skill + player power)."
trouble: "Easy mode is still too hard, because everyone who tested it had become an expert."
at: [0.3, 0.4, 0.16]
links:
  - {to: progression-curves, rel: see also}
  - {to: failure-penalty, rel: see also}
  - {to: telemetry, rel: measured by}
  - {to: onboarding, rel: see also}
variants:
  - label: Who sets it
    items:
      - id: difficulty-chosen-first
        name: Easy, normal or hard
        plain: "The player picks a level before starting and the game changes its numbers to match. Choose it when health, damage and income can be scaled cheaply. Players have to pick before they know how hard the game is."
        sources:
          - work: ian-schreiber-level-7-advancement-progression-and
            quote: the de facto standard is to implement a series of difficulty levels, with higher levels granting the AI power-based bonuses or giving the player fewer power-based bonuses, because that is relatively cheap and easy to design and implement.
          - work: ernest-adams-difficulty-modes-and-dynamic
            quote: at that point the player doesn't actually know how hard the game is going to be because he hasn't played it yet.
      - id: difficulty-one-setting
        name: One setting for everyone
        plain: "The designer sets the challenge once. Choose it when the challenge has one answer and cannot be scaled, as with most puzzles. In other games, a level that suits one player is too hard for the next."
        sources:
          - work: ernest-adams-difficulty-modes-and-dynamic
            quote: Most puzzles are just as hard as they were designed to be, and it's not easy to change them on the fly.
          - work: ian-schreiber-level-7-advancement-progression-and
            quote: players come to your game with a range of initial difficulty levels, and what’s easy for one player is hard for another
      - id: difficulty-assist
        name: Assist options
        plain: "The player loosens single rules, such as game speed or stamina, whenever they like. Choose it when one finely set challenge should stand and nobody should be shut out by it. Describe it with care: telling players it is not the intended way to play left some feeling insulted."
        sources:
          - work: waypoint-celeste-assist-mode
            quote: which you can change various game rules—game speed, stamina, the number of air dashes, even your ability to die
          - work: waypoint-celeste-assist-mode
            quote: I spent many hours fine-tuning the difficulty of Celeste, so it’s easy for me to feel precious about my designs. But ultimately, we want to empower the player and give them a good experience, and sometimes that means letting go.
          - work: waypoint-celeste-assist-mode-change
            quote: leaving folks feeling insulted for needing the assists at all.
      - id: difficulty-optional-goals
        name: Harder goals beside the path
        plain: "Extra challenges sit off the main route or open after a win. Choose it when strong players want more and everyone else should still reach the end. Slay the Spire opens up to 20 Ascension levels, one per win, and each adds a penalty to the last."
        sources:
          - work: waypoint-celeste-assist-mode
            quote: systems like the strawberries, b-sides, and assist mode are all there to help players find the challenge level that’s right for them.
          - work: wikipedia-slay-the-spire
            quote: Up to 20 Ascension difficulty levels unlock with each successfully completed run, each adding a cumulative negative effect
      - id: difficulty-adjusts-itself
        name: It adjusts as you play
        plain: "The game watches how you do and gets easier or harder. Choose it for a simple game with one kind of challenge. Players who notice may play badly on purpose, or feel patronised."
        sources:
          - work: ernest-adams-difficulty-modes-and-dynamic
            quote: I think it's a great idea for simple, abstract casual games like the aforementioned Astrosmash, but the more heterogeneous a game's challenges are, the more difficult it is to create a DDA system that covers them all.
          - work: ernest-adams-difficulty-modes-and-dynamic
            quote: Players can learn to exploit DDA by pretending to be worse than they are.
          - work: ernest-adams-difficulty-modes-and-dynamic
            quote: Many players feel patronized when they discover that a game is going easy on them
  - label: What is turned up
    items:
      - id: difficulty-raise-power
        name: The numbers
        plain: "Enemies gain health or damage and behave as before. Choose it for a cheap step you can predict. Players can answer it with better numbers of their own, so it may ask for no new skill."
        sources:
          - work: ian-schreiber-level-7-advancement-progression-and
            quote: by increasing the hit points or attack power or other stats of the enemies in the game (or just adding more enemies in an area) without actually making the enemies any more skilled.
          - work: ian-schreiber-level-7-advancement-progression-and
            quote: expecting that the player will need to either get better stats themselves or show a higher level of skill in order to compensate.
      - id: difficulty-raise-skill
        name: The skill it asks for
        plain: "Enemies act smarter, or the easy route is closed, so only better play gets through. Choose it when players have learned to win on numbers alone. Cleverer enemies cost far more to build; closing an easy path is cheap."
        sources:
          - work: ian-schreiber-level-7-advancement-progression-and
            quote: Creating a stronger AI to challenge the player is a lot harder and more expensive, so very few games do that
          - work: ian-schreiber-level-7-advancement-progression-and
            quote: A cheaper way to do this in some games is simply to modify the design of your levels by blocking off easier alternate paths, forcing the player to go through a harder path
sources:
  - work: ian-schreiber-level-7-advancement-progression-and
    quote: PerceivedDifficulty = (SkillChallenge + PowerChallenge) – (PlayerSkill + PlayerPower)
  - work: jesper-juul-fear-of-failing
    quote: a game should be neither too easy nor too hard
  - work: ian-schreiber-level-7-advancement-progression-and
    quote: If you keep using the same playtesters they will become experts at the game, and thus unable to accurately judge the true difficulty of “easy mode”
deeper: The next level would hold how difficulty rises and falls along a level, and separate settings for separate kinds of challenge.
---
