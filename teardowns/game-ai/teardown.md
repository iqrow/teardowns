---
title: Game AI
prompt: I want to build a computer opponent that is hard to beat and fun to play against.
root: ai-opponent
assembly:
  - title: Give it senses
    text: "Decide what the AI may know: what it sees and hears now, what it remembers after contact is lost, and what the map means. Put the facts where every decision can read them."
    adds: [sensing, memory, blackboard, terrain-analysis, information-access]
    makes: knowledge
  - title: Lay the paths
    text: Build a navigation graph of the map, find routes with A*, price routes by distance, terrain and danger, and steer single units and groups along them. Decide what an agent does when its way is blocked.
    adds: [navigation-graph, pathfinding, path-cost, steering, group-movement, blocked-paths]
    makes: movement
  - title: Plan against hidden orders
    text: "Where both sides order at once, list a few whole plans for each side, predict the opponent's likely orders, score every pairing in a payoff table, and search for a mix of plans the opponent cannot easily exploit. Keep the mix close to human play where people must read it, then roll for this turn's plan."
    adds: [candidate-orders, order-prediction, payoff-matrix, equilibrium-search, mixed-strategy, prediction-layers, human-regularisation]
    makes: simultaneous-moves
  - title: Choose how it decides
    text: Pick a decision architecture, write the scores and curves it chooses with, and give search a fast copy of the rules to try orders on. Then set how often it decides again, how long it sticks with a choice, what it does after an interruption, how much chance it uses, how far it looks ahead and how much time it may spend, and add the simultaneous-move planner where both sides order at once.
    adds: [evaluation-function, forward-model, transposition-table, response-curves, decision-frequency, commitment, randomness, planning-horizon, ai-budget, simultaneous-moves, interruptions]
    makes: decision-core
  - title: Fight the battles
    text: Map where each side is strong, score places to stand, choose targets, give squads roles, set how they aim and how many may attack at once, and set when they pull back.
    adds: [influence-map, position-evaluation, target-selection, squad-coordination, retreat, attack-slots, aiming]
    makes: tactical-layer
  - title: Plan the war
    text: Choose goals and an opening, split income between economy and army, build an army that counters what scouts have seen, judge each threat, pick the moment to attack, and settle how the AI plays when it is far ahead or far behind.
    adds: [goal-selection, build-order, resource-allocation, army-composition, scouting, threat-assessment, attack-timing, score-state]
    makes: strategic-layer
  - title: Give it a character
    text: Write styles of play, bias the shared decision code toward each one, and vary the strategy from match to match so the player can plan against it but not script a win.
    adds: [archetypes, behaviour-weights, strategy-variety, predictability]
    makes: personality
  - title: Let it learn the player
    text: Infer the opponent's plan and habits, switch strategy when the evidence says the plan is failing, and keep records across matches. Watch for exploits.
    adds: [opponent-modelling, player-modelling, in-game-adaptation, cross-game-learning, exploit]
    makes: adaptation
  - title: Show its intent
    text: Telegraph attacks before they land, let agents call out what they are doing, and check that players read the AI as smart and fair.
    adds: [telegraphing, barks, illusion-of-intelligence, perceived-fairness]
    makes: legibility
  - title: Set the difficulty
    text: Build a ladder of levels from better or worse play, bonuses and handicaps, and reaction limits. Decide whether the game adjusts during play, and read the win rate at each level.
    adds: [difficulty-levels, handicaps, reaction-time, dynamic-difficulty, deliberate-mistakes, win-rate, rubber-band-loop]
    makes: difficulty
  - title: Test and tune
    text: Draw the AI's reasoning on screen, run batches of AI-versus-AI matches, rate the versions, hunt for exploits and measure what a perfect counter would win, tune the numbers and watch people play.
    adds: [debug-visualisation, ai-vs-ai, skill-rating, exploit-search, exploitability, parameter-tuning, playtesting, tuning-loop]
    makes: evaluation
  - title: Seat the opponent
    text: Run the sense, think and act loop through every layer, and put the finished opponent across the table from the player.
    adds: [knowledge, movement, decision-core, sense-think-act, tactical-layer, strategic-layer, personality, adaptation, legibility, difficulty, evaluation]
    makes: ai-opponent
---

An AI opponent is a program that plays a game against a person. It runs one loop many times a second or once a turn: it reads what it knows of the game, decides, and acts through units that must move and fight. Its decisions sit in layers. A strategic layer picks goals, the army to field and the economy to pay for it, a tactical layer runs each fight, and movement carries out the orders. Where both sides order at once, it must also predict the other side's sealed orders and mix its own plans, because a plan that never varies can be countered before it lands. The goal is the player's experience, not the win, so difficulty, personality and legibility make the AI a rival people can read, beat and want to face again, and testing against other AIs and against people finds the blind spots a player could exploit every game.
