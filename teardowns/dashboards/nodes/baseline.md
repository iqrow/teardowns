---
term: Comparison baseline
aka: [target, delta, benchmark, week on week, year on year, compared with what]
kind: measure
plain: A baseline records where you started. A target says where you want to be.
does: From 8% late to 10% late is up 2 percentage points, a 25% relative increase. Name the unit and say which way is better.
ask: What does the change compare with?
cues: [8% last week, 10% this week]
trouble: An upward green arrow celebrates longer waits.
at: [0.5, 0.45, 0.09]
links:
  - {to: control-chart, rel: see also}
pattern: context
variants:
  - label: Comparison
    items:
      - id: with-last
        name: The period before
        plain: Choose it for the latest movement of a measure with no season. Wrong across a holiday or from a weekday to a weekend.
        sources:
          - work: government-analysis-function-quality-and-change
            quote: comparison with the previous periods (i.e. month on month, quarter on quarter change), change on the last year, plus a longer time series (e.g. five years)
            flag: Lists the comparisons. When to choose this one is our reading.
      - id: with-season
        name: The same time last year
        plain: Choose it when the time of year moves the number. Wrong on its own, because two points hide what happened in the months between.
        sources:
          - work: nhs-england-making-data-count-strengthening-your-decisions
            page: p. 32
            quote: It leads you to compare performance in a selected month this year with that last year. … But what was happening to length of stay in all the other months?
            flag: Supports the warning. The season is our reading.
      - id: with-target
        name: The target
        plain: Choose it when someone has promised a level. If the target sits inside the measure’s usual swings, it will be hit and missed by chance.
        sources:
          - work: nhs-england-making-data-count-strengthening-your-decisions
            page: p. 28
            quote: If your target line is in between the process limits be cautious about reacting to success (green) and failure (red) when natural variation may be causing the target to be passed or failed.
      - id: with-peers
        name: Similar teams
        plain: Choose it to see whether the level is ordinary. Draw limits instead of ranks, because someone is always bottom.
        sources:
          - work: nhs-england-making-data-count-strengthening-your-decisions
            page: p. 25
            quote: Is the ‘bottom of the league’ performer in need of a supportive intervention? Or are they not significantly different but just bottom because someone has to be?
sources:
  - work: gov-uk-how-to-set-performance-metrics-for-your
    quote: Judge changes to the service’s performance against this … Set targets for what you expect each KPI to be at a specific time in the future
---
