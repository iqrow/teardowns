---
term: Narrative structure
aka: [story architecture, branching structure, story flow]
kind: process
plain: Narrative structure arranges scenes, conversations, quests or storylets into the order and conditions in which players can encounter them.
does: Controls pacing, scope and how earlier actions shape later content.
ask: Which pieces are linear, branch, rejoin, float or repeat, and what state carries between them?
cues:
  - Scenes, conversations or quests in sequence
  - A branch, rejoin or repeat in the story
  - Earlier actions shaping later content
range: "Real stories mix the shapes. A single line of scenes, with no choice, is the plain case."
trouble: Branches explode beyond production capacity, reconvergence erases choices, or players cannot tell what state they are in.
at: [-0.9, 0.4, 0.1]
sources:
  - work: sam-kabo-ashwell-standard-patterns-in-choice-based
    quote: "I should stress that these aren’t discrete categories: while a lot of works will fall very straightforwardly into a single pattern, many will involve elements of multiple patterns."
  - work: bruno-dias-introduction-a-discipline-if-we-can
    page: How stories are structured
    quote: Sometimes a game story can be written down as a linear outline; sometimes it's a branching tree structure; sometimes chunks of narrative are free-floating, and can be encountered in different orders.
variants:
  - label: Shape
    items:
      - id: shape-time-cave
        name: Time cave
        plain: "Every choice splits the story and little or nothing rejoins. Choose it for a short piece about freedom that people will replay. Most players will miss a good deal of it, even after several plays."
        sources:
          - work: sam-kabo-ashwell-standard-patterns-in-choice-based
            page: Time Cave
            quote: A heavily-branching sequence. All choices are of roughly equal significance; there is little or no re-merging
          - work: sam-kabo-ashwell-standard-patterns-in-choice-based
            page: Time Cave
            quote: Even with multiple playthroughs, most players will probably miss a good deal of the content.
      - id: shape-gauntlet
        name: Gauntlet
        plain: "One main line with short side branches that end or rejoin at once. Choose it when most players must see the important scenes, or when it is your first branching story. Players tend to notice the narrow path."
        sources:
          - work: sam-kabo-ashwell-standard-patterns-in-choice-based
            page: Gauntlet
            quote: gauntlets have a relatively linear central thread, pruned by branches which end in death, backtracking, or quick rejoining.
          - work: sam-kabo-ashwell-standard-patterns-in-choice-based
            page: Gauntlet
            quote: Perhaps the easiest structure to author, gauntlets can be conceived of in similar terms to linear stories, and ensure that most players will see most of the important content.
      - id: shape-branch-and-bottleneck
        name: Branch and bottleneck
        plain: "Branches split and meet again at events every version shares, and the game remembers what was chosen. Choose it for a character who grows over a long game. In a short one, the choices have no time to add up."
        sources:
          - work: sam-kabo-ashwell-standard-patterns-in-choice-based
            page: Branch and Bottleneck
            quote: The game branches, but the branches regularly rejoin, usually around events that are common to all versions of the story.
          - work: sam-kabo-ashwell-standard-patterns-in-choice-based
            page: Branch and Bottleneck
            quote: it has to be used in a fairly large piece; you need time to accumulate change before producing results that reflect it.
      - id: shape-quest
        name: Quest
        plain: "Tight clusters of scenes, one for each situation, joined by a few links that lead onwards. Choose it for a journey through a setting. Each cluster offers several ways through one situation, so the smallest useful version is already large."
        sources:
          - work: sam-kabo-ashwell-standard-patterns-in-choice-based
            page: Quest
            quote: small, tightly-grouped clusters of nodes allowing many ways to approach a single situation, with lots of interconnection within each cluster and relatively little outside it.
          - work: sam-kabo-ashwell-standard-patterns-in-choice-based
            page: Quest
            quote: This mode is well-suited for journeys of exploration, focused on setting
      - id: shape-open-map
        name: Open map
        plain: "Places the player can move between in both directions. Choose it when getting to know the world matters more than pace, because the story slows down."
        sources:
          - work: sam-kabo-ashwell-standard-patterns-in-choice-based
            page: Open Map
            quote: make travel between the major nodes reversible, and you have a static geography
          - work: sam-kabo-ashwell-standard-patterns-in-choice-based
            page: Open Map
            quote: the player has more leisure to explore and grasp the world, but spends less of their time advancing the story.
      - id: shape-sorting-hat
        name: Sorting hat
        plain: "Early choices decide which of several long, straight stories the player gets. Choose it when each story deserves full depth. You may end up writing several games."
        sources:
          - work: sam-kabo-ashwell-standard-patterns-in-choice-based
            page: Sorting Hat
            quote: ultimately determining which major branch the player gets assigned to. These major branches are typically quite linear
          - work: sam-kabo-ashwell-standard-patterns-in-choice-based
            page: Sorting Hat
            quote: the author may end up effectively having to write several different games
      - id: shape-floating-modules
        name: Floating modules
        plain: "Separate scenes with no main line. Each becomes available when the player's state allows it, or at random. Choose it when there is a lot of content; with little, it turns into a straight line."
        sources:
          - work: sam-kabo-ashwell-standard-patterns-in-choice-based
            page: Floating Modules
            quote: "No central plot, no through-line: modular encounters become available to the player based largely on state, or perhaps randomly."
          - work: sam-kabo-ashwell-standard-patterns-in-choice-based
            page: Floating Modules
            quote: Without a large amount of content, the method tends to collapse into a linear system.
      - id: shape-loop-and-grow
        name: Loop and grow
        plain: "The story keeps coming back to the same point, and each time round some options open and others close. Choose it when the character has a routine or is caught in time. The story has to explain why scenes repeat."
        sources:
          - work: sam-kabo-ashwell-standard-patterns-in-choice-based
            page: Loop and Grow
            quote: which loops around, over and over, to the same point
          - work: sam-kabo-ashwell-standard-patterns-in-choice-based
            page: Loop and Grow
            quote: "A justification is needed for why whole sections of narrative can repeat: the player-character is often following routine activities in a familiar space, engaged in time-travel, or performing tasks at a certain level of abstraction."
deeper: The next level would hold story nodes, links, state variables, branch and rejoin rules, and authoring-scope checks.
---
