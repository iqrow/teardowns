---
term: Number formatting
kind: knob
plain: The digits and units readers need for a decision.
does: Use the same precision down a column. Round an overview when the difference is irrelevant. Show exact values near a threshold and explain when a displayed zero means a small positive value.
ask: Can the reader distinguish a true zero from a rounded value?
cues: [Minutes and seconds near a boundary, Shared column unit]
trouble: Both sides of the alert boundary display 30 minutes.
at: [-2, 0.4, 0.09]
links:
  - {to: threshold, rel: see also}
sources:
  - work: claus-o-wilke-fundamentals-of-data-visualization
    url: https://clauswilke.com/dataviz/figure-titles-captions.html
    page: Chapter 22
    quote: Number columns should be right aligned and should use the same number of decimal digits throughout.
---
