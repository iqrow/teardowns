---
term: Refresh cadence
aka: [update frequency, live data, release time, publication schedule]
kind: knob
plain: How often the page asks for new observations.
does: Match the interval to the feed and the decision. If the source publishes hourly, polling every second cannot make it more current.
ask: Will rows move just as someone tries to select a case?
cues: [Refresh interval, Manual refresh]
trouble: An updating clock implies the underlying data just changed.
at: [-1, 1.4, 0.09]
links:
  - {to: metric-review, rel: see also}
variants:
  - label: Rhythm
    items:
      - id: rhythm-live
        name: Live
        plain: Choose it when someone acts within minutes, because old data delays the response. Wrong when the source changes once an hour.
        sources:
          - work: google-sre-workbook-monitoring
            quote: freshness impacts how long it will take your monitoring system to page you when something goes wrong
          - work: grafana-dashboard-best-practices
            quote: if your data changes every hour, then you don’t need to set the dashboard refresh rate to 30 seconds
      - id: rhythm-set
        name: At a set time
        plain: Choose it to keep a wide public informed at a time they know. The team then has a deadline for every release.
        sources:
          - work: royal-statistical-society-tracking-and-transparency
            quote: While the set daily update time was helpful in order to be transparent and keep the public informed, this was a significant source of pressure for the dashboard team.
      - id: rhythm-slow
        name: Weekly or slower
        plain: Choose it when no decision changes from one day to the next. Go back to daily when a fast response is needed again.
        sources:
          - work: clare-griffiths-dashboard-moves-to-weekly-updates
            quote: management of COVID-19 no longer requires the rapid deployment of specific interventions which respond to changing daily data
            flag: Supports slowing down. Going back is our reading.
sources:
  - work: grafana-dashboard-best-practices
    quote: Avoid unnecessary dashboard refreshing to reduce the load on the network or backend
---
