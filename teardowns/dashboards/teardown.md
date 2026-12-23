---
title: Web app dashboards
prompt: How do I design a dashboard from scratch or review one people already use?
root: dashboard
assembly:
  - title: Choose one decision
    text: Start with a real shift handover. Write who needs to decide what and when. For an existing page, ask a user to show the last decision they made with it. Move panels that served another task to a separate view.
    adds: [audience, triage, analysis, review, metric-review]
    makes: decision
  - title: Define the headline
    text: Write down the unit, inclusion rule, period, source and comparison. Recalculate one result by hand. Try a case exactly at the deadline and one still waiting. Come back a week later and see whether yesterday’s figure has moved.
    adds: [rate, baseline, period, segment, source, freshness, reporting-lag, percentile, small-numbers]
    makes: metrics
  - title: Sketch the reading path
    text: Draw the first screen in grey. Place the decision first, its evidence close by and the affected cases below. Fold the sketch to phone width and keep the task intact.
    adds: [order, grouping, density, mobile]
    makes: layout
  - title: Choose the evidence
    text: Write the question above each mark. Match a rank to bars, a change to a time series and a lookup to a table. Check that a change is bigger than the usual swings before you point at it. Give the marks units and label missing observations.
    adds: [bars, line, table, labels, annotation, control-chart, headline-tile, map]
    makes: charts
  - title: Set the state rules
    text: For each status write its trigger, words, symbol, owner and response. Remove colour and check whether the response is still clear. Decide what justifies interrupting someone.
    adds: [palette, status, threshold, alert, redundant]
    makes: colour
  - title: Trace a selection
    text: Choose one channel and follow its count into the records. Come back, clear the filter and compare another channel. Mark any panel whose scope stays fixed.
    adds: [window, applied, apply, drill, linked]
    makes: filters
  - title: Handle interruptions
    text: Sketch the same panel while waiting, after no matches, with restricted access and with one source down. Show how to recover and what happened after an action.
    adds: [loading, none, failure, denied, feedback]
    makes: states
  - title: Follow the keyboard route
    text: Work from the first control to the last action with the keyboard. Check zoom, contrast and the spoken result after a filter change. Give charts a text route.
    adds: [focus, contrast, text, announce]
    makes: access
  - title: Watch a handover
    text: Give a likely user the oldest-case task without hints. Record the case they choose and why. Fix the first wrong inference and try another case. For a redesign, compare with the original under the same conditions.
    adds: [decision, metrics, layout, charts, colour, filters, states, access, research]
    makes: dashboard
---

A shift lead needs to know who is waiting. An analyst needs to understand why the late share changed. Switch purpose to compare their screens. Start with Flatpack for a new design, or use Explode to review an existing dashboard one question at a time.
