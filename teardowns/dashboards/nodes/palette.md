---
term: Colour scale
kind: knob
plain: A key that explains how hue or lightness maps to data.
does: Use different hues for unordered groups, a light-to-dark scale for amount and two directions around a meaningful centre for deviation.
ask: Does the colour key imply a ranking that does not exist?
cues: [Named categories, Swatches alongside their values]
trouble: People read the darkest team as the worst.
at: [-2.1, 0.6, 0.09]
links:
  - {to: contrast, rel: see also}
variants:
  - label: Meaning
    items:
      - id: groups
        name: Categorical
        plain: Separate channel identities.
        sources:
          - work: claus-o-wilke-fundamentals-of-data-visualization
            url: https://clauswilke.com/dataviz/color-basics.html
            page: Chapter 4
            quote: distinguish groups of data from each other
      - id: amount
        name: Sequential
        plain: Show more with darker shades.
        sources:
          - work: claus-o-wilke-fundamentals-of-data-visualization
            url: https://clauswilke.com/dataviz/color-basics.html
            page: Chapter 4
            quote: Color can also be used to represent data values … we use a sequential color scale
      - id: gap
        name: Diverging
        plain: Show distance on either side of a target.
        sources:
          - work: claus-o-wilke-fundamentals-of-data-visualization
            url: https://clauswilke.com/dataviz/color-basics.html
            page: Chapter 4
            quote: two sequential scales stiched together at a common midpoint color
sources:
  - work: claus-o-wilke-fundamentals-of-data-visualization
    url: https://clauswilke.com/dataviz/color-basics.html
    page: Chapter 4
    quote: we can use color to distinguish groups of data from each other … we can use color to represent data values
---
