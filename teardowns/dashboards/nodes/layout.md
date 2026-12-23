---
term: Layout and visual hierarchy
aka: [layout, hierarchy, typography]
kind: part
plain: Size, position and space tell readers where to start.
does: Sketch in grey. Use a large, bold value for the first decision, smaller headings for groups and regular text for evidence. Keep labels readable. Use space to separate unrelated questions.
ask: When you squint, which part still stands out?
cues: [Dominant overdue count, Smaller supporting detail]
trouble: Six identical tiles compete with the only urgent case.
children: [order, grouping, density, mobile, priority]
at: [-1, -1.2, 0.14]
variants:
  - label: Arrangement
    items:
      - id: order
        name: Top down
        plain: Lead with the summary and follow with detail. Choose it when one fact matters more than the rest.
        sources:
          - work: bach-et-al-dashboard-design-patterns
            quote: these emphasize a top-down ordering of widgets and their information
          - work: bach-et-al-dashboard-design-patterns
            quote: A strata layout can be used to emphasize some information (e.g., further up) over other information (e.g., further down).
      - id: grouping
        name: Grouped
        plain: Gather related evidence into distinct regions. Choose it for a public audience, who may need to be shown what belongs together.
        sources:
          - work: bach-et-al-dashboard-design-patterns
            quote: visibly group two or more widgets with a specific relation
          - work: bach-et-al-dashboard-design-patterns
            quote: A dashboard with clear explicit grouping may help viewers observe the data more easily, especially for intended public audience.
      - id: grid
        name: Grid
        plain: Align repeated measures across groups. Choose it when readers compare one group with the next. Wrong for unrelated panels, because rows and columns suggest a comparison.
        sources:
          - work: bach-et-al-dashboard-design-patterns
            quote: align widgets (or groups of widgets) into columns and rows
          - work: bach-et-al-dashboard-design-patterns
            quote: Table layouts imply direct comparison and juxtaposition of information across widgets.
sources:
  - work: microsoft-tips-for-designing-a-great-power-bi
    quote: If text and visualizations on a dashboard are the same size, readers might have difficulty focusing
---
