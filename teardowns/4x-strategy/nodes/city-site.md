---
term: City site selection
aka: [where to settle, city placement]
kind: process
plain: "Choosing where to found a city: the tiles it will work, fresh water, coast, resources and the distance to other cities."
does: Fixes what a city can ever produce, since a city cannot move.
ask: What will this city's tiles make over the game, and how much does it overlap its neighbours?
cues: [Suggested-site markers on the map, The work radius shown before founding]
variants:
  - label: "City role"
    items:
      - id: role-commerce
        name: "Commerce city"
        plain: "Makes money and research. Choose it for a site on a river or coast with trade goods, then build markets and harbours. Its production is low, so leave armies to another city."
        sources:
          - work: 2k-civ4-manual
            page: "Afterwords by Soren Johnson"
            quote: "Founding along a river near spices and silk would mean increased trade and commerce, encouraging markets and harbors."
          - work: 2k-civ4-manual
            page: "Afterwords by Soren Johnson"
            quote: "we thought people would enjoy focusing one city on research while focusing another on military and a third on trade."
            flag: "low production is the usual cost of such a site, and is inferred"
      - id: role-production
        name: "Production city"
        plain: "Makes units, such as knights. Choose it for hills with iron or horses, then build a forge and barracks. One Civilization IV team turned a captured city with stone, iron and few river tiles into its barracks city and saw no need for commerce there."
        sources:
          - work: 2k-civ4-manual
            page: "Afterwords by Soren Johnson"
            quote: "A city near hills with iron and horses would make a great place for a forge and barracks to crank out knights."
          - work: sullla-rbpb2
            page: "Part 7"
            quote: "Argos I see as our new barracks city in the east. With the stone + iron and few river tiles, I don’t see the need to go commerce here."
            url: "https://sullla.com/Civ4/RBPB2-7.html"
      - id: role-specialists
        name: "Specialist city"
        plain: "Feeds citizens who work inside the city, such as scientists and priests. Choose it for rich farmland, then build a library or a temple to make room for them. It needs a food surplus, wherever that comes from."
        sources:
          - work: 2k-civ4-manual
            page: "Afterwords by Soren Johnson"
            quote: "A settlement in fertile grasslands with wheat and cattle would allow for a high population encouraging city specialists."
            flag: "that the surplus can come from any source is inferred"
          - work: 2k-civ4-manual
            page: "Specialist Display"
            quote: "for example, the Library allows a city to create two Scientists, and a Temple allows a city to create a Priest."
sources:
  - work: 2k-civ4-manual
    page: Choosing a City Site
    quote: "A city’s ultimate success or failure will depend greatly upon where it is constructed."
  - work: 2k-civ5-manual
    page: Founding a City
    quote: "Cities should be constructed in locations with plenty of food and production and with access to resources."
at: [0.08, -0.01, 0.02]
---
