---
term: "Captured city"
aka: ["raze or keep", "annex or puppet", "conquered city", "occupation"]
kind: process
plain: "What the winner does with a city once a unit walks in: run it, leave it to govern itself, burn it or give it back."
does: "Turns a won battle into growth or into a bill. The city brings land and citizens, and also upkeep, unrest and a new border to hold."
ask: "What will this city earn once its upkeep, its unrest and its garrison are paid?"
cues: ["A choice box as the unit enters the city", "Turns of resistance counted on a city just taken"]
trouble: "The army wins and the treasury fails: upkeep rises for several new cities at once and research stops."
links:
  - {to: expansion-brake, rel: see also}
  - {to: upkeep, rel: raises}
variants:
  - label: "Fate"
    items:
      - id: fate-keep
        name: "Keep and govern"
        plain: "Install a governor and run the city as your own. Choose it when income can carry one more city and you need to decide what the city builds. It starts as a cost: in Civilization IV a city in resistance makes nothing. One team that went from five cities to eight through a war could hardly pay for research."
        sources:
          - work: 2k-civ4-manual
            page: "Effects of Resistance"
            quote: "If a city is in resistance, its population refuses to work. Thus the city produces no food, production, or commerce for the duration of the resistance."
          - work: 2k-civ5-manual
            page: "Annexing the City"
            quote: "You have total control over the city, just as if you had constructed the city yourself."
          - work: sullla-rbpb2
            page: "Part 7"
            quote: "On Turn 124, we were making a mere 11 gold/turn at 0% science! … Rather, we were simply suffering from very high costs as a result of our military expansion. Ideally, we would have increased in size gradually, rather than making this abrupt leap from five to eight cities."
            url: "https://sullla.com/Civ4/RBPB2-7.html"
      - id: fate-puppet
        name: "Puppet"
        plain: "Take the city's research and wealth and let it choose its own buildings. Choose it when your citizens' happiness cannot bear a full annexation, since a puppet can be annexed later. It is the wrong choice when you need the city to make troops: a puppet builds none."
        sources:
          - work: 2k-civ5-manual
            page: "Making the City a Puppet"
            quote: "If you make the conquered city a puppet, you gain the benefit of the city’s research and its output of wealth, while taking a much smaller hit to your citizens’ happiness. However, you do not control the city’s production. It makes the buildings it chooses and it creates no new units or wonders at all."
          - work: 2k-civ5-manual
            page: "Making the City a Puppet"
            quote: "You can annex a puppet city at any time."
      - id: fate-raze
        name: "Raze"
        plain: "Destroy the city. Choose it when the upkeep would cost more than you can pay, or when the enemy is likely to take the city back. It is final, and other empires may hold it against you: in the Civilization VI manual at release, it triples the warmonger score. Capitals cannot be razed there."
        sources:
          - work: sullla-rbpb2
            page: "Part 9"
            quote: "By attacking a little later on, we could each KEEP the Ottoman cities we capture, partition the territory down the middle, and not have to raze most of them because of costs."
            url: "https://sullla.com/Civ4/RBPB2-9.html"
          - work: sullla-rbpb2
            page: "Part 10"
            quote: "plako really should have razed this city, because they don’t know if they can hold it."
            url: "https://sullla.com/Civ4/RBPB2-10.html"
          - work: 2k-civ6-manual
            page: "Destroying the City"
            quote: "Destroying a city, while it may make you feel good, can have dramatic diplomatic consequences. Your warmongering score is tripled with other civs if you raze a city"
          - work: 2k-civ6-manual
            page: "Indestructible Cities"
            quote: "capital cities cannot be destroyed by anyone"
      - id: fate-liberate
        name: "Liberate"
        plain: "Give the city back to its first owner. Choose it when that owner's support is worth more than the city: in the original Civilization V rules, a liberated city-state always votes for you in the United Nations. You get no land and no output."
        sources:
          - work: 2k-civ5-manual
            page: "Liberation"
            quote: "If you take a city-state that has been captured by another civilization, you have the choice to annex the city-state, make it a puppet, or liberate it."
          - work: 2k-civ5-manual
            page: "Who Votes?"
            quote: "City-States vote for the civilization with the best relations, unless they’ve been liberated, in which case they vote for their liberator."
sources:
  - work: 2k-civ5-manual
    page: "Conquering a City"
    quote: "When your unit enters an enemy city, you have three choices: you can destroy the city, you can annex it and make it part of your empire, or you can make it into a puppet state. Each has its own benefits and costs."
  - work: 2k-civ4-manual
    page: "Capturing Cities"
    quote: "When you capture an enemy city you have the option of destroying the city or installing a new governor."
  - work: sullla-rbpb2
    page: "Part 7"
    quote: "Because the end of the war with Jowy left us with three new cities simultaneously, we’re hurting right now on maintenance costs."
    url: "https://sullla.com/Civ4/RBPB2-7.html"
at: [-0.42, 0.13, 0.25]
---
