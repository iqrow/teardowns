---
term: Charts and visual encoding
kind: part
plain: A mark turns a value into something the eye can compare, such as length or position.
does: Choose a comparison first. Use bars for rank, a line for change and a table for lookup. Open Patterns hidden by summaries to try nine ways to see what a headline leaves out.
ask: Does the easiest thing to see answer the question?
cues: [Lengths compare counts, Direct value labels]
trouble: A large ring shows a percentage when the reader needs a name.
children: [bars, line, multiples, table, labels, annotation, legend, hidden-patterns, control-chart, headline-tile, map]
at: [1.4, 0.4, 0.14]
variants:
  - label: Question
    items:
      - id: bars
        name: Compare
        plain: Rank channels by overdue count. Choose it for amounts in separate groups. Sort by size, unless the groups already have an order, such as age bands.
        sources:
          - work: claus-o-wilke-fundamentals-of-data-visualization
            url: https://clauswilke.com/dataviz/proportional-ink.html
            page: Chapter 17
            quote: draw bars that begin at 0 and end at the data value they represent
          - work: claus-o-wilke-fundamentals-of-data-visualization
            url: https://clauswilke.com/dataviz/visualizing-amounts.html
            page: Chapter 6
            quote: Whenever there is a natural ordering (i.e., when our categorical variable is an ordered factor) we should retain that ordering in the visualization.
      - id: line
        name: Trend
        plain: Follow a measure through time. Choose it when the points have an order. Wrong for channels or teams, which have none.
        sources:
          - work: claus-o-wilke-fundamentals-of-data-visualization
            url: https://clauswilke.com/dataviz/time-series.html
            page: Chapter 13
            quote: visually emphasize this order by connecting neighboring points with lines
          - work: claus-o-wilke-fundamentals-of-data-visualization
            url: https://clauswilke.com/dataviz/time-series.html
            page: Chapter 13
            quote: They are appropriate whenever one variable imposes an ordering on the data.
      - id: table
        name: Look up
        plain: Find a case and read its wait.
        sources:
          - work: gov-uk-design-system-table
            quote: Use the table component to let users compare information in rows and columns
      - id: multiples
        name: Compare trends
        plain: Repeat a plot across groups. Choose it when one plot would hold too much to read. Give every panel the same scale.
        sources:
          - work: claus-o-wilke-fundamentals-of-data-visualization
            url: https://clauswilke.com/dataviz/multi-panel-figures.html
            page: Chapter 21
            quote: Each panel shows a different subset of the data but all panels use the same type of visualization
          - work: claus-o-wilke-fundamentals-of-data-visualization
            url: https://clauswilke.com/dataviz/multi-panel-figures.html
            page: Chapter 21
            quote: they often contain much more information than can reasonably be shown in a single figure panel … it is important that each panel uses the same axis ranges and scalings
sources:
  - work: claus-o-wilke-fundamentals-of-data-visualization
    url: https://clauswilke.com/dataviz/proportional-ink.html
    page: Chapter 17
    quote: we represent data values by the extent of a graphical element
  - work: klipfolio-four-types-of-dashboards
    quote: Before picking a visualization type, ask what question you want the viewer to answer
---
