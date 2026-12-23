---
term: Micromanagement load
aka: [turn time, clicks per turn, busywork]
kind: measure
plain: The number of small repeated orders a turn asks for, which can grow with the empire.
does: Shows when the game turns from decisions into chores.
ask: How many orders does a late turn need, and how many matter?
trouble: Late turns can become many minutes of visiting cities, moving units and filling build queues.
variants:
  - label: "Relief"
    items:
      - id: relief-rule
        name: "Remove the reward"
        plain: "Change the rule so that fiddling gains nothing, as when leftover production carries over to the next item. Try it first, because the chore disappears for everyone. Watch for a new chore growing somewhere else."
        sources:
          - work: 2k-civ4-manual
            page: "Afterwords by Soren Johnson"
            quote: "In previous versions, this overflow was wasted, which encouraged players to bounce around their citizens each turn to prevent waste."
          - work: soren-johnson-old-world-citizens
            quote: "Of course, new forms of micromanagement sprung up in different places, all in the service of a system which had never delivered much enjoyment in the first place."
            flag: "the advice to try it first is inferred"
      - id: relief-budget
        name: "Limit the orders"
        plain: "Give the empire a limited pool of orders each turn, to spend on any unit. Choose it when armies and workers should compete for attention. Players can spend their orders in the wrong place, so units may need a soft cap on moves."
        sources:
          - work: soren-johnson-old-world-orders
            quote: "not only were we making actual guns-or-butter decisions every turn, but the strategic space was blown open so wide that it felt like a completely fresh experience."
          - work: soren-johnson-old-world-orders
            quote: "giving units a soft movement cap would help guide players who would be confused why they could just keep moving their Scout over and over and over again; unlimited Orders certainly increased the risk that players would spend their Orders in the wrong place"
      - id: relief-automate
        name: "Automate it"
        plain: "Let the computer place citizens or run workers. Choose it when the task must stay in the game and most players find it dull. Careful players still do it by hand, because the computer does it worse, and the designer has to ask why the task is there."
        sources:
          - work: soren-johnson-old-world-orders
            quote: "Players ask to automate their Workers because they no longer want to make these boring decisions but are still aware that they are going to perform worse if they don’t at least do something with their Workers each turn."
          - work: soren-johnson-old-world-citizens
            quote: "a telltale sign of poor game design is the inevitable addition of an AI to play the game for you."
            flag: "the advice on when to choose it is inferred"
sources:
  - work: soren-johnson-water-finds-a-crack
    page: Undervaluing Time
    quote: "This micro-management is actually a somewhat interesting sub-game, but clearly not how the designers want the players to be spending their time as it completely bogs down the game."
  - work: 2k-civ4-manual
    page: Afterwords by Soren Johnson
    quote: "Conversely, what didn’t people like about Civ? Too much micro-management was high on the list."
deeper: "Automation: city governors, worker automation and sector AI that take orders off the player."
at: [0.4, 0.2, 0.3]
---
