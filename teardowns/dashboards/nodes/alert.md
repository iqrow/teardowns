---
term: Actionable alert
aka: [notifications, paging, on-call alert, email alert, ticket]
kind: part
plain: An interruption for a condition that needs someone to respond.
does: Name the affected queue, the owner and the next action. Leave information that can wait in the view.
ask: Who will do what differently because this appeared now?
cues: [Named recipient, Link to affected cases]
trouble: Every overdue row also emails the whole team.
at: [-2.25, 0.55, 0.09]
variants:
  - label: Urgency
    items:
      - id: urgent-page
        name: Interrupt now
        plain: Choose it when harm is happening or close, and someone can act on it now. A person can react with urgency only a few times a day, so keep these rare.
        sources:
          - work: rob-ewaschuk-monitoring-distributed-systems
            quote: Does this rule detect an otherwise undetected condition that is urgent, actionable, and actively or imminently user-visible?
          - work: rob-ewaschuk-monitoring-distributed-systems
            quote: Every time the pager goes off, I should be able to react with a sense of urgency. I can only react with a sense of urgency a few times a day before I become fatigued.
      - id: urgent-task
        name: Open a task
        plain: Choose it when the problem is real and can wait until the next working day.
        sources:
          - work: google-sre-workbook-alerting-on-slos
            quote: If an issue will exhaust the error budget within hours or a few days, sending an active notification is appropriate. Otherwise, a ticket-based notification to address the alert the next working day is more appropriate.
      - id: urgent-page-only
        name: Leave it on the dashboard
        plain: Choose it for problems that are real but not yet serious. Wrong as an email, because the messages pile up as noise.
        sources:
          - work: rob-ewaschuk-monitoring-distributed-systems
            quote: Email alerts are of very limited value and tend to easily become overrun with noise; instead, you should favor a dashboard that monitors all ongoing subcritical problems
sources:
  - work: rob-ewaschuk-monitoring-distributed-systems
    quote: Can I take action in response to this alert? Is that action urgent
---
