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
        plain: "The player picks a level before starting and the game changes its numbers to match. Choose it when health, damage and income can be scaled cheaply. Players usually have to pick before they know how hard the game is."
        sources:
          - work: ian-schreiber-level-7-advancement-progression-and
            quote: the de facto standard is to implement a series of difficulty levels, with higher levels granting the AI power-based bonuses or giving the player fewer power-based bonuses, because that is relatively cheap and easy to design and implement.
          - work: ernest-adams-difficulty-modes-and-dynamic
            quote: at that point the player doesn't actually know how hard the game is going to be because he hasn't played it yet.
            flag: Adams reports this as a complaint by Andrew Glassner and disagrees with it
      - id: difficulty-one-setting
        name: One setting for everyone
        plain: "The designer sets the challenge once. Choose it when the challenge has one answer and is hard to scale, as with most puzzles, or when meeting the same hard challenge is part of what the game is. Otherwise, a level that suits one player is too hard for the next."
        sources:
          - work: ernest-adams-difficulty-modes-and-dynamic
            quote: Most puzzles are just as hard as they were designed to be, and it's not easy to change them on the fly.
          - work: ian-schreiber-level-7-advancement-progression-and
            quote: players come to your game with a range of initial difficulty levels, and what’s easy for one player is hard for another
          - work: waypoint-celeste-assist-mode-change
            quote: questioning whether the infamous difficulty and challenge are intrinsic to the identity of the action games FromSoftware has become known for
            flag: reported as an open argument, not a settled view
      - id: difficulty-assist
        name: Assist options
        plain: "The player loosens single rules, such as game speed or stamina, whenever they like. Choose it when one finely set challenge should stand and nobody should be shut out by it. Describe it with care: telling players it is not the intended way to play left some feeling insulted."
        sources:
          - work: waypoint-celeste-assist-mode
            quote: which you can change various game rules—game speed, stamina, the number of air dashes, even your ability to die
          - work: waypoint-celeste-assist-mode
            quote: I spent many hours fine-tuning the difficulty of Celeste, so it’s easy for me to feel precious about my designs. But ultimately, we want to empower the player and give them a good experience, and sometimes that means letting go.
          - work: waypoint-celeste-assist-mode-change
            quote: essentially allows the player to totally break the game at any time and for any reason.
          - work: waypoint-celeste-assist-mode-change
            quote: leaving folks feeling insulted for needing the assists at all.
      - id: difficulty-optional-goals
        name: Harder goals beside the path
        plain: "Extra challenges, such as bonus objectives, sit beside the main route or open after a win. Choose it when strong players want more and everyone else should still reach the end. Slay the Spire opens up to 20 Ascension levels, one per win, and each adds a penalty to the last."
        sources:
          - work: waypoint-celeste-assist-mode
            quote: systems like the strawberries, b-sides, and assist mode are all there to help players find the challenge level that’s right for them.
          - work: wikipedia-slay-the-spire
            quote: Up to 20 Ascension difficulty levels unlock with each successfully completed run, each adding a cumulative negative effect
      - id: difficulty-adjusts-itself
        name: It adjusts as you play (dynamic difficulty)
        plain: "The game watches how you do and gets easier or harder. Choose it where there is one kind of challenge to measure: each further kind makes it harder to build. A larger game can adjust one part: Resident Evil 4 changes enemy attacks, damage and toughness, within limits set by the chosen difficulty. Players who notice may play badly on purpose, or feel patronised."
        sources:
          - work: ernest-adams-difficulty-modes-and-dynamic
            quote: I think it's a great idea for simple, abstract casual games like the aforementioned Astrosmash, but the more heterogeneous a game's challenges are, the more difficult it is to create a DDA system that covers them all.
            flag: one designer's opinion; larger action games have shipped it
          - work: wikipedia-dynamic-game-difficulty-balancing
            quote: "This system grades the player's performance on a number scale from 1 to 10 and adjusts both enemy behavior/attacks used and enemy damage/resistance based on the player's performance … on Normal difficulty, one starts at Grade 4, can move down to Grade 2 if doing poorly, or up to Grade 7 if doing well"
          - work: ernest-adams-difficulty-modes-and-dynamic
            quote: Players can learn to exploit DDA by pretending to be worse than they are.
          - work: ernest-adams-difficulty-modes-and-dynamic
            quote: Many players feel patronized when they discover that a game is going easy on them
  - label: What is turned up
    items:
      - id: difficulty-raise-power
        name: Stronger or more enemies
        plain: "Enemies gain health or damage, or there are more of them, and they behave as before. Choose it when you need something cheap to build. Test each step, because one extra enemy can turn a fair fight into an impossible one."
        sources:
          - work: ian-schreiber-level-7-advancement-progression-and
            quote: by increasing the hit points or attack power or other stats of the enemies in the game (or just adding more enemies in an area) without actually making the enemies any more skilled.
          - work: ian-schreiber-level-7-advancement-progression-and
            quote: that is relatively cheap and easy to design and implement.
          - work: game-developer-road-to-the-igf-into-the-breach
            quote: A single additional enemy turns a battle from ‘a fun challenge’ to ‘completely impossible’, so it’s a very delicate balance.
      - id: difficulty-raise-skill
        name: The skill it asks for
        plain: "Enemies act smarter, or the easy route is closed, so only better play gets through. Choose it when players have learned to win on numbers alone. Cleverer enemies cost far more to build; closing an easy path is cheaper."
        sources:
          - work: ian-schreiber-level-7-advancement-progression-and
            quote: Creating a stronger AI to challenge the player is a lot harder and more expensive, so very few games do that
            flag: when players have learned to win on numbers alone is an inference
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
