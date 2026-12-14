---
term: Pointer target size
kind: part
plain: The area that accepts a click or tap can be larger than the icon.
does: Start with at least 24 by 24 CSS pixels for each control under WCAG 2.2 AA. Check the criterion for exceptions such as sufficient spacing or inline text. Allow more room for frequent touch actions.
ask: Can a thumb remove one filter without clearing its neighbour?
cues: [Distinct click areas, Space between adjacent controls]
trouble: Closely packed remove buttons cause stray taps.
at: [-2, -1.1, 0.09]
sources:
  - work: w3c-wcag-2-2
    quote: The size of the target for pointer inputs is at least 24 by 24 CSS pixels , except when
---
