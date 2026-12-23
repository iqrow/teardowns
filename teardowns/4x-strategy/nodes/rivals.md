---
term: Rival empires
aka: [opponents, AI players, the other civs]
kind: part
plain: The other empires on the map, controlled by the computer or by other people.
does: "Make the map a contest: every choice is made against someone."
ask: Do the rivals act like players with goals the player can read?
cues: [Rival leader portraits, Their borders and units on the map]
children: [ai-opponent, diplomacy, absent-players]
variants:
  - label: Opponents
    items:
      - id: opp-ai
        name: Computer opponents
        plain: "A single-player game can place several AI empires around the human player. Choose it when the game should be played around one person. Most people hate it when the computer turns on them because they are close to winning, though they accept it from other people."
        sources:
          - work: 2k-civ4-manual
            page: The Players Menu
            quote: "AI: To be played by an artificial intelligence (standard in a single-player game)."
          - work: soren-johnson-old-world-the-end
            quote: "a single-player 4X always orbits the human"
          - work: soren-johnson-old-world-the-end
            quote: "in a free-for-all multiplayer game, no one would find it unusual for the losing players to gang up on the leader (including by former allies) to stop that player from winning. On the other hand, most people hate it when the AIs automatically declare war on the human as the player gets close to winning."
      - id: opp-online
        name: Online multiplayer
        plain: "Human rivals play over a LAN or the Internet, using traditional or simultaneous turns. Expect a harder defence: in one Civilization IV game a team burned its cities' population 23 times to hold an invasion."
        sources:
          - work: 2k-civ4-manual
            page: Multiplayer Games
            quote: "For LAN and Internet games, you also have the choice of traditional turns or simultaneous movement."
          - work: sullla-rbpb2
            page: "Part 6"
            quote: "We whipped our cities 23 times during the dozen turns of the invasion, pulling some 700-800 total shields in the process."
            url: "https://sullla.com/Civ4/RBPB2-6.html"
          - work: sullla-rbpb2
            page: "Part 6"
            quote: "This is why it’s so difficult to invade other human players in online games: the AI won’t do this. But people will!"
            url: "https://sullla.com/Civ4/RBPB2-6.html"
      - id: opp-hotseat
        name: Hotseat
        plain: Several people share one computer and take turns at it.
        sources:
          - work: 2k-civ4-manual
            page: Multiplayer
            quote: "In a multiplayer game, you play against one or more human players.You may do so by taking turns at one computer"
      - id: opp-turn-a-day
        name: "Turn a day"
        plain: "Players log in, or send a file by email, when it suits them, and the turn moves on when everyone has played or a daily timer runs out. Choose it when the players cannot be online together. At one turn a day, 250 turns take more than eight months, so plan for people who leave: see Absent players."
        sources:
          - work: dominions-5-manual
            page: "Playing a PBEM game"
            quote: "Because turns in Dominions 5 are resolved simultaneously, it works well in PBEM (play by email) because turns don’t have to be passed around sequentially from play to player."
          - work: sullla-rbpb2
            page: "Part 12"
            quote: "There’s no sense in making the other players waste hours (or in this case, months) when the outcome is already clear."
            url: "https://sullla.com/Civ4/RBPB2-12.html"
          - work: gamewatcher-civ5-turn-modes
            quote: "allows players to connect, take their turn, disconnect, and come back later"
          - work: sullla-rbpb2
            page: "Part 1"
            quote: "We ended up with the following key settings: … 24 hour Pitboss turn timer"
            url: "https://sullla.com/Civ4/RBPB2-1.html"
sources:
  - work: 2k-civ6-manual
    page: About Civilization VI
    quote: "competing world leaders who will pursue their own agendas based on their historical traits"
  - work: 2k-civ4-manual
    page: Multiplayer Games
    quote: "Multiplayer games allow you to test your skills against real, live human opponents"
at: [0.6, 1.22, 0.05]
---
