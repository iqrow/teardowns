---
term: Choosing and retiring measures
aka: [metric selection, which KPIs to show, vanity metrics, dashboard sprawl, dashboard clean-up, too many metrics]
kind: process
plain: A regular check of every number on the page. A number keeps its place when someone can say what they did because of it.
does: Beside each measure, write who last used it and for what. Here the overdue count is used every shift, so it stays. Nobody uses the number of surveys sent. The UK’s COVID-19 dashboard left out how many tests were sent out, although that was a government target, because it said little about how the pandemic was going.
ask: What did someone do differently last month because of this number?
cues: [A named reader for each measure, A date for the next review]
trouble: Every request adds a tile, and nothing is ever taken away.
at: [-2.4, 0.45, 0.09]
links:
  - {to: metrics, rel: see also}
  - {to: refresh, rel: see also}
  - {to: audience, rel: see also}
variants:
  - label: Decision
    items:
      - id: keep-front
        name: Keep it in front
        plain: Choose it when the number still matters and its source will last. Check again when conditions change, because a number that once helped can come to mislead.
        sources:
          - work: ukhsa-data-dashboard-takes-over
            quote: some of the metrics are less useful than they were during the pandemic and could be misleading … Is the metric still relevant? … Does the data have longevity?
      - id: keep-slow
        name: Slow it down
        plain: Choose it when nobody acts on the daily change any more. The UK’s COVID-19 dashboard moved from daily to weekly figures in July 2022 for that reason. Wrong while someone still acts on it each day.
        sources:
          - work: clare-griffiths-dashboard-moves-to-weekly-updates
            quote: management of COVID-19 no longer requires the rapid deployment of specific interventions which respond to changing daily data
          - work: clare-griffiths-dashboard-moves-to-weekly-updates
            quote: data on the COVID-19 Dashboard will move from daily to weekly reporting from 1st July 2022
      - id: keep-move
        name: Move it to detail
        plain: Choose it when only specialists need it. Give them a detail page or a download. The UK’s newer health dashboard keeps a short public view and offers the finer data to professionals.
        sources:
          - work: ukhsa-data-dashboard-takes-over
            quote: a curated and accessible public interface, whilst continuing to provide a more granular data download functionality through APIs for professional users
      - id: keep-retire
        name: Retire it
        plain: Choose it when nobody can name a decision it changed. Tell its readers first. If no other page and no alert uses it, stop collecting it too. Move a number needed once a year to a yearly report.
        sources:
          - work: rob-ewaschuk-monitoring-distributed-systems
            quote: Data collection, aggregation, and alerting configuration that is rarely exercised (e.g., less than once a quarter for some SRE teams) should be up for removal. … Signals that are collected, but not exposed in any prebaked dashboard nor used by any alert, are candidates for removal.
            flag: The source is about collecting, and would remove rarely used items too. The rest is our reading.
sources:
  - work: royal-statistical-society-tracking-and-transparency
    quote: how many tests were sent out (a government target), this information did not provide significant insight into how the pandemic was progressing, and so was not included on the dashboard
  - work: grafana-dashboard-best-practices
    quote: Periodically review the dashboards and remove unnecessary ones.
    flag: The test of use is our reading.
---
