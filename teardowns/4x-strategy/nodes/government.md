---
term: "Government and policies"
aka: ["civics", "social policies", "policy cards", "laws"]
kind: knob
plain: "The empire-wide rules a player adopts, such as a form of government, a labour law or a policy card. Each one shifts what cities and armies are good at."
does: "Lets one empire change its character for war, growth or trade without founding a new city."
ask: "Which rule fits what the empire must do next, and what does it cost to change?"
cues: ["A screen of laws or policy cards in columns", "A count of anarchy turns after a change"]
trouble: "Players leave the starting rules in place, so a strong rule sits unused while cities stay small or unhappy."
links:
  - {to: yields, rel: raises}
  - {to: city-growth, rel: see also}
variants:
  - label: "How it changes"
    items:
      - id: gov-revolution
        name: "Revolution"
        plain: "Any unlocked rule can replace another, at the price of some turns of anarchy and a wait before the next change. Choose it when players should be able to turn the empire to war or growth, but not every turn. Anarchy stops production and cuts income, so a change in the middle of a crisis hurts most. A Civilization IV leader with the Spiritual trait skips it."
        sources:
          - work: 2k-civ4-manual
            page: "Revolution and Anarchy"
            quote: "Your civilization may undergo a number of turns of “anarchy,” during which chaos will reign: your citizens will cease gathering food, treasure, and production materials, cities will halt production, and your income may well plummet precipitously."
          - work: 2k-civ4-manual
            page: "Delay Period"
            quote: "Your citizens can only endure so much change – once you have changed civics you must wait a few turns before you can change them again."
            flag: "the advice on when to choose it is inferred from this rule"
          - work: 2k-civ4-manual
            page: "Leader Traits"
            quote: "Spiritual Effect: No anarchy Construct at 1/2 Production Cost: Temples"
      - id: gov-tree
        name: "Policy tree"
        plain: "Culture buys policies one after another, and each costs more than the last. Choose it when picks should add up to a lasting identity. It answers a sudden war poorly, because the next pick waits for more culture."
        sources:
          - work: 2k-civ5-manual
            page: "Acquiring Social Policies"
            quote: "You acquire social policies based upon the total amount of culture produced by all of your cities."
          - work: 2k-civ5-manual
            page: "Acquiring Social Policies"
            quote: "During play, the cost of each Policy increases with the more you adopt."
            flag: "the advice on when to choose it is inferred from this rule"
      - id: gov-slots
        name: "Slots and cards"
        plain: "The government sets how many slots of each type there are, and policy cards fill them. Choose it when players should adjust often: in Civilization VI a change is free when a new civic unlocks a card or a government, and costs gold at other times. Going back to a government used before brings anarchy. It rewards planning: a player can swap cards some turns before a war to build its army."
        sources:
          - work: 2k-civ6-manual
            page: "Gaining Social Policies"
            quote: "Any time a new Government or Policy is unlocked from the Civics tree, you will have the opportunity to re-slot or change your Government for free"
            flag: "the advice on when to choose it is inferred"
          - work: 2k-civ6-manual
            page: "Governments"
            quote: "You may change governments at any time, but it is free on the turn where you have unlocked a civic … Any other turn, you will have to pay a gold cost"
          - work: 2k-civ6-manual
            page: "Governments"
            quote: "If you choose to revert to a government you had previously activated, your city will incur Anarchy, losing all yields and government bonuses for a number of turns"
          - work: theahura-timing-push
            quote: "About ten turns before unlocking legions, change your cards."
            flag: "Civilization VI; the author writes under a pen name"
sources:
  - work: 2k-civ6-manual
    page: "Governments"
    quote: "Governments let you customize your civilization to match your play style. They offer different combinations of slots that hold different types of Social Policies, as well as offer distinct bonuses."
  - work: sullla-rbpb2
    page: "Part 7"
    quote: "The fact that so many other teams weren’t taking advantage of civics like Hereditary Rule and Organized Religion was a major weakness in their gameplay."
    url: "https://sullla.com/Civ4/RBPB2-7.html"
at: [0.72, -0.06, 0.02]
---
