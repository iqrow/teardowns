---
term: "Interrupts and resumption"
aka: [suspend and resume, goal stack, behaviour interrupt, abort, interruption]
kind: process
plain: "What the AI does with its current task when something more urgent comes up: drop it and choose again, put it on hold, or finish it first."
does: "Lets an agent react to danger or to an obstacle and still get its job done."
ask: "When the urgent thing is over, should the agent go back to the old task, and is that task still worth doing?"
cues: ["An agent breaks off, deals with a threat and returns to its errand", "A debug view with a suspended action below the active one", "An action that runs to its end while an alarm sounds"]
trouble: "The agent forgets its errand, returns to one that no longer makes sense, or repeats the same detour for ever."
at: [0.0, 0.3, 0.08]
links:
  - {to: commitment, rel: see also}
  - {to: decision-frequency, rel: see also}
  - {to: squad-coordination, rel: see also}
  - {to: blocked-paths, rel: see also}
variants:
  - label: "After the interrupt"
    items:
      - id: interrupt-rechoose
        name: "Choose again"
        plain: "Drop the task and switch at once when a better option opens up. A behaviour tree works this way when it checks a priority list again on every update, as Halo 2's usually does. An errand with several steps then needs its progress stored outside the behaviour, because a dropped behaviour loses its state."
        sources:
          - work: isla-halo-2-ai
            page: "prioritized-list"
            quote: "The first one that can run, does, but higher-priority siblings can always interrupt the winner on subsequent ticks."
          - work: isla-halo-2-ai
            page: "prioritized-list"
            quote: "Whichever we choose, when a better option opens up, we immediately switch to it."
          - work: dawe-behavior-selection-algorithms
            page: "Section 4.4"
            quote: "Since behaviors themselves are stateless, care must be taken when creating behaviors that appear to apply memory."
      - id: interrupt-resume
        name: "Suspend and resume"
        plain: "Put the task on hold, deal with the interruption, then return to the task. Choose it for short errands on the way to a longer goal. Test the old task again on return, because the reason for it may have gone."
        sources:
          - work: booth-left-4-dead-ai
            page: "p. 40, Action Transitions"
            quote: "Put the current Action “on hold” (bury it) and enter NextAction."
          - work: booth-left-4-dead-ai
            page: "p. 39"
            quote: "Executed when Action resumes after being suspended • Can return a transition (perhaps Action is no longer valid)"
          - work: van-waveren-quake-iii-arena-bot
            page: "Section 15, p. 76"
            quote: "As soon as the bot picked up the nearby item or recovered its breath while swimming, the bot will continue with the long term goal"
      - id: interrupt-goal-stack
        name: "Goal stack"
        plain: "Keep every unfinished goal on a stack and complete the newest first. Choose it when one errand uncovers another: the button for a gate lies behind a second gate. Without that memory the agent can run between the two for ever."
        sources:
          - work: van-waveren-quake-iii-arena-bot
            page: "Section 14.2, p. 74"
            quote: "The bot will need some kind of memory that stacks up the goals the bot went for, so it can complete them in reversed order. The Quake III Arena bot uses a goal stack for this purpose."
          - work: van-waveren-quake-iii-arena-bot
            page: "Section 14.2, p. 74"
            quote: "If the bot continues like this, it will loop forever and never retrieve the item."
      - id: interrupt-lock
        name: "Finish first"
        plain: "Hold the interruption until the current action ends. Choose it when the agent keeps flipping between two near-equal actions. It is dangerous for long tasks: under Killzone's ‘blind following’ orders an agent walks on through a grenade's danger area."
        sources:
          - work: graham-utility-theory
            page: "Section 9.7"
            quote: "Another solution is to stall making another decision—either for a period of time or until such time as the current action is finished."
          - work: verweij-multiplayer-bot-system
            page: "Section 3.1.5, p. 21"
            quote: "The individuals that were given the squad order which has the ‘blind following’ priority ignore the grenade and keep moving towards the spots designated by the squad order."
sources:
  - work: straatman-killzone-3-bots
    page: "Section 29.4.2, p. 382"
    quote: "if the AI is in the process of healing a buddy when it replans, and it discovers that there is a grenade nearby, it will abort the heal in favor of a self-preservation branch (such as fleeing from the grenade)."
  - work: dawe-behavior-selection-algorithms
    page: "Section 4.3"
    quote: "The first time we enter the nested Watch Building state machine, the history state indicates the initial state, but from then on it indicates the most recent active state of that state machine."
---
