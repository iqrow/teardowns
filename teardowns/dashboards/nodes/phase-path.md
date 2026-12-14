---
term: Connected scatterplot
aka: [phase portrait, hysteresis, lag, cycle, Hannah Fairfield]
kind: part
plain: Put arrivals on one axis and wait on the other. Join observations in time order and label the direction.
does: At 09:00 and 13:00 the arrival rate is 40 an hour. Wait rises from 10 to 30 minutes. At 11:00 arrivals peak, then start falling while waits still climb. Check the backlog before taking people off the shift. A loop suggests a delay between demand and recovery. It does not explain its cause. In Driving Shifts Into Reverse, Fairfield traced fuel prices against driving. Look for the moments where the path bends back. In a queue, that bend can separate the rush from the recovery.
ask: Does the service behave differently on the way down from the peak?
cues: [Time labels along the path, Two values at the same horizontal position]
trouble: If the path doubles back too often, time order gets lost. Keep aligned timelines when readers need to find a particular hour.
at: [2.53, 0, 0.075]
links:
  - {to: line, rel: see also}
sources:
  - work: claus-o-wilke-fundamentals-of-data-visualization
    url: https://clauswilke.com/dataviz/time-series.html
    page: Chapter 13
    quote: plot the two variables against each other, drawing a path that leads from the earliest time point to the latest
  - work: datawrapper-are-connected-scatterplots-so-bad
    quote: they don’t work well when both variables are volatile; they're hard to decipher without annotations
---
