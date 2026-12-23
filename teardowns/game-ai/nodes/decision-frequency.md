---
term: Decision frequency
aka: [think rate, update interval, replan interval]
kind: knob
plain: "How often the AI rechecks evidence and selects a new action."
does: "Trades responsiveness and freshness against CPU cost and visible twitching."
ask: "What must trigger a new decision, and what can safely wait until the current action ends?"
cues: ["A timer or event marker between decision traces", "Actions that continue between thinking ticks", "A visible burst of updates after a stimulus"]
range: "Every update, on a fixed interval, once per turn, when an event arrives, or when the current action finishes."
trouble: "The AI reacts late, burns time reconsidering unchanged facts, or visibly changes its mind every update."
at: [0.24, 0.82, 0.08]
variants:
  - label: "Trigger"
    items:
      - id: think-fixed
        name: "Fixed interval"
        plain: "Decide again after a set time, such as ten times a second in Quake III. Choose it when the situation keeps changing. It wastes work on things that rarely change."
        sources:
          - work: van-waveren-quake-iii-arena-bot
            page: "Section 5, p. 22"
            quote: "Every tenth of a second the bot checks upon its status and situation and decides for the best actions to be taken."
          - work: isla-halo-2-ai
            page: "Stimulus behaviors"
            quote: "We would like to avoid the need to evaluate this impulse continually when we KNOW that no \"actor died\" event has occurred."
      - id: think-event
        name: "On an event"
        plain: "Wake the decision when something happens. Choose it for rare events, such as the death of a leader. A change that raises no event goes unnoticed."
        sources:
          - work: isla-halo-2-ai
            page: "Stimulus behaviors"
            quote: "This impulse essentially waits until an \"actor died\" event occurs, then it springs into action"
            flag: "The warning about changes that raise no event is this map's inference."
      - id: think-action-end
        name: "When the action ends"
        plain: "Choose again only when the current action has finished or failed. The Sims Medieval did this. An agent that must react to a grenade in mid-task needs a faster trigger."
        sources:
          - work: graham-utility-theory
            page: "Section 9.7"
            quote: "On The Sims Medieval, a Sim would only attempt to make a decision when their interaction queue was empty."
          - work: straatman-killzone-3-bots
            page: "Section 29.4.2, p. 382"
            quote: "the agent reruns the planner at a fixed rate and replaces the current plan if it finds one which is better"
sources:
  - work: dawe-behavior-selection-algorithms
    page: "Section 4.2"
    quote: "The central update() function, which is called each tick and is responsible for running our behavioral algorithm"
  - work: graham-utility-theory
    page: "Section 9.7"
    quote: "Once an AI agent makes a decision, they enter a cooldown stage where the weighting for remaining in that action is extremely high."
---
