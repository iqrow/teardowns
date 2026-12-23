---
term: Observed experience
aka: [what actually happened]
kind: concept
plain: Observed experience is what target players actually perceive, do, explain and feel during a test, including surprises and failure modes.
does: Shows where the internal model and the designer's intent disagree.
ask: What did players believe, attempt and feel without prompting?
children: [observation-measure, telemetry]
variants:
  - label: Evidence
    items:
      - id: evidence-watching
        name: Watch them play
        plain: "Sit behind players and note what they do. Start here: it shows where they get stuck, whatever they say later. Watching does not tell you why, and being watched can change how people play."
        sources:
          - work: mike-ambinder-valves-approach-to-playtesting
            page: p. 26
            quote: Nothing beats direct gameplay observation
          - work: mike-ambinder-valves-approach-to-playtesting
            page: p. 16
            quote: Presence of observers can bias results
      - id: evidence-thinking-aloud
        name: Ask them to talk as they play
        plain: "Players say what they are thinking while they play. Choose it when you need to know why they did something. Talking gets in the way of playing, so do not judge pace or tension from the same session."
        sources:
          - work: mike-ambinder-valves-approach-to-playtesting
            page: p. 20
            quote: Effective for ‘why’ questions … Interfere with gameplay/create an artificial experience/distracting
      - id: evidence-asking-after
        name: Ask them afterwards
        plain: "An interview or a survey after play. Choose it to settle a named design question. People often cannot say why they acted, and in a group they copy each other, so ask each person alone first."
        sources:
          - work: mike-ambinder-valves-approach-to-playtesting
            page: p. 24
            quote: Answer specific design questions … Group biases (anchoring, social pressure, saliency, etc.) … People don’t know why they do what they do
      - id: evidence-counting
        name: Count what they did
        plain: "The game logs deaths, times and choices as play data. Choose it when the question is how often, and there are many plays to count. The numbers leave out the reason."
        sources:
          - work: mike-ambinder-valves-approach-to-playtesting
            page: p. 35
            quote: Objective notions of player behavior … See global trends … Miss nuance (lacking context)
      - id: evidence-comparing
        name: Compare two versions
        plain: "Players are split into two groups, and the versions they play differ in one thing. Choose it when the team disagrees and the answer can be measured. It costs time and money at first, so start with choices that matter. It can save time later."
        sources:
          - work: mike-ambinder-valves-approach-to-playtesting
            page: p. 37
            quote: Hypothesis testing … Compare two or more conditions … Collect data
            flag: splitting players at random and changing one thing are standard practice, not on the slide
          - work: mike-ambinder-valves-approach-to-playtesting
            page: p. 39
            quote: Saves time in the long run … Costs time (in the short run) and money
sources:
  - work: michael-sellers-advanced-game-design-a-systems
    url: https://books.google.com/books?id=gLg7DwAAQBAJ
    page: ch. 7, p. 232
    quote: This feedback demonstrates the difference between the designer’s intent and the player’s experience. The designer then changes the design to (hopefully) reduce this difference, and the loop begins again.
    copy: true
  - work: tracy-fullerton-playcentric-design-acm
    page: "Playcentric Design, pp. 42–47: dialogue with players and feedback"
    quote: Called ‘playcentric’ design, it involves setting interesting player-experience goals, building a rough paper or digital prototype that attempts to achieve those goals, testing the prototype with players, evaluating the results and integrating feedback, and then doing it again.
  - work: celia-hodent-developing-ux-practices-at-epic
    page: "slides 3, 31, 36 and 43–45: user mental models, tests and evidence"
    quote: UX specialists who verify that the experience designed will be and is the one experienced by the target audience.
    flag: author talk notes
  - work: anders-drachen-pejman-mirza-babaei-and-lennart-e
    url: https://api.pageplace.de/preview/DT0400.9780192513915_A35502530/preview-9780192513915_A35502530.pdf
    page: ch. 1 pp. 1–8; ch. 2 pp. 24–29
    quote: In Chapter 11, Mirweis Sangin talks about the player experience. It discusses methods applied in observing player behaviour to uncover usability problems.
  - work: celia-hodent-how-we-introduced-ux-to-epic-games
    page: Definition of UX; Prod34–40 process
    quote: UX tests are conducted and the team observes the participants in real time.
  - work: steve-swink-game-feel-the-secret-ingredient
    page: "Context: testing terrain and observing interaction; Rules: watch people play"
    quote: the feel of a game -- the thing the player will spend the most time experiencing
  - work: ian-schreiber-game-design-concepts-level-5
    page: "The Process of Play; Homeplay: compare predicted and actual dynamics"
    quote: This is why playtesting is so important. It is the most effective way to gauge the effects of rules changes when you are uncertain.
  - work: tynan-sylvester-the-simulation-dream
    page: "Player Model Principle; Eclipse Colony design case study: playtest observations and unexpected effects"
    quote: the mental model in the player’s mind, which the player constructs while playing the game.
---
