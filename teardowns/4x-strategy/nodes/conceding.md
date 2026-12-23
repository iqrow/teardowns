---
term: "Calling a decided game"
aka: ["conceding", "resigning", "surrender", "mop-up", "winning early"]
kind: process
plain: "A way to stop when everyone can see who has won, before the formal victory arrives."
does: "Cuts the turns that no longer change the result."
ask: "Once the winner is clear, how many more turns must be played, and who has to agree to stop?"
trouble: "The result is known, but some players want to go on, so the game drags until something else ends it."
links:
  - {to: late-game, rel: see also}
  - {to: victory-conditions, rel: see also}
  - {to: kingmaking, rel: see also}
variants:
  - label: "Exit"
    items:
      - id: exit-concession
        name: "Concession"
        plain: "The other players agree that one has won. Choose it for games between people, where waiting for the formal win can cost months. It needs everyone still playing: in one Civilization IV game one rival offered to concede and two others wanted to go on."
        sources:
          - work: sullla-rbpb2
            page: "Part 12"
            quote: "Conceding when the game is clearly over is a very common aspect of multiplayer. There’s no sense in making the other players waste hours (or in this case, months) when the outcome is already clear."
            url: "https://sullla.com/Civ4/RBPB2-12.html"
          - work: sullla-rbpb2
            page: "Part 12"
            quote: "At this point Nakor was willing to concede the game and grant us a victory (which was fine with us!) but slaze of Inca and Korea were still interested in continuing."
            url: "https://sullla.com/Civ4/RBPB2-12.html"
      - id: exit-double
        name: "Runaway lead"
        plain: "In Old World, the game ends when the leader has twice the score of the next empire and more than half the points needed to win. Choose it against the computer, where nobody can agree to concede. Without the second condition, an early lead of 8 to 4 would end the game."
        sources:
          - work: soren-johnson-old-world-the-end
            quote: "Victory points also handle the opposite situation, where the player starts to dominate, via double victory, which triggers when the player doubles the score of the next closest AI. Double victory helps Old World avoid the worst of a common problem once victory is certain but the player still needs to push End Turn fifty more times."
            flag: "the advice on when to choose it is inferred"
          - work: old-world-manual
            page: "Winning the Game, p. 17"
            quote: "having more VPs than half the total amount needed, and having twice as many VPs as the Nation in second place (Double Victory)"
            flag: "the example of 8 to 4 is worked from this rule"
      - id: exit-limit
        name: "Turn limit"
        plain: "The highest score wins on a fixed turn. Choose it when players must know how long the game will take. A known end also lets a player who cannot win choose who does: see Kingmaking."
        sources:
          - work: endless-legend-manual
            page: "Winning conditions"
            quote: "This victory will be given to the faction with the highest score after a fixed number of turns."
          - work: costikyan-davidson-tabletop
            page: "Lewis Pulsipher, The Three Player Problem, p. 3"
            quote: "Perpetual stalemate is no longer possible. But it is frequently possible for one player (call him “A”), if he believes he will lose and cannot catch up in the remaining duration of the game, to determine which other player wins."
            copy: true
sources:
  - work: explorminate-end-game-follies
    page: "The End Game and Its Follies"
    quote: "most games are decided well before the end game takes place. It’s simply a matter of sticking with it to conclude the game."
  - work: sullla-rbpb2
    page: "Part 13"
    quote: "In retrospect, I wish that we had all accepted Nakor’s proposal to end the game a couple turns earlier."
    url: "https://sullla.com/Civ4/RBPB2-13.html"
at: [0.1, -0.1, 0.02]
---
