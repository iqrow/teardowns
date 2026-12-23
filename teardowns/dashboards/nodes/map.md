---
term: Thematic map
aka: [choropleth map, geographic map, filled map, symbol map, bubble map, regional breakdown, postcode map, hot spots, small areas]
kind: part
plain: Figures drawn on the places they belong to. It earns its room when neighbours share a pattern, or when readers look for their own area.
does: Suppose the team also makes home visits. For every 1,000 customers, Fell and Moor have the most late visits, and they are neighbours. Mill has the largest count because it has the most customers. Shade the rate to find the problem. Show the count to plan the work.
ask: Would sorted bars answer the same question faster?
cues: [Shaded areas with a key, A title that says count or rate]
trouble: The map of complaints looks just like a map of where people live.
at: [-1.1, -0.66, 0.09]
links:
  - {to: small-numbers, rel: see also}
  - {to: rate, rel: see also}
  - {to: palette, rel: see also}
  - {to: segment, rel: see also}
variants:
  - label: Drawing
    items:
      - id: map-shade
        name: Shaded areas
        plain: Choose it for a rate or share that shows a regional pattern. Wrong for a raw count. Watch the large areas, because the eye gives them more weight.
        sources:
          - work: lisa-charlotte-muth-choropleth-maps
            quote: Choropleth maps work best for relative data. … If your data doesn’t show a clear regional pattern, consider another chart type for your data.
          - work: claus-o-wilke-fundamentals-of-data-visualization
            url: https://clauswilke.com/dataviz/geospatial-data.html
            page: Chapter 15
            quote: We perceive larger areas as corresponding to larger amounts than smaller areas
      - id: map-circles
        name: Sized circles
        plain: Choose it for a count. The area of each circle carries the number. It may only show where most people live, so check it against a rate.
        sources:
          - work: lisa-charlotte-muth-choropleth-maps
            quote: If you want to map absolute data, consider a symbol map instead. Be aware though, that this will often just answer the question “Where do most people live?”.
            flag: Circle area and the check against a rate are our reading.
      - id: map-tiles
        name: Equal tiles
        plain: Choose it when every area should carry the same weight. A district of 1,500 customers then gets as much room as one of 14,000. Wrong for readers who do not know the region, because the shapes that identify each place are gone.
        sources:
          - work: claus-o-wilke-fundamentals-of-data-visualization
            url: https://clauswilke.com/dataviz/geospatial-data.html
            page: Chapter 15
            quote: this representation does not correct for the population number in each state, and thus underrepresents more populous states and overrepresents less populous states, at least it treats all states equally and doesn’t weigh them arbitrarily by their shape or size
          - work: lisa-charlotte-muth-choropleth-maps
            quote: cartograms make it harder for readers to recognize regions, so they work best if readers are familiar with the geography
      - id: map-rank
        name: No map
        plain: Choose sorted bars or a table when the exact gap between places matters. Wrong when the pattern across neighbours is the point, because a list hides who is next to whom.
        sources:
          - work: lisa-charlotte-muth-choropleth-maps
            quote: If you want to point out the numeric differences between regions, consider another chart type, a table or text instead.
            flag: Supports the choice. The warning is our reading.
  - label: Area size
    items:
      - id: area-large
        name: Large areas
        plain: Choose them when smaller areas would hold only a few cases each and their rates would jump about. The cost is local detail.
        sources:
          - work: royal-statistical-society-tracking-and-transparency
            quote: Larger areas (such as by local authority) would have missed important local detail.
          - work: washington-state-doh-small-numbers
            page: p. 5
            quote: rates based on small numbers may fluctuate dramatically from year to year or differ considerably from one small place to another even when differences are not meaningful
      - id: area-small
        name: Small areas
        plain: Choose them when readers need to see their own neighbourhood. Leave out areas with too few cases. In the drawing each small area has 250 customers. The UK’s COVID-19 map used areas of about 7,000 people and showed nothing where there were fewer than three cases.
        sources:
          - work: royal-statistical-society-tracking-and-transparency
            quote: (MSOA, areas covering approximately 7,000 people)
          - work: ukhsa-location-based-data
            quote: for areas with fewer than 3 cases at MSOA level, we do not show data to protect individuals' identities.
      - id: area-points
        name: Exact places
        plain: Choose them for fixed things such as street lamps. This is the most detailed map. Wrong for people on a public page, because a dot on a home can identify who lives there.
        sources:
          - work: royal-statistical-society-tracking-and-transparency
            quote: A map with individual dots for each infected person would have been the most detailed option and could have been readily understood, but was not suitable from a privacy and data protection perspective.
            flag: The street lamp example is ours.
sources:
  - work: lisa-charlotte-muth-choropleth-maps
    quote: Choropleth maps are great to see the big picture, but not for subtle differences.
  - work: lisa-charlotte-muth-choropleth-maps
    quote: However, readers love to find themselves on a map. If you’re mapping an area in which your readers live, do consider a map even if they are no regional patterns.
---
