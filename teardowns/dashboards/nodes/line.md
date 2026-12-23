---
term: Time series
aka: [line chart, moving average, rolling average, smoothing, cumulative total, log scale]
kind: part
plain: Successive observations in time order.
does: Space dates by elapsed time. If Thursday is missing, break the line there unless you explicitly show an estimate.
ask: Did the value fall to zero or did measurement stop?
cues: [Dates progress left to right, Gap at the missing day]
trouble: A smooth line through an outage suggests continuous observation.
at: [0.4, 0.6, 0.09]
links:
  - {to: none, rel: see also}
  - {to: reporting-lag, rel: see also}
  - {to: control-chart, rel: see also}
variants:
  - label: Treatment
    items:
      - id: line-raw
        name: Every reading
        plain: Choose it when a single day matters, such as a spike, a turn or a gap. Wrong when a weekly rhythm hides the direction.
        sources:
          - work: nhs-england-making-data-count-strengthening-your-decisions
            page: p. 34
            quote: it’s hard to spot change in a 12-month rolling average
            flag: Supports showing every reading. The warning is our reading.
      - id: line-rolling
        name: Rolling average
        plain: Choose it to see direction under a weekly rhythm. A seven-day average always holds one of each weekday. Wrong for spotting a turn quickly. Drawn at the end of its window it lags, and a wider window lags more. It can also move because an old reading dropped out.
        sources:
          - work: claus-o-wilke-fundamentals-of-data-visualization
            url: https://clauswilke.com/dataviz/visualizing-trends.html
            page: Chapter 14
            quote: This choice results in curves that lag the original data (Figure 14.2a), with more severe lags corresponding to larger averaging time windows.
          - work: nhs-england-making-data-count-strengthening-your-decisions
            page: p. 34
            quote: It’s certainly possible that a notable change identified this month was caused by the data point from 12 months ago dropping out of the average calculation.
      - id: line-adaptive
        name: Average that follows jumps
        plain: Choose it when a noisy measure must still show a sudden jump. The steadier the readings, the more evenly it counts them. When they jump it leans on the newest. The US figure for particle pollution is one, over 12 hours. It gives no value unless two of the last three hours are valid.
        sources:
          - work: epa-reporting-of-daily-air-quality
            page: p. 16
            quote: It was designed to be more responsive than the previous method in rapidly changing air quality conditions, such as those we see during fire events. The PM NowCast is an average of the previous 12 hours. When air quality is stable, the hours are weighted more evenly (approaching a 12-hour average). When air quality is variable, the most recent hours are weighted more (approaching a 3-hour average).
          - work: epa-reporting-of-daily-air-quality
            page: p. 17
            quote: 2 of the last 3 hours of data must be valid for a NowCast calculation.
      - id: line-running
        name: Running total
        plain: Choose it for progress towards a known total, such as a yearly budget. Wrong for seeing whether things are getting better, because it still rises on a good day.
        sources:
          - work: nick-jones-covid-19-dashboard-evolution
            quote: On the homepage the focus is now shifting away from total figures to a rolling view with recent figures and current trend information.
            flag: Shows a team leaving totals once readers wanted trends. The budget example is ours.
  - label: Vertical scale
    items:
      - id: scale-linear
        name: Linear
        plain: Choose it for a general audience. Equal steps add the same amount. Early values are squashed when growth is fast.
        sources:
          - work: royal-statistical-society-tracking-and-transparency
            quote: may have expected this type of data to be presented on log axes, these are often not well understood by the public. A compromise was found by including a ‘toggle’ button
            flag: Supports the audience. The squashing is shown in the drawing.
      - id: scale-log
        name: Log
        plain: Choose it for growth by multiplication, or for values of very different sizes. Steady doubling becomes a straight line. Wrong when any value is zero, and hard for many readers.
        sources:
          - work: claus-o-wilke-fundamentals-of-data-visualization
            url: https://clauswilke.com/dataviz/coordinate-systems-axes.html
            page: Chapter 3
            quote: log scales are the natural choice for any data that have been obtained by multiplication or division … Log scales are frequently used when the data set contains numbers of very different magnitudes.
          - work: claus-o-wilke-fundamentals-of-data-visualization
            url: https://clauswilke.com/dataviz/coordinate-systems-axes.html
            page: Chapter 3
            quote: The value 0, on the other hand, can never appear on a log scale.
          - work: royal-statistical-society-tracking-and-transparency
            quote: may have expected this type of data to be presented on log axes, these are often not well understood by the public
sources:
  - work: claus-o-wilke-fundamentals-of-data-visualization
    url: https://clauswilke.com/dataviz/time-series.html
    page: Chapter 13
    quote: visually emphasize this order by connecting neighboring points with lines
---
