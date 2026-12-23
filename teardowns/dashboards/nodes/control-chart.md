---
term: Control chart
aka: [SPC chart, statistical process control, process behaviour chart, run rules, signal or noise, common cause variation, special cause variation, natural variation, is the change real]
kind: part
plain: A time series with a mean line and two limits worked out from its own ups and downs. The limits show how far the measure usually moves.
does: Here the late share averages 9.6% and usually falls between 3.8% and 15.5%. A move from 8% to 10% is ordinary. A week at 20% is outside the limits, so ask what happened that week. Work the limits out from a settled stretch and keep them. Redraw them only when the work itself has changed. If weekdays differ, chart weekly totals, or the weekend will look like a signal.
ask: Is this change bigger than the measure’s usual swings?
cues: [A mean line with a limit above and below, Only a few points picked out]
range: Aim for at least 15 to 20 readings. With far fewer, draw a line chart with its median.
trouble: The target sits between the two limits, so the status flips between red and green while the work stays the same.
at: [1.4, 0.64, 0.09]
links:
  - {to: baseline, rel: see also}
  - {to: threshold, rel: see also}
  - {to: annotation, rel: see also}
  - {to: line, rel: see also}
variants:
  - label: Signal
    items:
      - id: sig-point
        name: One point outside
        plain: A single reading beyond either limit. Ask what happened at that time. On a page of a hundred steady charts, expect about one newest reading outside by chance.
        sources:
          - work: nhs-england-making-data-count-getting-started
            page: p. 24
            quote: Whenever a data point falls outside a process limit (upper or lower) something unexpected has happened because we know that 99% of data should fall within the process limits.
            flag: The warning about a hundred charts follows from the 99%. The guide does not say it.
      - id: sig-run
        name: A run on one side
        plain: Seven to nine readings in a row above the mean, or below it. Choose a longer run for daily figures. A run shorter than six can be chance.
        sources:
          - work: nhs-england-making-data-count-getting-started
            page: p. 25
            quote: Most people use between seven and nine points … if your data is provided daily, you may choose a higher number to avoid too frequent interventions … a run of fewer than six points is insufficient as this can occur randomly
      - id: sig-trend
        name: Six rising or falling
        plain: Six or more readings that keep rising, or keep falling. It can start anywhere, so it can show before any limit is crossed. Two or three rises are too few to call a trend.
        sources:
          - work: nhs-england-making-data-count-getting-started
            page: p. 26
            quote: It does not matter where the run starts or finishes in relation to the mean line … For robust interpretation, a trend needs to have at least six points.
      - id: sig-two
        name: Two of three near a limit
        plain: Two of three readings in a row fall in the outer third of the gap between the mean and a limit. Add this rule when a measure swings so widely that few points can cross its limits.
        sources:
          - work: nhs-england-making-data-count-getting-started
            page: p. 27
            quote: A pattern of two points in any three consecutive points close (in the outer third) to the process limits … This is a useful rule for providing sensitivity to volatile systems which create wide limits.
sources:
  - work: nhs-england-making-data-count-getting-started
    page: p. 38
    quote: The most robust charts – that is, those that allow accurate decision-making, will be drawn from datasets with 15-20 time series data points.
  - work: nhs-england-making-data-count-getting-started
    page: p. 39
    quote: For fewer than 20 points, and certainly fewer than 10, you can draw a run chart, which is a time series line chart with a median line drawn through it.
  - work: nhs-england-making-data-count-getting-started
    page: p. 41
    quote: Before redrawing the mean and process limits you need to be certain the system has fundamentally changed. … What you don’t want to do is automatically redraw the chart every time you see a rule indicating improvement or decline.
    flag: Supports keeping the limits. The advice on weekdays is our reading.
  - work: nhs-england-making-data-count-getting-started
    page: p. 21
    quote: the same target is within the process limits indicating that this target will sometimes be met and sometimes failed. In a RAG report this indicator would flip flop between red and green.
---
