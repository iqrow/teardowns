---
term: Charts and visual encoding
kind: part
plain: A mark turns a value into something the eye can compare, such as length or position.
does: Choose a comparison first. Use bars for rank, a line for change and a table for lookup. Open Patterns hidden by summaries to try nine ways to see what a headline leaves out.
ask: Does the easiest thing to see answer the question?
cues: [Lengths compare counts, Direct value labels]
trouble: A large ring shows a percentage when the reader needs a name.
children: [bars, line, multiples, table, labels, annotation, legend, hidden-patterns]
at: [1.4, 0.4, 0.14]
variants:
  - label: Question
    items:
      - id: bars
        name: Compare
        plain: Rank channels by overdue count.
        sources:
          - work: claus-o-wilke-fundamentals-of-data-visualization
            url: https://clauswilke.com/dataviz/proportional-ink.html
            page: Chapter 17
            quote: draw bars that begin at 0 and end at the data value they represent
      - id: line
        name: Trend
        plain: Follow a measure through time.
        sources:
          - work: claus-o-wilke-fundamentals-of-data-visualization
            url: https://clauswilke.com/dataviz/time-series.html
            page: Chapter 13
            quote: visually emphasize this order by connecting neighboring points with lines
      - id: table
        name: Look up
        plain: Find a case and read its wait.
        sources:
          - work: gov-uk-design-system-table
            quote: Use the table component to let users compare information in rows and columns
      - id: multiples
        name: Compare trends
        plain: Repeat a plot across groups.
        sources:
          - work: claus-o-wilke-fundamentals-of-data-visualization
            url: https://clauswilke.com/dataviz/multi-panel-figures.html
            page: Chapter 21
            quote: Each panel shows a different subset of the data but all panels use the same type of visualization
sources:
  - work: claus-o-wilke-fundamentals-of-data-visualization
    url: https://clauswilke.com/dataviz/proportional-ink.html
    page: Chapter 17
    quote: we represent data values by the extent of a graphical element
  - work: klipfolio-four-types-of-dashboards
    quote: Before picking a visualization type, ask what question you want the viewer to answer
---
