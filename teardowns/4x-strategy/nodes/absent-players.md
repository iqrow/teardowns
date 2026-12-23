---
term: "Absent players"
aka: ["dropouts", "missed turns", "stale turns", "substitutes"]
kind: process
plain: "What happens to an empire when the person playing it misses turns or leaves."
does: "Keeps a long game alive. An empire left without orders is easy land for its neighbours."
ask: "Who gives this empire orders next turn, and who gains if nobody does?"
trouble: "An empire's armies stand still, and whoever is next to it takes the cities."
links:
  - {to: double-moves, rel: see also}
variants:
  - label: "Cover"
    items:
      - id: absent-host
        name: "Play on without orders"
        plain: "Run the turn anyway; the missing empire gives no orders. Choose it for a single missed turn when the others are waiting. Over several turns its neighbours gain most, because its armies stand still."
        sources:
          - work: dominions-5-manual
            page: "Stale turns, p. 18"
            quote: "If not all nations have submitted orders for a turn, the host can still host the turn."
          - work: dominions-5-manual
            page: "Turning a player to AI control, pp. 18–19"
            quote: "Because it is easy to roll over a … nation when you know his or her armies will be stationary, this is something that needs to be agreed upon by all players, since the dropped nation’s neighbors will likely benefit disproportionately."
            flag: "the advice to use it for a single missed turn is inferred"
      - id: absent-computer
        name: "Hand over to the computer"
        plain: "The AI plays the empire from now on. Choose it when the player has left for good. In some games it cannot be undone."
        sources:
          - work: dominions-5-manual
            page: "Turning a player to AI control, p. 18"
            quote: "This will allow the AI to take over, and the host will no longer need to receive files from him or her"
          - work: dominions-5-manual
            page: "Turning a player to AI control, p. 19"
            quote: "Once the computer has taken control of a player position, it cannot be reversed."
      - id: absent-substitute
        name: "Find a substitute"
        plain: "Another person takes over the empire as it stands. Choose it in a long game between people that must go on with the same number of rivals. The game may have to pause during the search, and the newcomer inherits a half-played position."
        sources:
          - work: sullla-rbpb2
            page: "Part 4"
            quote: "Eventually we would get dsplaisted to step in for the missing Incan team and resume doing... well, whatever it was they were doing!"
            url: "https://sullla.com/Civ4/RBPB2-4.html"
          - work: sullla-rbpb2
            page: "Part 13"
            quote: "I do think slaze would have produced a strong economy, if he hadn’t had to take over the game halfway, and if he hadn’t been attacked multiple times in succession."
            url: "https://sullla.com/Civ4/RBPB2-13.html"
            flag: "the advice on when to choose it is inferred"
sources:
  - work: dominions-5-manual
    page: "Turning a player to AI control, p. 18"
    quote: "Sometimes players drop out of games, but the rest wish to continue."
  - work: sullla-rbpb2
    page: "Part 4"
    quote: "There was a pause here for a few days, as the Incan players had disappeared and had to be replaced."
    url: "https://sullla.com/Civ4/RBPB2-4.html"
at: [0.58, 0.04, 0.02]
---
