---
term: Responsive layout
aka: [reflow, phone, wall display, office TV, kiosk]
kind: part
plain: A narrow view preserves the task when space runs out.
does: At 320 CSS pixels, stack the summary, active scope and next case. A genuinely two-dimensional table can scroll within its own region. Keep its row identity visible.
ask: Can someone zoom in and still find the action for the right case?
cues: [One reading column, Case ID stays beside its action]
trouble: A desktop grid shrinks until the labels disappear.
at: [1.85, -1, 0.09]
links:
  - {to: focus, rel: see also}
  - {to: density, rel: see also}
variants:
  - label: Screen
    items:
      - id: mobile
        name: Phone
        plain: Stack the first decision above its supporting evidence.
        sources:
          - work: microsoft-tips-for-designing-a-great-power-bi
            quote: if readers view your dashboard on their tablets or phones, a dashboard with fewer tiles is more readable.
      - id: desk
        name: Desktop
        plain: Keep the queue and its breakdown in view.
        sources:
          - work: microsoft-tips-for-designing-a-great-power-bi
            quote: If the dashboard is viewed on a large monitor, you can include more content.
      - id: wall
        name: Wall display
        plain: Show a few large values that can be read across a room. Nobody can filter or scroll, so print each label and the time of the data. Wrong for personal details, because anyone passing can read them.
        sources:
          - work: grafana-manage-playlists
            quote: Grafana automatically scales dashboards to any resolution, which makes them perfect for big screens. … The main menu, navigation bar, and dashboard controls are hidden.
            flag: Shows the setting. The advice on size and privacy is our reading.
sources:
  - work: w3c-reflow
    quote: without requiring scrolling in two dimensions for … Vertical scrolling content at a width equivalent to 320 CSS pixels … Except for parts of the content which require two-dimensional layout for usage or meaning
---
