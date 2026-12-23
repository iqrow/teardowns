---
title: 4X strategy games
prompt: What makes a great 4X strategy game?
root: four-x-game
assembly:
  - title: Lay out the map
    text: Choose the grid, the map size and the generator, then hide it under fog. Place starts fairly and scatter rewards for scouts.
    adds: [tile-grid, map-size, map-generation, fog-of-war, start-position, exploration-rewards]
    makes: map
  - title: Price expansion
    text: Make a settler that costs something real, rules for city sites and borders, a border-growth trigger, and a brake that grows with empire size.
    adds: [settler, city-site, territory, border-growth-trigger, expansion-brake, tall-vs-wide, empire-size-loop]
    makes: expansion
  - title: Wire the economy
    text: Give tiles yields, let cities grow and build, add improvements, scarce resources and upkeep. Price a way to hurry production and a way to change government. Then check how fast the snowball rolls.
    adds: [yields, city-growth, tile-improvement, build-queue, strategic-resources, upkeep, snowball, hurry-production, government]
    makes: economy
  - title: Draw the tech tree
    text: Lay out technologies in eras, attach unlocks, set costs and choose how research is offered.
    adds: [tech-cost, research-model, eras, unlocks, beeline]
    makes: tech-tree
  - title: Add war
    text: Define units, the combat model and its preview, then movement, supply and war weariness. Decide what a winner can do with a captured city, and check when each attack beats its defence.
    adds: [units, combat-model, combat-odds, supply, war-weariness, war-timing, captured-city]
    makes: military
  - title: Build an AI opponent
    text: Give each AI leader a personality, then set the bonuses each difficulty level adds.
    adds: [ai-personality, ai-difficulty]
    makes: ai-opponent
  - title: Open diplomacy
    text: Add formal deals and readable attitudes. Set the audience and timing of diplomatic messages, distinguish speech from enforced agreements, and ground AI dialogue in its plans.
    adds: [relation-modifiers, deal-table, diplomatic-messaging, message-audience, negotiation-window, agreement-enforcement, strategy-grounded-dialogue, conversation-memory, message-attention, communication-controls]
    makes: diplomacy
  - title: Seat the rivals
    text: Put AI and human rivals on the map with diplomacy between them. In games between people, decide who plays an empire whose player is away.
    adds: [ai-opponent, diplomacy, absent-players]
    makes: rivals
  - title: Make factions differ
    text: Give each faction traits, then hunt for dominant strategies and read the win rates.
    adds: [faction-traits, dominant-strategy, faction-win-rate]
    makes: factions
  - title: Stagger the goals
    text: Give projects different lengths so something always finishes soon.
    adds: [overlapping-goals]
    makes: one-more-turn
  - title: Shape the turn
    text: Fill each turn with interesting decisions, choose the turn order, add events and cut the busywork. If people move at the same time, add a rule for double moves.
    adds: [interesting-decisions, turn-order, double-moves, micromanagement, events, one-more-turn]
    makes: turn
  - title: Show the empire
    text: Add notifications, tooltips, an overview screen and map overlays.
    adds: [notifications, tooltips, empire-overview, map-overlays]
    makes: interface
  - title: Close the game
    text: "Set the victory conditions, then test the last third: catch-up rules, a crisis, the game's length, and a way to stop once the result is clear. In games between people, test for kingmaking too."
    adds: [victory-conditions, late-game, catch-up, kingmaking, endgame-crisis, game-length, conceding]
    makes: victory
  - title: Play the whole game
    text: Explore, expand, exploit and exterminate, turn by turn, until one empire wins.
    adds: [map, expansion, economy, tech-tree, military, rivals, factions, turn, interface, victory, four-x-arc]
    makes: four-x-game
---

A 4X game hands the player an empire of one city and a hidden map, then asks them to explore, expand, exploit and exterminate against rival empires, one turn at a time. Underneath, it is a growth engine: land becomes yields, yields buy more land, research and armies, and the lead compounds. A designer's work is mostly brakes and choices. Expansion costs, upkeep, war weariness and catch-up rules stop the snowball from deciding the game early, and the tech tree, map and rivals keep each turn full of decisions without an obvious best answer. The genre's known faults show up late in the game: too many orders per turn and a winner who is clear long before the end.
