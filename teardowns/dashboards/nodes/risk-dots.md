---
term: Quantile dotplot
aka: [uncertainty, probability, forecast risk, confidence, "Matthew Kay, Tara Kola, Jessica Hullman and Sean Munson"]
kind: part
plain: Divide a forecast into equal shares of probability. Each dot represents 5% of this illustrative forecast. The dots are possible outcomes for one case.
does: The middle wait is 20 minutes. Four of the 20 equal shares lie beyond 30 minutes. In this discrete forecast that gives a one in five chance of being late. Compare that risk with the cost of offering a callback. Check how often past forecasts like this one actually ran late. When (ish) is My Bus? explored uncertainty on small screens. Compare these dots with the first plate. The shapes look similar, but one counts observations and the other divides probability.
ask: What fraction of the forecast falls on the expensive side of the decision?
cues: [Equal probability per dot, A visible decision threshold]
trouble: Real continuous forecasts are approximated by dots. Read the model estimate directly for rare events. Twenty dots cannot resolve a 1% risk. Never count these marks as past cases.
at: [0, -1.4, 0.075]
links:
  - {to: threshold, rel: see also}
sources:
  - work: claus-o-wilke-fundamentals-of-data-visualization
    url: https://clauswilke.com/dataviz/visualizing-uncertainty.html
    page: Chapter 16
    quote: we subdivide the total area under the curve into evenly sized units and draw each unit as a circle
  - work: kay-kola-hullman-and-munson-when-ish-is-my-bus
    quote: a novel discrete representation of continuous outcomes designed for small screens, quantile dotplots
---
