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
        plain: Separate channel identities. Choose it when the groups have no order. Wrong for low, medium and high, which do.
        sources:
          - work: claus-o-wilke-fundamentals-of-data-visualization
            url: https://clauswilke.com/dataviz/color-basics.html
            page: Chapter 4
            quote: distinguish groups of data from each other
          - work: claus-o-wilke-fundamentals-of-data-visualization
            url: https://clauswilke.com/dataviz/color-basics.html
            page: Chapter 4
            quote: We frequently use color as a means to distinguish discrete items or groups that do not have an intrinsic order
      - id: amount
        name: Sequential
        plain: Show more with darker shades. Choose it when the value runs one way from low to high. Wrong for unordered groups, because light to dark reads as a ranking.
        sources:
          - work: claus-o-wilke-fundamentals-of-data-visualization
            url: https://clauswilke.com/dataviz/color-basics.html
            page: Chapter 4
            quote: Color can also be used to represent data values … we use a sequential color scale
          - work: claus-o-wilke-fundamentals-of-data-visualization
            url: https://clauswilke.com/dataviz/color-basics.html
            page: Chapter 4
            quote: the colors should not create the impression of an order, as would be the case with a sequence of colors that get successively lighter
      - id: gap
        name: Diverging
        plain: Show distance on either side of a target. Choose it when there is a meaningful middle, such as zero or the target itself.
        sources:
          - work: claus-o-wilke-fundamentals-of-data-visualization
            url: https://clauswilke.com/dataviz/color-basics.html
            page: Chapter 4
            quote: two sequential scales stiched together at a common midpoint color
          - work: claus-o-wilke-fundamentals-of-data-visualization
            url: https://clauswilke.com/dataviz/color-basics.html
            page: Chapter 4
            quote: we need to visualize the deviation of data values in one of two directions relative to a neutral midpoint
sources:
  - work: claus-o-wilke-fundamentals-of-data-visualization
    url: https://clauswilke.com/dataviz/color-basics.html
    page: Chapter 4
    quote: we can use color to distinguish groups of data from each other … we can use color to represent data values
---
