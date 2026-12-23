---
term: Chart ordering
aka: [sort order, ranking, sorted bars]
kind: knob
plain: The sequence that makes either a rank or a known category easy to find.
does: Use descending waits to spot an extreme. Keep a stable category order across repeated charts when people track a familiar channel. Keep time in chronological order.
ask: Do we need the biggest queue or the same queue in each panel?
cues: [Longest bar first for rank, Matching order across related panels]
trouble: A channel changes position every time the chart refreshes.
at: [-1, -0.8, 0.09]
links:
  - {to: sort, rel: see also}
variants:
  - label: Order
    items:
      - id: by-size
        name: Size
        plain: Choose it to show the largest or the smallest. Positions move when the values change.
        sources:
          - work: microsoft-tips-for-designing-a-great-power-bi
            quote: If you want to draw attention to the highest or lowest number, sort by the measure.
      - id: by-place
        name: A fixed order
        plain: Choose it when people look for an item they already know. The largest is then harder to spot.
        sources:
          - work: microsoft-tips-for-designing-a-great-power-bi
            quote: If you want people to quickly find a particular category within many other categories, sort by the axis.
sources:
  - work: microsoft-tips-for-designing-a-great-power-bi
    quote: If you want to draw attention to the highest or lowest number, sort by the measure
---
