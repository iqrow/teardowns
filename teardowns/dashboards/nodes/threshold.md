---
term: Threshold rule
aka: [SLA, breach, severity levels, bands, burn rate, error budget]
kind: knob
plain: A boundary that changes how a reading is treated.
does: Write the rule in the unit people use. Here a wait of exactly 30 minutes is on time and any longer is late. Evaluate before rounding. Give unknown waits their own state.
ask: What should appear at the boundary and when there is no timestamp?
cues: [Over 30 min rule, Unknown shown separately]
trouble: A rounded 30 min row says overdue with no explanation.
at: [0.9, 0.55, 0.09]
links:
  - {to: baseline, rel: see also}
  - {to: reporting-lag, rel: see also}
  - {to: control-chart, rel: see also}
  - {to: palette, rel: see also}
pattern: context
variants:
  - label: Trigger
    items:
      - id: trip-first
        name: At the first reading over
        plain: Choose it when a single breach already does harm. Wrong for a jumpy measure, because it goes off for blips that threaten nothing.
        sources:
          - work: google-sre-workbook-alerting-on-slos
            quote: "Precision is low: The alert fires on many events that do not threaten the SLO."
            flag: Supports the warning. When to choose it is our reading.
      - id: trip-lasts
        name: After it lasts
        plain: Choose it for a simple alert where short blips do no harm and a late alert is acceptable. A total failure waits as long as a small one. A measure that dips back under the limit starts the count again, so a flickering problem may never set it off. Google’s guide advises against it for service promises.
        sources:
          - work: google-sre-workbook-alerting-on-slos
            quote: we do not recommend using durations as part of your SLO-based alerting criteria
          - work: google-sre-workbook-alerting-on-slos
            quote: Requiring a sustained error rate before firing means that alerts are more likely to correspond to a significant event.
          - work: google-sre-workbook-alerting-on-slos
            quote: Because the duration does not scale with the severity of the incident, a 100% outage alerts after one hour, the same detection time as a 0.2% outage. … If the metric even momentarily returns to a level within SLO, the duration timer resets.
      - id: trip-windows
        name: Over two windows
        plain: Choose it for a busy service with a promise to keep. The failure rate must be over the limit in a long window and in a short one. Here it goes off 11 minutes into a bad spell and stops 5 minutes after the end. Wrong at quiet times, because a few failures then look like a high rate.
        sources:
          - work: google-sre-workbook-alerting-on-slos
            quote: you can send a page-level alert when you exceed the 14.4x burn rate over both the previous one hour and the previous five minutes
          - work: google-sre-workbook-alerting-on-slos
            quote: In most cases, we believe that the multiwindow, multi-burn-rate alerting technique is the most appropriate approach to defending your application’s SLOs.
            flag: Google recommends several such pairs, each with its own limit. We show one.
          - work: google-sre-workbook-alerting-on-slos
            quote: However, these approaches can cause problems for systems that receive a low rate of requests. … if a system receives 10 requests per hour, then a single failed request results in an hourly error rate of 10%.
      - id: trip-late
        name: On the likely final count
        plain: Choose it when the newest figures are always incomplete. The count so far can look safe only because cases are missing. Trip when even the low end of the estimate is over the limit. Use the middle estimate when a miss costs more than a false alarm. Wrong when the reporting delay has just changed.
        sources:
          - work: jersakova-et-al-nowcasting-under-reporting-lag
            quote: a statistical alerting system which is triggered when there is high confidence the reported positive test counts are above a threshold value
          - work: jersakova-et-al-nowcasting-under-reporting-lag
            quote: Any approach that models the reporting behaviour to make a nowcast will not perform well in such cases
            flag: The advice to use the middle estimate is our reading.
  - label: Levels
    items:
      - id: level-one
        name: One limit
        plain: Choose it when there is one thing to do, such as reply next. A single limit gives no warning on the way to it.
        sources:
          - work: bach-et-al-dashboard-design-patterns
            quote: Thresholds make an explicit judgment about a data point
            flag: Names the option. When to choose it is our reading.
      - id: level-bands
        name: Named bands
        plain: Choose it when each level calls for a different action. Give each band a name as well as a colour. The US Air Quality Index has six, and its guide for schools gets stricter as the band rises.
        sources:
          - work: airnow-aqi-basics
            quote: The AQI is divided into six categories. Each category corresponds to a different level of health concern. Each category also has a specific color.
            flag: When to choose it, and the advice to name each band, are our reading.
          - work: airnow-outdoor-guidance-for-schools
            page: p. 1
            quote: Consider moving longer or more intense activities indoors or rescheduling them to another day or time. … Move all activities indoors or reschedule them to another day.
sources:
  - work: bach-et-al-dashboard-design-patterns
    quote: Thresholds make an explicit judgment about a data point
---
