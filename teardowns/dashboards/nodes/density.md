---
term: Information density
aka: [above the fold, scrolling, tabs, too many tiles]
kind: knob
plain: How much a reader can compare without switching views.
does: Keep comparable rows together. Remove repeated legends and decoration before cutting useful rows. Move a different question into detail.
ask: What would people have to hold in memory if you split this view?
cues: [Shared column headings, Aligned rows]
trouble: A wall of cards shows fewer cases than a simple list.
at: [-1, -1, 0.09]
links:
  - {to: mobile, rel: see also}
variants:
  - label: Fit
    items:
      - id: fit-one
        name: Cut to one screen
        plain: Choose it for a page that people watch or check at a glance. Remove panels until the rest fits.
        sources:
          - work: microsoft-tips-for-designing-a-great-power-bi
            quote: Because dashboards are meant to show important information at a glance, having all the tiles on one screen is best.
      - id: fit-scroll
        name: Let it scroll
        plain: Choose it when the whole page is read in one go and nothing can be cut. Put the decision on the first screen. Wrong when two panels must be compared and one of them is out of sight.
        sources:
          - work: bach-et-al-dashboard-design-patterns
            quote: This approach allows all dashboard views to be made available on a single page, even if not all are visible on screen at once.
            flag: Names the option. When to choose it and what goes first are our reading.
          - work: stephen-few-common-pitfalls-in-dashboard-design
            page: p. 4
            quote: Something critical is sacrificed when the viewer must lose sight of some data in order to scroll down or over, or move from screen to screen to see the rest.
      - id: fit-pages
        name: Split into pages
        plain: Choose it when one page would need more than two or three views and each page can answer its own question. Wrong when an answer needs figures from two pages.
        sources:
          - work: tableau-best-practices-for-effective-dashboards
            quote: If you find that the scope of your story needs to grow beyond two or three views, you can always create more dashboards.
            flag: The separate question is our reading.
          - work: stephen-few-common-pitfalls-in-dashboard-design
            page: p. 4
            quote: move from screen to screen to see the rest.
sources:
  - work: tableau-best-practices-for-effective-dashboards
    quote: If you add too many views, visual clarity and the big picture can get lost
deeper: Compare compact and spacious layouts with the same task, including a narrow screen and long translated labels.
---
