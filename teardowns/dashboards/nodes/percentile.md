---
term: Averages and percentiles
aka: [mean, median, average wait, typical wait, p50, p95, p99, 95th percentile, tail latency, summary statistic]
kind: knob
plain: The rule that turns many waits into one number. Each rule answers a different question.
does: Here forty replies took from 3 to 95 minutes. The mean is 19, the median 13 and the 95th percentile 58. All three are correct. Make the three slowest replies take twice as long and the mean rises to 25 while the median stays at 13.
ask: Which question does this number answer, and whose wait does it leave out?
cues: [Mean or median named beside the number, The number of cases behind it]
trouble: The average wait holds steady while complaints about long waits rise.
at: [-0.3, 0.42, 0.09]
links:
  - {to: case-dots, rel: see also}
  - {to: rate, rel: see also}
  - {to: threshold, rel: see also}
variants:
  - label: Summary
    items:
      - id: sum-mean
        name: Mean
        plain: Choose it when the total matters, such as staff hours. The mean times the number of cases gives the total. Wrong for the typical wait when a few cases take far longer than the rest.
        sources:
          - work: google-sre-service-level-objectives
            quote: averaging request latencies may seem attractive, but obscures an important detail … it’s entirely possible for most of the requests to be fast, but for a long tail of requests to be much, much slower
            flag: Supports the warning. The total is arithmetic.
      - id: sum-median
        name: Median
        plain: Choose it for the typical case. Half of the replies took this long or less. Wrong as the only number for a promise, because it can stay still while the slowest replies get slower.
        sources:
          - work: google-sre-service-level-objectives
            quote: using the 50th percentile (also known as the median) emphasizes the typical case
            flag: Supports the choice. The warning is arithmetic, shown in the example.
      - id: sum-p95
        name: 95th percentile
        plain: Choose it to watch the slowest cases. Ninety-five in a hundred took this long or less. With ten cases it is the slowest one, or close to it. Work it out from all the cases together, because percentiles from separate teams cannot be averaged.
        sources:
          - work: google-sre-service-level-objectives
            quote: a high-order percentile, such as the 99th or 99.9th, shows you a plausible worst-case value
            flag: The ten-case example is arithmetic.
          - work: prometheus-histograms-and-summaries
            quote: you cannot aggregate quantiles (e.g. to calculate the total 90th percentile latency for a service backed by multiple replicated workers)
      - id: sum-share
        name: Share past the limit
        plain: Choose it when you promised a number of minutes. It counts the replies that broke the promise. It does not say how late they were.
        sources:
          - work: prometheus-histograms-and-summaries
            quote: an SLO to serve 95% of requests within 300ms
            flag: Shows a promise written this way. What it leaves out is our reading.
sources:
  - work: google-sre-service-level-objectives
    quote: Most metrics are better thought of as distributions rather than averages … A simple average can obscure these tail latencies, as well as changes in them.
---
