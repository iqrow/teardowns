---
term: "Blocked routes"
aka: [getting stuck, obstacles, stuck agent, local avoidance, doors and buttons]
kind: process
plain: "What the AI does when something stands in the way of its planned route: a player, a crate, a team-mate or a closed door."
does: "Keeps an agent moving when the world no longer matches the route it planned."
ask: "Can the agent go round this, open it or find another way, and when should it give up?"
cues: ["An agent steps sideways round a player", "An agent presses a button before it reaches the gate", "An agent walks into the same spot again and again"]
trouble: "The agent walks into a door before it looks for the button, or tries the same closed way for ever."
at: [0.29, 0.28, 0.08]
links:
  - {to: interruptions, rel: see also}
  - {to: pathfinding, rel: see also}
  - {to: steering, rel: see also}
variants:
  - label: "Response"
    items:
      - id: block-sidestep
        name: "Step round it"
        plain: "Move sideways past something small or moving, such as another player. An agent pushed too far off its path must plan again. Stepping round does not open a closed door."
        sources:
          - work: booth-left-4-dead-ai
            page: "p. 14"
            quote: "Local avoidance handles small physics props, other bots, corners, etc"
          - work: booth-left-4-dead-ai
            page: "p. 14"
            quote: "Can avoid off path too much, requiring repath"
          - work: van-waveren-quake-iii-arena-bot
            page: "Section 14.1, p. 72"
            quote: "The bot can try to do the same with a door, however if the door does not open when approached, it often has to be opened with a button or some kind of trigger."
      - id: block-open
        name: "Open it"
        plain: "Make the button or trigger a goal of its own, then carry on. Choose it when the obstacle can be opened. Predict the route ahead and press the button early, because walking into the door first looks stupid."
        sources:
          - work: van-waveren-quake-iii-arena-bot
            page: "Section 14.1, p. 72"
            quote: "It just does not look very intelligent to first (literally) walk into a door and then go for the button or trigger to open it."
          - work: van-waveren-quake-iii-arena-bot
            page: "Section 14.2, p. 74"
            quote: "To make the bot look more intelligent the bot could predict its route or part of its route and try to find obstacles before literally running into them."
      - id: block-reroute
        name: "Close the way and search again"
        plain: "Mark the blocked area as closed, then look for another route. Choose it when there is another way in. Every stored route that depends on the area must then be worked out again."
        sources:
          - work: van-waveren-quake-iii-arena-bot
            page: "Section 14.2, p. 74"
            quote: "When the areas are disabled for routing this also means all routing cache that in some way depends on these areas, has to be deleted because it is no longer valid."
      - id: block-give-up
        name: "Give up after a time"
        plain: "Drop a goal that takes too long and do something else. Keep it as the last resort for the cases the other responses miss."
        sources:
          - work: van-waveren-quake-iii-arena-bot
            page: "Section 11.1, p. 65"
            quote: "If the bot is taking too long it will often abandon the goal and decide to do something else."
            flag: "The source describes the time limit. Calling it a last resort is this map's reading."
      - id: block-teleport
        name: "Move it out of sight"
        plain: "Place the stuck agent near its team while no player is looking. Left 4 Dead does this for team-mates that must stay with the players. It works only when nobody sees it."
        sources:
          - work: booth-left-4-dead-ai
            page: "p. 49"
            quote: "If a SurvivorBot ever gets far out of place for any reason, it is teleported near the team when no human is looking at it"
sources:
  - work: van-waveren-quake-iii-arena-bot
    page: "Section 14.1, p. 72"
    quote: "When the bot runs into a player it can try to navigate around the player."
  - work: id-software-quake-iii-arena-source
    page: "ai_dmq3.c, BotAIBlocked"
    url: "https://raw.githubusercontent.com/id-Software/Quake-III-Arena/master/code/game/ai_dmq3.c"
    quote: "Check what kind of entity is blocking the bot and try to activate it. If that's not an option then try to walk around or over the entity."
---
