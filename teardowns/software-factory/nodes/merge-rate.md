---
term: Merge rate
aka:
  - merge share
  - accepted PR rate
kind: measure
plain: The share of agent-assisted pull requests that merge during a stated period. Keep the denominator and time window fixed when comparing task types or throttles.
does: Shows how much generated work survives checks and review to become repository history.
ask: Of the agent pull requests opened in this window, how many merged, closed, or remain open?
cues:
  - A dashboard percentage labelled merged over opened agent PRs
  - Counts for merged, closed, and open pull requests
  - A trend split by task type or model
range: "In Watanabe’s sample of 567 Claude Code pull requests, 83.8% merged. Of those merged requests, 54.9% went in unchanged."
trouble: A merge counts even when the promised speedup never appears. Qi and colleagues reran 30 merged performance fixes selected because they changed tests. Only 18 met the study’s delivery criterion. For a speed claim, compare both revisions on the same workload.
at: [-0.5, 0.46, 0.12]
sources:
  - work: qi-merged-not-measured
    page: "Abstract and study design"
    quote: "of the 30 merged fixes, 18 met our delivery criterion, 3 fell short of the claim, 9 showed no significant gain or regressed"
  - work: watanabe-agentic-coding-pull-requests
    page: Abstract
    quote: "The results indicate that 83.8% of these agent-assisted PRs are eventually accepted and merged by project maintainers, with 54.9% of the merged PRs are integrated without further modification."
---
