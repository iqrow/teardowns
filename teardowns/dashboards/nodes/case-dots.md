---
term: Stacked dot plot
aka: [strip plot, distribution, outliers, bimodal, average hides, F. J. Anscombe and Leland Wilkinson]
kind: part
plain: Give every finished case a dot. Stack equal waits vertically so one observation cannot hide another.
does: Both teams handled 24 cases. In A, everyone waited between 15 and 25 minutes. In B, six people waited 40 minutes and nobody waited the average. Open those six records before changing the target for everyone. Check whether the long waits share a route. Anscombe’s Quartet showed how much structure can survive identical summary statistics. Wilkinson’s dot plots give each observation a place. Here only the means and sample sizes are held equal.
ask: Does the middle describe anybody, or is it the gap between two groups?
cues: [One dot per observation, Stacks above repeated values]
trouble: An arbitrary bin boundary can split a cluster. With many observations, use a histogram and let readers inspect its bins.
at: [-2.53, 1.4, 0.075]
links:
  - {to: baseline, rel: see also}
  - {to: risk-dots, rel: see also}
sources:
  - work: ggplot2-dot-plot
    quote: dots are stacked, with each dot representing one observation
  - work: claus-o-wilke-fundamentals-of-data-visualization
    url: https://clauswilke.com/dataviz/boxplots-violins.html
    page: Chapter 9
    quote: Strip charts are fine in principle, as long as we make sure that we don’t plot too many points on top of each other
---
