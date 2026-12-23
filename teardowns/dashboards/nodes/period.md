---
term: Time window
aka: [reporting period, event date, publication date, event time, processing time]
kind: knob
plain: The start and end of the period each value covers.
does: Compare Monday morning with the same hours last Monday or wait for two complete days. Label partial periods and the time zone.
ask: Does today include the afternoon being counted in yesterday’s total?
cues: [Through 10 am BST, Same hours last Monday]
trouble: A half-finished day looks like a collapse.
at: [-1, -0.3, 0.09]
links:
  - {to: reporting-lag, rel: see also}
pattern: context
variants:
  - label: Date basis
    items:
      - id: date-happened
        name: The day it happened
        plain: Choose it to see what went on and when. The newest days then stay unfinished until every record arrives.
        sources:
          - work: ukhsa-data-dashboard-takes-over
            quote: "data by event date is more representative of the health situation: for example, the publication date could be yesterday, but the latest event date within that data could be 2 weeks ago"
          - work: tyler-akidau-streaming-101
            quote: If you care about correctness and are interested in analyzing your data in the context of their event times, you cannot define those temporal boundaries using processing time
      - id: date-recorded
        name: The day it was recorded
        plain: Choose it to show what is new since the last update. Wrong for a trend. Here weekend cases land on Monday, and a two-day outage puts three days of cases on one day.
        sources:
          - work: ukhsa-data-dashboard-takes-over
            quote: Data by publication date, the date by which the metric was reported, was useful at the height of the pandemic alongside event date, as it showed we were presenting the latest data as it was reported.
sources:
  - work: microsoft-tips-for-designing-a-great-power-bi
    quote: Make sure time frames are distinct and consistent
deeper: Check a worked case with late arrivals, missing observations and groups of unequal size.
---
