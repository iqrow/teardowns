---
term: "Hurrying production"
aka: ["rush buying", "whipping", "chopping", "buyout", "finish it now"]
kind: knob
plain: "Paying something other than time to finish a unit or building early."
does: "Lets a city answer a threat or win a race at once or by the next turn, at a price it feels later."
ask: "What does finishing now save, and what does the price take away later?"
cues: ["A finish-now button with a price beside the item", "City size dropping as a unit appears"]
trouble: "Every city is whipped small, unhappy citizens stop working, and the emergency is paid for long after it ends."
links:
  - {to: build-queue, rel: controls}
  - {to: city-growth, rel: see also}
variants:
  - label: "Price"
    items:
      - id: hurry-population
        name: "Citizens"
        plain: "Sacrifice some of the city's population to finish the item. Choose it when the item matters more this turn than the tiles those citizens would work, as when defenders are needed under attack. Repeated use leaves the city unhappy: one team that did it 23 times in about a dozen turns needed a special civic to keep its cities working."
        sources:
          - work: 2k-civ4-manual
            page: "Civics List, Slavery"
            quote: "Can sacrifice population to complete building/unit production in a city."
          - work: sullla-rbpb2
            page: "Part 6"
            quote: "We whipped our cities 23 times during the dozen turns of the invasion, pulling some 700-800 total shields in the process."
            url: "https://sullla.com/Civ4/RBPB2-6.html"
          - work: sullla-rbpb2
            page: "Part 6"
            quote: "Without being in HR civic, our cities would be paralyzed with unhappiness, crippled and unable to work any tiles."
            url: "https://sullla.com/Civ4/RBPB2-6.html"
      - id: hurry-gold
        name: "Gold"
        plain: "Pay money to finish the item. Choose it when the treasury is full and the item is nearly done: in Endless Legend the price falls as the work progresses. The same gold is wanted for research and for the army."
        sources:
          - work: endless-legend-manual
            page: "Buying out"
            quote: "The closer to completion the construction is, the less Dust it will cost you."
          - work: 2k-civ4-manual
            page: "City Commerce"
            quote: "You expend your income in a variety of ways: to support military units, to hurry production of units (under certain civics), to purchase items from other civilizations and so forth, and a large portion of your income is spent on technology research."
      - id: hurry-forest
        name: "Forests"
        plain: "Cut down a forest near the city for a one-time gift of production. Choose it early, to get ahead while cities are small, or to win a race for a wonder. The forest is gone afterwards."
        sources:
          - work: sullla-rbpb2
            page: "Part 3"
            quote: "In the first 35 turns of the game, we put ourselves into an excellent position through aggressive use of Fast Worker forest chops."
            url: "https://sullla.com/Civ4/RBPB2-3.html"
          - work: sullla-rbpb2
            page: "Part 7"
            quote: "This allowed us to knock out the wonder from start to finish in ten turns, making use of a double-whip and four forest chops."
            url: "https://sullla.com/Civ4/RBPB2-7.html"
          - work: 2k-civ4-manual
            page: "Worker Action Icons, Action List"
            quote: "Chop Down a Forest: Remove the forest."
sources:
  - work: 2k-civ4-manual
    page: "City Management Menu"
    quote: "The button on the left requires the Slavery civic and sacrifices some of the city’s population to complete production. The button on the right requires the Universal Suffrage civic and requires the expenditure of gold to hurry production."
  - work: endless-legend-manual
    page: "Buying out"
    quote: "When you need to hurry a construction, or do not know how to spend your Dust, you can ”Buyout” a construction to complete it on the next turn."
at: [-0.12, -0.225, 0.02]
---
