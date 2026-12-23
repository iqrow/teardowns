---
term: "Squad coordination"
aka: [group tactics, coordinated fire, squad roles]
kind: part
plain: "The shared structure that assigns roles and synchronises units so a group can suppress, cover, flank, advance or search together."
does: "Turns independent local decisions into a readable group action without requiring every unit to share one monolithic plan."
ask: "Which roles must be filled, what order binds them, and when does an individual emergency override the group order?"
cues: ["Units occupy visible roles such as cover, suppress or advance", "A squad marker links several units to one order", "One unit waits while another moves into position"]
trouble: "Members collide for the same position, wait forever for a missing role or obey an order after it has become unsafe."
deeper: "Squad membership, role slots, shared orders, spatial coherency, progress monitoring, communication and interruption."
variants:
  - label: "Who decides"
    items:
      - id: command-leader
        name: "Team leader"
        plain: "One member of the team orders the others. Choose it when members would disagree about the plan, because the leader's word settles it. Someone must take over when the leader leaves: a Quake III bot looks for a human leader first, then takes the job itself after a random wait."
        sources:
          - work: van-waveren-quake-iii-arena-bot
            page: "Section 17.2, p. 85"
            quote: "With a single team leader, obeyed by all players, there is also no need for conflict resolution when individual players have different ideas about the organisation of the team"
          - work: id-software-quake-iii-arena-source
            page: "ai_team.c, BotTeamAI"
            url: "https://raw.githubusercontent.com/id-Software/Quake-III-Arena/master/code/game/ai_team.c"
            quote: "if (!FindHumanTeamLeader(bs)) { … bs->becometeamleader_time = FloatTime() + 5 + random() * 10; … BotAI_BotInitialChat(bs, \"iamteamleader\", NULL);"
      - id: command-central
        name: "Commander above the squads"
        plain: "A separate layer that reads the state of the match, puts agents into squads and gives each squad an objective. Choose it when several squads must share one objective-based game mode. Leave the details to the agents."
        sources:
          - work: straatman-killzone-3-bots
            page: "Section 29.3, p. 378"
            quote: "The commander monitors the state of the game mode, assigns bots to squads, and issues objectives."
          - work: straatman-killzone-3-bots
            page: "Section 29.4, p. 379"
            quote: "The squad does not micromanage each bot; bots gather information and decide how to fulfill their role."
      - id: command-shared
        name: "Invitation between agents"
        plain: "No one is in charge: an agent that wants to start a joint move invites others to join it. Halo 2 works this way. Agents whose plans clash then need a rule to settle it, which a leader would have supplied."
        sources:
          - work: verweij-multiplayer-bot-system
            page: "Section 2.3.2, p. 17"
            quote: "agents invite other agents to start a joint maneuver. Agents directly communicate to other agents, which classifies the coordination systems of FEAR and Halo 2 decentralized."
            flag: "Verweij also counts F.E.A.R. here, although its own designer describes a global coordinator that forms the squads."
      - id: command-human
        name: "Human in command"
        plain: "A person gives the orders and the agents carry them out. Choose it when command is the game itself, as in Full Spectrum Warrior, or when a human team-mate wants to lead. Agents without orders still need something to do."
        sources:
          - work: verweij-multiplayer-bot-system
            page: "Section 2.3.2, p. 17"
            quote: "coordinated behavior between the squad members is non-existent and fully controlled by the player."
          - work: van-waveren-quake-iii-arena-bot
            page: "Section 17.2, p. 85"
            quote: "The team leader can be a human or an artificial player."
  - label: "Order priority"
    items:
      - id: order-blind
        name: "Blind following"
        plain: "The order wins over everything. Choose it only where the order matters more than the agent: under it, Killzone's soldiers walk on through a grenade's danger area."
        sources:
          - work: verweij-multiplayer-bot-system
            page: "Section 3.1.5, p. 21"
            quote: "Blind following, always execute the order without regarding the environment."
          - work: verweij-multiplayer-bot-system
            page: "Section 3.1.5, p. 21"
            quote: "The individuals that were given the squad order which has the ‘blind following’ priority ignore the grenade and keep moving towards the spots designated by the squad order."
      - id: order-follow
        name: "Follow, with exceptions"
        plain: "Postpone the order in direct danger or for a pressing task, then return to it. In Quake III a bot told to escort a team-mate scores first if it has just picked up the enemy flag."
        sources:
          - work: verweij-multiplayer-bot-system
            page: "Section 3.1.5, p. 21"
            quote: "Follow orders, only postpone the execution of the order in case of direct danger"
          - work: van-waveren-quake-iii-arena-bot
            page: "Section 17.2, p. 86"
            quote: "The bot will then ignore the order for the time being and first rush back to the base to score."
          - work: van-waveren-quake-iii-arena-bot
            page: "Section 19.1, p. 90"
            quote: "A bot remembers an order and the bot will reconsider a temporarily ignored order when the pressing task is completed."
      - id: order-initiative
        name: "Own initiative first"
        plain: "Carry out the order only when no enemy is near or there is nothing else to do. Do not use it for an order that has to be done during a fight."
        sources:
          - work: verweij-multiplayer-bot-system
            page: "Section 3.1.5, p. 21"
            quote: "Non-battle initiative, only execute the order when no enemies are in the neighborhood or there is no other plan to execute."
sources:
  - work: orkin-three-states-and-a-plan
    page: "Squad Behaviors, p. 13"
    quote: "We have a global coordinator in F.E.A.R. that periodically re-clusters A.I. into squads based on proximity."
  - work: orkin-three-states-and-a-plan
    page: "Simple Squad Behaviors, p. 13"
    quote: "Simple behaviors involve laying suppression fire, sending A.I. to different positions, or A.I. following each other."
at: [-0.40, -0.22, 0.03]
---
