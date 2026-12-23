---
term: Date range picker
kind: knob
plain: The control for choosing the period to inspect.
does: Use a moving window to monitor the last hour. Use fixed dates to reproduce a review. Show actual start and end dates when sharing a result.
ask: Will another person opening the link tomorrow see the same period?
cues: [Rolling or fixed period, Start and end shown]
trouble: A rolling seven days is labelled last week.
at: [-1.6, 1.4, 0.09]
variants:
  - label: Time basis
    items:
      - id: fixed
        name: Absolute
        plain: Use the same start and end dates when the view is reopened. Choose it for a report or a link that must show the same days later. Wrong on a screen people watch, because it stops at its end date.
        sources:
          - work: grafana-use-dashboards
            quote: Select relative time range options or set custom absolute time ranges
            flag: Names the two options. When to choose each is our reading.
      - id: relative
        name: Relative
        plain: Follow the most recent hour. Choose it for watching what is happening. Wrong in a report, because the same link shows other days tomorrow.
        sources:
          - work: grafana-use-dashboards
            quote: Select relative time range options or set custom absolute time ranges
            flag: Names the two options. When to choose each is our reading.
      - id: since
        name: From a start date to now
        plain: Fix the start and let the end move. Choose it to follow progress since a change or a launch, with the whole history in view.
        sources:
          - work: grafana-use-dashboards
            quote: Semi-relative time range dashboards are useful when you need to monitor the progress of something over time, but you also want to see the entire history from a starting point.
sources:
  - work: grafana-use-dashboards
    quote: Select relative time range options or set custom absolute time ranges
---
