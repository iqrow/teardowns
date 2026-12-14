---
term: Web app dashboard
aka: [dashboard design, operational dashboard, analytical dashboard, tactical dashboard, strategic dashboard, web dashboards]
kind: product
plain: A dashboard brings the facts for a decision into one view. Here a support lead needs to find the oldest case still waiting for a first reply.
does: Operational and analytical are common names for two jobs. Strategic and tactical describe the planning horizon. Researchers also distinguish curated views from collections that readers explore. These categories can overlap. Pick the opening view by asking what the reader came to do.
ask: At the start of a shift, which case should I pick up first? At a review, what changed and which group explains it?
cues: [Queue and time in the heading, Overdue count above the cases]
trouble: Every team contributed a tile. Nobody owns the decision.
children: [decision, metrics, layout, charts, colour, filters, states, access]
variants:
  - label: Purpose
    items:
      - id: triage
        name: Operational
        plain: Find a case that needs a reply now.
        sources:
          - work: klipfolio-four-types-of-dashboards
            quote: Operational dashboards tell you what is happening right now
        why: The lead needs to act on a live exception. A fast refresh alone does not make the view operational.
      - id: analysis
        name: Analytical
        plain: Investigate a shift in the late share.
        sources:
          - work: klipfolio-four-types-of-dashboards
            quote: Analytical dashboards process data to identify trends
        why: The reader can investigate a change by comparing groups. A chart alone does not make a view analytical.
      - id: review
        name: Strategic
        plain: Review progress against the quarterly promise.
        sources:
          - work: klipfolio-four-types-of-dashboards
            quote: Strategic dashboards track key performance indicators against long-term goals
      - id: tactical
        name: Tactical
        plain: Plan next week’s staffing against a team goal.
        sources:
          - work: klipfolio-four-types-of-dashboards
            quote: Tactical dashboards offer detailed insights into short-term projects and departmental goals
sources:
  - work: microsoft-tips-for-designing-a-great-power-bi
    quote: the dashboard is an overview, a single place to monitor the current state of the data
  - work: klipfolio-four-types-of-dashboards
    quote: four types of dashboards (operational, strategic, analytical, and tactical)
  - work: bach-et-al-dashboard-types
    quote: We see a distinction between curated dashboards and data collection dashboards
---
