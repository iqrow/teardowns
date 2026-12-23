---
term: Reporting lag
aka: [late-arriving data, reporting delay, provisional figures, incomplete recent days, data completeness, backfill, backlog, revisions, restated figures, nowcasting]
kind: measure
plain: How long it takes before a day’s figure stops changing. Recent days look low because some of their cases are not recorded yet.
does: Suppose phone cases are typed up days later. The last seven days then show 283 cases against 332 the week before, a fall of 15%. Compare the last two complete weeks and it is 339 against 321, a rise of 6%. End the headline and its comparison on the last complete day.
ask: How many days back is the count complete, and does the headline stop there?
cues: [A note that the last few days are incomplete, Recent bars drawn paler or hatched]
range: The UKHSA data dashboard marks the last 7 days of its COVID-19 chart as incomplete. Its method for the headline treats the last 5 days that way. Measure your own.
trouble: The line always drops at its right-hand end, and the drop fills in a week later.
at: [-0.5, 1.42, 0.09]
links:
  - {to: freshness, rel: see also}
  - {to: period, rel: see also}
  - {to: line, rel: see also}
  - {to: threshold, rel: see also}
variants:
  - label: Treatment of recent days
    items:
      - id: lag-mark
        name: Show it and mark it
        plain: Choose it on a chart whose readers want the newest signs. Set the unfinished days apart and say how many there are. Wrong for a headline change, which would compare finished days with unfinished ones.
        sources:
          - work: ukhsa-covid-19-dashboard
            quote: Number of cases by specimen date (the day the test was taken). Data for the last 7 days is incomplete.
            flag: Shows the marking. When to choose it is our reading.
      - id: lag-stop
        name: Stop at the last complete day
        plain: Choose it for a headline and its percentage change, so both periods are finished. Wrong when the delay is longer than the decision can wait.
        sources:
          - work: ukhsa-headline-cases-7-day-change
            quote: the total of the daily cases counts in the 7 days up to and including the most recent date with "complete" data (that is, 5 days before the current date) and the total of the daily cases counts in the previous 7 days
          - work: jersakova-et-al-nowcasting-under-reporting-lag
            quote: preferable to waiting for the most recent counts to converge before considering their use in monitoring the progress of the COVID‐19 epidemic as it permits faster response
      - id: lag-estimate
        name: Estimate the final count
        plain: Choose it when action cannot wait and past delays have been steady. Draw the range as well as the estimate. Wrong when the delay itself is changing, as in a system fault or over a holiday.
        sources:
          - work: jersakova-et-al-nowcasting-under-reporting-lag
            quote: there have been periods when the reporting delay was not stable, either due to technical issues in reporting or special circumstances such as Christmas holidays. Any approach that models the reporting behaviour to make a nowcast will not perform well in such cases
          - work: jersakova-et-al-nowcasting-under-reporting-lag
            quote: We demonstrate that the reporting lag is in fact predictable, and include it in our model to return a nowcast
            flag: Drawing the range is our reading.
  - label: Revision
    items:
      - id: history-restate
        name: Recalculate the history
        plain: Choose it when a counting rule changes and the old records can be counted again. One rule then covers the whole line. Say beside the figures what changed.
        sources:
          - work: scottish-government-explaining-changes
            quote: Where time series are revised or changes made to methods or coverage, produce consistent historical data where possible
          - work: government-analysis-function-quality-and-change
            quote: clearly indicate changes in definitions, methods of collection, editing, imputation or other issues that affect the data
      - id: history-break
        name: Mark a break
        plain: Choose it when the old records cannot be counted under the new rule. Estimate at least the previous year’s figure under the new rule, so readers can see the size of the step.
        sources:
          - work: scottish-government-explaining-changes
            quote: Where it is not possible, the previous year’s figure, at least, should be estimated on the basis of the new method.
          - work: scottish-government-explaining-changes
            quote: Footnotes or introductory/explanatory notes should be used to highlight key sources of discontinuity
      - id: history-correct
        name: Correct the days it happened
        plain: Choose it when missed records turn up. Add each one to its own day. In October 2020 the UK found 15,841 missed COVID-19 cases. The chart by test date was put right. The headline by report date was inflated for two days.
        sources:
          - work: public-health-england-delayed-reporting
            quote: the correct number of cases by specimen date is shown in the cases section. Today and yesterday’s headline number are large due to the backlog of cases flowing through the total reporting process.
          - work: public-health-england-delayed-reporting
            quote: 15,841 cases between 25 September and 2 October were not included in the reported daily COVID-19 cases
sources:
  - work: ukhsa-headline-cases-7-day-change
    quote: Data for the last 5 days by specimen date are considered incomplete as it takes time to get test results and record them on relevant lab systems.
  - work: jersakova-et-al-nowcasting-under-reporting-lag
    quote: This uncertainty diminishes over time until all tests for a particular day are eventually reported, whereafter the count remains unchanged.
---
