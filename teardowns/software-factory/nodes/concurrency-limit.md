---
term: Concurrency limit
aka: [WIP limit, parallelism cap, concurrency group]
kind: knob
plain: A bound on how many runs or jobs may be active together for one key, repository, branch, or resource.
does: Prevents conflicting runs and keeps the runner pool and review queue within capacity.
ask: What is the key, how many runs may be active, and should a new run wait, replace, or cancel an older one?
cues:
  - A concurrency group name
  - A counter or queue badge
  - A cancel-in-progress or pending policy
range: One active run per group, a small fixed worker pool, or a larger queue with explicit cancellation rules.
trouble: Parallel runs edit the same target, stale runs consume capacity, or the cap hides a slow downstream gate.
at: [-0.27, 0.18, 0.06]
links:
  - {to: work-claim, rel: see also}
  - {to: throttle, rel: see also}
pattern: pattern-accelerator-brake
variants:
  - label: "When a new run arrives"
    items:
      - id: arrive-wait
        name: "It waits its turn"
        plain: "Every run stays in line and runs in turn. Choose it when each run is separate work that must happen, such as one run for each ticket. A burst can still overflow: GitHub cancels new runs after 100 are waiting."
        sources:
          - work: github-actions-concurrency
            page: "Using concurrency in different scenarios"
            quote: "Up to 100 jobs or workflow runs can be pending in the concurrency group. When the queue is full, any additional jobs or workflow runs are canceled."
            flag: "The page gives the behaviour. When to choose it is an inference."
      - id: arrive-replace
        name: "It replaces the one waiting"
        plain: "The active run finishes, and only the newest waiting run is kept. This is GitHub’s default. Choose it when the newest run covers everything the older one would have done. It silently drops work when each run belongs to a different ticket."
        sources:
          - work: github-actions-concurrency
            page: "Using concurrency in different scenarios"
            quote: "By default, any existing pending job or workflow in the same concurrency group will be canceled and the new queued job or workflow will take its place."
            flag: "The page gives the behaviour. When to choose it is an inference."
      - id: arrive-cancel
        name: "It cancels the one running"
        plain: "The active run stops and the new one starts. Choose it for checks on a branch that has just received a newer commit. Do not use it on a release branch, where a half-finished run can do harm."
        sources:
          - work: github-actions-concurrency
            page: "Using concurrency in different scenarios"
            quote: "you can do this if you would like to cancel in-progress jobs on development branches but not on release branches"
            flag: "The page gives the two branches. The reason is an inference."
sources:
  - work: github-actions-concurrency
    page: Using concurrency in different scenarios
    quote: You can use `jobs.<job_id>.concurrency` to ensure that only a single job or workflow using the same concurrency group will run at a time.
  - work: atlassian-wip-limits
    page: What are WIP limits?
    quote: In agile development, work in progress (WIP) limits set the maximum amount of work that can exist in each status of a workflow.
---
