---
term: City growth
aka: [population growth, food surplus]
kind: process
plain: A city stores its surplus food until it gains a citizen, and each citizen works one more tile.
does: "Is the city-level growth engine: more citizens work more tiles and make more yields."
ask: How many turns until the next citizen, and which tile will that citizen work?
cues: [Turns-to-grow on the city banner, A food bar filling toward the next citizen]
pattern: pattern-boosting-engine
links:
  - {to: government, rel: see also}
variants:
  - label: "Limit"
    items:
      - id: limit-happiness
        name: "Happiness"
        plain: "In Civilization IV, each citizen adds unhappiness, and citizens past the limit eat but refuse to work. Fix it first when citizens stand idle: add temples or luxury goods, or station troops under a rule that rewards them. Growing past the limit only adds mouths."
        sources:
          - work: 2k-civ4-manual
            page: "Happiness Display"
            quote: "Unhappy citizens eat food just like regular ones, but they refuse to do any work and contribute nothing to your civilization."
          - work: sullla-rbpb2
            page: "Part 6"
            quote: "Hereditary Rule was a lifesaver here, allowing us to stack our military units inside those heavily-whipped cities and keep them growing upwards."
            url: "https://sullla.com/Civ4/RBPB2-6.html"
      - id: limit-health
        name: "Health"
        plain: "In Civilization IV, each point of ill health past the limit costs one more food. Fix it when ill health passes health: fresh water, aqueducts and varied food help. A city pushed too far begins to starve."
        sources:
          - work: 2k-civ4-manual
            page: "Health Display"
            quote: "A city with more unhealthiness than health requires one additional food point for each unhealthy face beyond the health limit."
          - work: 2k-civ4-manual
            page: "Health Display"
            quote: "Cities receive health from being constructed on fresh water, from certain buildings like aqueducts and hospitals, and from health resources like wheat and cows."
          - work: 2k-civ4-manual
            page: "Health Display"
            quote: "cities that are too unhealthy will not have enough food to support them and will begin to starve."
      - id: limit-housing
        name: "Housing"
        plain: "In Civilization VI, the city has room for a set number of citizens, and growth slows sharply near it. Fix it when food is plentiful and the city still grows slowly: farms and some buildings add room, and so does a site on fresh water. Extra food is worth less until there is room."
        sources:
          - work: 2k-civ6-manual
            page: "Housing"
            quote: "This panel displays how much population your city can support. If your population is growing too close to your housing limit, growth can slow drastically."
          - work: 2k-civ6-manual
            page: "Housing"
            quote: "You can gain more Housing from many different sources, such as certain buildings, civics, and districts"
          - work: 2k-civ6-manual
            page: "Housing"
            quote: "Additionally, you can gain housing from farms, access to fresh water, and certain great people"
sources:
  - work: 2k-civ5-manual
    page: City Growth
    quote: "Any food left over is put into the poetically-named “City Growth Bucket.”"
  - work: 2k-civ5-manual
    page: City Growth
    quote: "When the quantity of food reaches a specific amount, the city’s population (citizens) will increase by 1"
at: [-0.65, -0.06, 0.02]
---
