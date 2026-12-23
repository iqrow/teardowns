---
term: Small numbers
aka: [small counts, low volume, small sample, unstable rates, minimum group size, suppression, disclosure control]
kind: measure
plain: A group so small that one case swings its rate, or gives a person away.
does: Here VIP chat had 1 late reply of 2 last week and 0 of 2 this week. The page shows a fall from 50% to 0%. Email handled about 600 cases a week and stayed at 10%. Show how many cases stand behind each rate. Agree beforehand what the page does when a group is tiny.
ask: If one more case had been late, how far would this rate move?
cues: [A count beside every rate, A reason shown where a figure is held back]
range: Fewer than 3 cases on the UK’s COVID-19 neighbourhood map. Counts of 1 to 9 in Washington State health data.
trouble: The smallest teams fill both the top and the bottom of the league table.
at: [-2.5, 0.72, 0.09]
links:
  - {to: rate, rel: see also}
  - {to: segment, rel: see also}
  - {to: map, rel: see also}
  - {to: denied, rel: see also}
  - {to: control-chart, rel: see also}
variants:
  - label: Treatment
    items:
      - id: few-count
        name: Show the count
        plain: Choose it when readers may see the cases and need this week’s figure. Write 0 of 2 and leave out the percentage. Wrong when a count could identify someone.
        sources:
          - work: washington-state-doh-small-numbers
            page: p. 5
            quote: rates based on small numbers may fluctuate dramatically from year to year
            flag: Supports leaving out the rate. Showing the bare count is our reading.
      - id: few-pool
        name: Combine periods or groups
        plain: Choose it when you need a rate to compare. Twelve weeks give VIP chat 3 late of 25, still too few to trust. A year gives 16 of 110. The cost is timing, because one bad week is spread over the whole year.
        sources:
          - work: washington-state-doh-small-numbers
            page: p. 3
            quote: Minimize the amount of unstable and suppressed data by further aggregating data, such as by combining multiple years or collapsing across categories.
            flag: Supports the choice. The cost is our reading.
          - work: washington-state-doh-small-numbers
            page: p. 3
            quote: Include notation indicating rate instability when the relative standard error (RSE) of the rate or proportion is 25% or higher
            flag: By this test 3 of 25 is about 54% and 16 of 110 about 23%. The sums are ours.
      - id: few-hide
        name: Hide it
        plain: Choose it when a count could identify someone. Hide its rate too, and say that both were held back. If a total is shown, hide a second figure too, or readers can work out the first by subtraction.
        sources:
          - work: washington-state-doh-small-numbers
            page: p. 3
            quote: Suppress rates or proportions derived from those suppressed counts. … Use secondary suppression as needed to assure that suppressed cells cannot be recalculated through subtraction.
          - work: ukhsa-location-based-data
            quote: for areas with fewer than 3 cases at MSOA level, we do not show data to protect individuals' identities.
      - id: few-funnel
        name: Funnel plot
        plain: Choose it to compare many teams of different sizes. The limits are wider for small teams. Ask about the teams outside them and leave the rest unranked. It shows one period, so use a control chart to follow a team over time.
        sources:
          - work: nhs-england-making-data-count-strengthening-your-decisions
            page: p. 25
            quote: A useful tool for benchmarking is a funnel plot which uses process limits based on three sigma to understand when the things being compared are significantly different from the rest of the crowd.
            flag: Supports the comparison. The wider limits are arithmetic. The advice on ranking and control charts is our reading.
sources:
  - work: washington-state-doh-small-numbers
    page: p. 5
    quote: rates based on small numbers may fluctuate dramatically from year to year or differ considerably from one small place to another even when differences are not meaningful
  - work: washington-state-doh-small-numbers
    page: p. 3
    quote: Suppress all non-zero counts which are less than ten
  - work: ukhsa-location-based-data
    quote: for areas with fewer than 3 cases at MSOA level, we do not show data to protect individuals' identities.
---
