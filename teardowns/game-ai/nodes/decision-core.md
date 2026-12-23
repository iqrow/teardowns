---
term: Decision-making architecture
aka: [AI architecture, behaviour selection, behaviour system, behavior system]
kind: part
plain: "The structure that turns the AI's knowledge and goals into a next action."
does: "Balances reactivity, authorial control, adaptability, clarity and computational cost instead of treating one algorithm as universally best."
ask: "What structure selects actions here, and what does it make easy or difficult to tune?"
cues: ["A graph, tree, score table, plan chain, rule list or learned network in a debug view", "A visible decision trace that names the selected action", "Different actions selected when the same evidence changes"]
trouble: "The structure is hard to inspect, cannot express a needed choice, or produces valid actions that look foolish to the player."
children: [evaluation-function, forward-model, transposition-table, response-curves, decision-frequency, commitment, randomness, planning-horizon, ai-budget, simultaneous-moves, interruptions]
variants:
  - label: Architecture
    items:
      - id: arch-fsm
        name: Finite-state machine
        plain: "A graph of discrete states with conditional transitions between them, optionally nested as a hierarchical state machine. Choose it for a behaviour with a handful of states. With dozens of states, each new one is hard to connect."
        why: "It counts as an FSM when one current state and its transition conditions organise the behaviour."
        sources:
          - work: yannakakis-togelius-ai-and-games
            page: "ch. 2, pp. 33-34"
            quote: "The FSM can only be in one state at a time; the current state can change to another if the condition in the corresponding transition is fulfilled."
          - work: dawe-behavior-selection-algorithms
            page: "Section 4.3"
            quote: "if you’re nearing the end of development and your FSM is already complicated with 10, 20, or 30 existing states, then fitting your new state into the existing structure can be extremely difficult and error-prone."
      - id: arch-behaviour-tree
        name: Behaviour tree
        plain: "A tree of behaviours whose sequences, selectors and decorators choose or compose tasks. Choose it when behaviours will be added and removed throughout the project. Behaviours store no state, so one that must seem to remember needs care: an agent that has just run away may walk straight back into the fight."
        why: "It counts as a behaviour tree when traversal through behaviour nodes determines the active task rather than a state graph."
        sources:
          - work: yannakakis-togelius-ai-and-games
            page: "ch. 2, pp. 34-35"
            quote: "The strength of BTs compared to FSMs is their modularity: if designed well, they can yield complex behaviors composed of simple tasks."
          - work: dawe-behavior-selection-algorithms
            page: "Section 4.4"
            quote: "adding or removing behaviors from a character’s behavior tree do not affect the running of the rest of the tree."
          - work: dawe-behavior-selection-algorithms
            page: "Section 4.4"
            quote: "Since behaviors themselves are stateless, care must be taken when creating behaviors that appear to apply memory. … Once well away from the area, the “run away” behavior may stop executing, and the highest-priority behavior that takes over could take the citizen back into the combat area"
      - id: arch-utility
        name: Utility system
        plain: "A scorer that rates available options against several considerations and selects a high-utility action. Choose it when there are many possible actions, and either no single right answer or a large number of competing inputs. Where the design needs one exact act at one exact moment, a script has to override the scores."
        why: "It counts as utility when comparable scores rank options, even if the considerations are authored rules or learned values."
        sources:
          - work: yannakakis-togelius-ai-and-games
            page: "ch. 2, p. 37"
            quote: "utility-based AI architectures examine all available options, assign a utility to them and select the option that is most appropriate (highest utility)."
          - work: dawe-behavior-selection-algorithms
            page: "Section 4.5"
            quote: "there are many possible actions, and either there isn’t a single “right” answer or the selection of a preferable action might be based on a large number of competing inputs."
          - work: dawe-behavior-selection-algorithms
            page: "Section 4.5"
            quote: "if your design calls for specific behaviors at very certain moments, you must make a point to override the utility calculations with more scripted actions."
      - id: arch-goap
        name: Goal-oriented action planning
        plain: "A planner that searches actions with preconditions and effects to reach a chosen goal. Choose it when agents should find their own way to a goal. It is wrong for a staged scene: the plan can be valid and still spoil the moment."
        why: "It counts as GOAP when a goal and symbolic action model produce a sequence rather than a hand-written path through behaviours."
        sources:
          - work: dawe-behavior-selection-algorithms
            page: "Section 4.6"
            quote: "GOAP allows an AI system … to create its own approaches to solving problems by being provided with a description of how the game world works—that is, a list of the actions that are possible, the requirements before each action can be used (called “preconditions”), and the effects of the action."
          - work: dawe-behavior-selection-algorithms
            page: "Section 4.6"
            quote: "creating plans that, while valid for achieving the character’s goals, do not achieve the broader goals of creating immersive and engaging experiences"
      - id: arch-htn
        name: Hierarchical task network
        plain: "A planner that decomposes a high-level task into methods and primitive actions. Choose it when designers want to say what a good plan looks like. It never finds a plan that nobody wrote a method for."
        why: "It counts as HTN when compound tasks are repeatedly decomposed according to methods and world-state conditions."
        sources:
          - work: dawe-behavior-selection-algorithms
            page: "Section 4.7"
            quote: "HTN works by starting with the initial world state and a root task representing the problem we are looking to solve. This high-level task is then decomposed into smaller and smaller tasks until we end up with a plan of tasks we can execute to solve our problem."
          - work: dawe-behavior-selection-algorithms
            page: "Section 4.7"
            quote: "While this allows the designer to be very expressive in the behavior they are trying to achieve, it removes the NPC’s ability to build plans that the designer might not have thought of."
      - id: arch-rules
        name: Rule-based script
        plain: "A set of authored if-then rules that maps conditions to actions or priorities. Choose it when decisions must be fast. It looks no further than the present state, so an opponent that searches ahead can beat it."
        why: "It counts as rule-based when explicit conditions and responses are the primary representation, whatever language or editor stores them."
        sources:
          - work: yannakakis-togelius-ai-and-games
            page: "ch. 1, p. 11"
            quote: "NPC behaviors were scripted or relied on simple rules, partly because of the primitive state of AI research, but perhaps even more because of the primitive hardware of the time."
          - work: bourg-ai-game-developers
            page: "Book excerpt, Fighting Game Strike Prediction"
            url: "https://www.gamedeveloper.com/programming/book-excerpt-ai-for-game-developers"
            quote: "To achieve this, we're going to implement a rule-based system with a learning capability. We will achieve this learning by weighting each rule to reinforce some while suppressing others."
          - work: churchill-rts-combat-search
            page: "Section 3.1"
            quote: "Their main advantage is computation speed, but they often lack foresight, which makes them vulnerable against search-based methods"
      - id: arch-search
        name: Game-tree search
        plain: "A search through possible future game states, including minimax with alpha-beta pruning, Monte Carlo tree search, and variants that branch on both sides' orders at once. It needs a forward model that runs far faster than the game, so choose it for board games and fast simulations first. Without a forward model, exact or approximate, it is not an option."
        why: "It counts as game-tree search when the controller explores future action branches rather than only evaluating the current state."
        sources:
          - work: yannakakis-togelius-ai-and-games
            page: "ch. 2, pp. 42-46"
            quote: "The core loop of the Minimax algorithm alternates between player 1 and player 2—such as the white and black player in Chess—named the min and the max player. For each player, all possible moves are explored."
          - work: yannakakis-togelius-ai-and-games
            page: "ch. 2, p. 45"
            quote: "The core loop of the MCTS algorithm can be divided into four steps: Selection, Expansion (the first two steps are also known as tree policy), Simulation and Back-propagation. The steps are also depicted in Fig. 2.7."
          - work: tak-mcts-simultaneous-move
            page: "Abstract, p. 1"
            quote: "The extension to simultaneous move games, where all players choose moves simultaneously each turn, is non-trivial due to the complexity of this class of games."
          - work: yannakakis-togelius-ai-and-games
            page: "ch. 3, Section 3.2.2.2"
            quote: "Having a forward model of the game is necessary in order to be able to use any tree search-based approaches to playing a game"
          - work: yannakakis-togelius-ai-and-games
            page: "ch. 3, Section 3.2.2.2"
            quote: "one would generally need to be able to simulate gameplay at least a thousand times faster than real-time"
      - id: arch-case-based
        name: Case-based planning
        plain: "A planner that retrieves plans learned from human demonstrations and adapts them through a dependency graph."
        why: "It counts as case-based when reuse and adaptation of stored plans organise the decision rather than only generating a plan from scratch."
        sources:
          - work: ontanon-darmok2
            page: "Abstract, p. 1"
            quote: "One of the main bottlenecks in deploying case-based planning systems is authoring the case-base of plans. In this paper we will present a collection of algorithms that can be used to automatically learn plans from human demonstrations."
          - work: ontanon-darmok2
            page: "Abstract, p. 1"
            quote: "Our algorithms are based on the basic idea of a plan dependency graph, which is a graph that captures the dependencies among actions in a plan."
          - work: ontanon-darmok-plan-adaptation
            page: "Abstract, p. 1"
            quote: "when a plan is retrieved, a plan dependency graph is inferred to capture the relations between actions in the plan. The plan is then adapted in real-time using its plan dependency graph."
      - id: arch-learned
        name: Learned policy
        plain: "A policy learned from examples, rewards or demonstrations that maps state information to actions. Learning from rewards needs a game that runs much faster than people play it. A learned policy is a poor fit where designers must control exactly what the opponent does."
        why: "It counts as learned when the policy parameters come from training data or interaction rather than only hand-authored decision rules."
        sources:
          - work: yannakakis-togelius-ai-and-games
            page: "ch. 2, pp. 71-72"
            quote: "In reinforcement learning, samples of good behavior are usually not available (as in supervised learning); instead, similarly to evolutionary (reinforcement) learning, the training signal of the algorithm is provided by the environment based on how an agent is interacting with it."
          - work: yannakakis-togelius-ai-and-games
            page: "ch. 3, Section 3.2.2.2"
            quote: "If the game cannot be sped up significantly beyond the pace at which it is naturally played, it is going to take the algorithm a very long time to learn to play."
          - work: dill-what-is-game-ai
            page: "p. 5"
            quote: "If we relinquish that control to a machine learning algorithm, it becomes much more difficult to ensure that we get the results we want."
sources:
  - work: dawe-behavior-selection-algorithms
    page: "Section 4.1"
    quote: "While each of these example AIs may follow the Sense–Think–Act cycle, the “think” part of that cycle is ill-defined. There are a variety of algorithms to choose from, and each is appropriate for different uses."
  - work: yannakakis-togelius-ai-and-games
    page: "ch. 2, p. 32"
    quote: "Finite state machines, behavior trees and utility-based AI are ad-hoc behavior authoring methods that have traditionally dominated the control of non-player characters in games."
---
