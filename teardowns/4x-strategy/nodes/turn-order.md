---
term: Turn order
aka: [simultaneous turns, asynchronous turns, IGOUGO, WEGO, real time with pause]
kind: knob
plain: Whether players move one after another, all at once, or in continuous time that the player can pause.
does: Sets how long players wait and how they react to each other.
ask: How long does each player wait for the others?
links:
  - {to: double-moves, rel: see also}
sources:
  - work: 2k-civ4-manual
    page: Multiplayer games
    quote: "For LAN and Internet games, you also have the choice of traditional turns or simultaneous movement."
  - work: stellaris-paradoxwikis-space-warfare
    page: Combat
    quote: "Combat in Stellaris takes place in real-time, out of the player's control save for the emergency FTL order."
variants:
  - label: Order
    items:
      - id: turn-sequential
        name: Sequential turns
        plain: "Each empire takes its whole turn in order while the others wait. It is the usual choice for one person against the computer. With several people, everyone else waits."
        sources:
          - work: age-of-wonders-quick-guide
            page: Turns
            quote: "Classic The widely used turn-based model: Players move their units and perform other actions while the other players have to wait for the player to end his turn."
          - work: 2k-civ6-manual
            page: "Turn Structure Overview"
            quote: "The standard single-player game is “turn-based,” (see below), while multiplayer games are played in “simultaneous turns.”"
      - id: turn-simultaneous
        name: Simultaneous turns
        plain: "All players give orders in the same turn, which shortens waiting in multiplayer. Choose it for games between people, live or on a daily timer, where waiting in order would take too long. Once two of them are at war, it matters who moves first and last: see Double move."
        sources:
          - work: age-of-wonders-quick-guide
            page: Turns
            quote: "Simultaneous Using this mode players can take turns at the same time. When all players have clicked \"end turn\", the turns is ended. Games played with this setting go a lot faster."
          - work: sullla-rbpb2
            page: "Part 12"
            quote: "(The order going Nakor, Speaker, Speaker, Nakor clearly wouldn’t be fair.)"
            url: "https://sullla.com/Civ4/RBPB2-12.html"
      - id: turn-hosted
        name: "Orders resolved together"
        plain: "Each player writes orders in private, and the game carries them all out at once. Choose it for play by email, since no turn has to be passed from one player to the next. Nobody can answer a move until the next turn."
        sources:
          - work: dominions-5-manual
            page: "Turn resolution sequence, p. 67"
            quote: "All players’ turn orders are resolved simultaneously when a turn is hosted."
          - work: dominions-5-manual
            page: "Playing a PBEM game"
            quote: "Because turns in Dominions 5 are resolved simultaneously, it works well in PBEM (play by email) because turns don’t have to be passed around sequentially from play to player."
      - id: turn-realtime
        name: Real time with pause
        plain: Time runs on a clock; the player can pause to give orders.
        sources:
          - work: stellaris-paradoxwikis-space-warfare
            page: Combat
            quote: "Combat in Stellaris takes place in real-time, out of the player's control save for the emergency FTL order."
          - work: stellaris-paradoxwikis-beginners-guide
            page: Basic plan for entry
            quote: "Once in-game, keep the game paused and invest some time into exploring the user interface"
at: [0.25, 0.42, 0.1]
---
