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
        plain: Use the same start and end dates when the view is reopened.
        sources:
          - work: grafana-use-dashboards
            quote: Select relative time range options or set custom absolute time ranges
      - id: relative
        name: Relative
        plain: Follow the most recent hour.
        sources:
          - work: grafana-use-dashboards
            quote: Select relative time range options or set custom absolute time ranges
sources:
  - work: grafana-use-dashboards
    quote: Select relative time range options or set custom absolute time ranges
---
