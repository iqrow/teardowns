---
term: Fog of war
aka: [black map, unexplored territory, shroud]
kind: part
plain: The parts of the map a player has never seen, and the parts no unit of theirs can see now.
does: Turns the map into something to discover and hides rival moves.
ask: What does the player know now, and what is a guess from old information?
cues: [Black areas that were never explored, Greyed tiles that show what was last seen]
links:
  - {to: war-timing, rel: see also}
variants:
  - label: "Way to know"
    items:
      - id: know-sight
        name: "Units in sight"
        plain: "A unit or building shows what stands near it now. Choose it when you need exact positions, such as an army on the border. The picture goes stale when the unit leaves."
        sources:
          - work: hegemony-manual
            page: "Fog of War"
            quote: "obscures the current state of anything which is not within view of a friendly unit or building."
            flag: "the advice on when to choose it is inferred"
      - id: know-statistics
        name: "Public rankings"
        plain: "A demographics screen compares your army, output and size with the best, worst and average empire. Choose it to notice that someone is arming before you see a soldier. It does not say where the army is. Civilization IV also has a power chart: one team worked back from it to a list of its neighbours' units."
        sources:
          - work: 2k-civ5-manual
            page: "Demographics Screen"
            quote: "It allows you to compare your civ with others as well, showing your ranking, as well as the average, best and worst scores in each categories."
          - work: sullla-rbpb2
            page: "Part 4"
            quote: "This was the Power chart at the time: … the summary after working the numbers suggests"
            url: "https://sullla.com/Civ4/RBPB2-4.html"
          - work: sullla-rbpb2
            page: "Part 4"
            quote: "Knowing not just a general “Power rating”, but more or less exactly what units our neighbors were packing obviously was a huge help in terms of our overall planning."
            url: "https://sullla.com/Civ4/RBPB2-4.html"
sources:
  - work: 2k-civ5-manual
    page: The World
    quote: "until you explore the world, it’s hidden in the “fog of war.”"
  - work: hegemony-manual
    page: Fog of War
    quote: "obscures the current state of anything which is not within view of a friendly unit or building."
at: [0.51, 0.05, 0.02]
---
