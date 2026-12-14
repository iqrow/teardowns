---
term: Alert fatigue
kind: loop
plain: Repeated interruptions can train people to ignore them. Imagine that each missed alert leaves a case waiting, the case crosses another threshold and another reminder fires. This can amplify the noise.
does: Group repeats about the same incident. Review alerts that prompted no useful action before adding more reminders.
ask: Do ignored alerts generate yet more copies?
cues: [Repeated notices for one case, Unresolved cases still trigger reminders]
trouble: A real breach disappears among reminders.
at: [-1.3, -1, 0.09]
loop:
  type: reinforcing
  through: [alert, triage, threshold, metrics]
sources:
  - work: rob-ewaschuk-monitoring-distributed-systems
    quote: When pages occur too frequently, employees second-guess, skim, or even ignore incoming alerts
---
