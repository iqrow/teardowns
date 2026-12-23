---
term: Headline tile
aka: [KPI card, big number, BAN, scorecard, stat panel, sparkline, bullet graph, gauge, traffic light, RAG status]
kind: part
plain: One large value with just enough beside it to judge whether it is good or bad.
does: Here 12 replies are overdue and the limit is 10. Each form below adds something different, such as an earlier value, the recent path or the limit. Pick the form by the comparison the reader needs.
ask: Compared with what?
cues: [One value larger than anything near it, A comparison or a small line beside the value]
trouble: A row of large values has no comparisons, so nobody can say which one is bad.
at: [-1, 0, 0.09]
links:
  - {to: metrics, rel: see also}
  - {to: baseline, rel: see also}
  - {to: control-chart, rel: see also}
  - {to: status, rel: see also}
variants:
  - label: Form
    items:
      - id: tile-change
        name: Number and change
        plain: Choose it when one earlier value is the whole question. Name that value. Wrong for a measure that swings, because the change may be ordinary variation.
        sources:
          - work: government-analysis-function-quality-and-change
            quote: Changes between periods can fall within the margins of survey error and random variation, especially for weekly, monthly or quarterly series.
            flag: Supports the warning. When to choose it is our reading.
      - id: tile-spark
        name: Number and sparkline
        plain: Choose it when the recent path matters. Wrong when readers need the past values, because the small line has no scale to read them from.
        sources:
          - work: bach-et-al-dashboard-design-patterns
            quote: small and concise visualizations without axis descriptions, labels, or tickmarks. The idea is to give a quick understanding of a trend, akin to sparklines, rather than allowing the reading of precise values.
          - work: edward-tufte-sparkline-theory-and-practice
            quote: A sparkline is a small intense, simple, word-sized graphic with typographic resolution.
      - id: tile-bullet
        name: Bullet graph
        plain: Choose it when a measure has a target or bands and space is short. The bar is the value, the cross line is the limit and the shades are the bands. Readers who have never seen one need a key.
        sources:
          - work: stephen-few-bullet-graph-design-specification
            page: p. 1
            quote: Its linear and no-frills design provides a rich display of data in a small space, which is essential on a dashboard.
            flag: The need for a key is our reading.
      - id: tile-gauge
        name: Gauge
        plain: Choose it for one measure with a known minimum and maximum, such as a percentage. A bare count has no maximum. Wrong for a row of measures, because each dial takes a lot of room to show one value.
        sources:
          - work: grafana-gauge
            quote: allow you to quickly visualize where a value falls within a defined or calculated min and max range
          - work: stephen-few-common-pitfalls-in-dashboard-design
            page: p. 5
            quote: A great deal of space is used by these gauges to tell us far too little.
      - id: tile-status
        name: Status only
        plain: Choose it when the reader only decides whether to look further. Write the word as well as the colour. Wrong when the measure wanders across its limit, because the status then flips by chance.
        sources:
          - work: nhs-england-making-data-count-strengthening-your-decisions
            page: p. 27
            quote: sometimes the target will be met and sometimes missed due to random variation – in a RAG report this indicator would flip between red and green
            flag: Supports the warning. When to choose it is our reading.
sources:
  - work: stephen-few-common-pitfalls-in-dashboard-design
    page: p. 5
    quote: To state that quarter-to-date sales total $736,502 without any context means little. Compared to what?
  - work: jon-schwabish-the-power-of-big-aggregate-numbers
    quote: BANs are often combined with small charts—say, showing the final value next to a line chart—to help users identify patterns and trends over time.
---
