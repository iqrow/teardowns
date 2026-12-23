---
term: "Run recovery"
aka:
  - "resume a run"
  - "restart after a crash"
  - "durable execution"
  - "half-finished run"
  - "interrupted run"
kind: process
plain: "What happens to the work when a run stops part way: the machine dies, the model provider fails, or the run fills its context window. Decide in advance where the work starts again and which steps may safely happen twice. When a large-scale change stops half way, use its tracking page to see which targets still need a run."
does: "Stops an interruption from losing the work or doing it twice."
ask: "What did the stopped run already change outside itself, and is that safe to repeat?"
cues:
  - "The same step shown twice on one run page"
  - "A progress file and commits that a new session reads first"
  - "A stopped run whose branch still holds its commits"
range: "Save progress after each piece of work, and make any step that pushes or sends safe to run twice."
trouble: "A retry repeats a push or a message, or a new session sees some progress and declares the whole job done."
at: [-0.62, 0.55, 0.06]
links:
  - {to: try-cap, rel: see also}
  - {to: run-state, rel: see also}
  - {to: work-claim, rel: see also}
  - {to: human-re-entry, rel: see also}
  - {to: context-window, rel: see also}
pattern: pattern-stateless-worker
variants:
  - label: "After a run stops"
    items:
      - id: recover-retry
        name: "Retry the step"
        plain: "The orchestrator runs the failed step again. A workflow engine can retry one step by itself. A simple retry may run the whole prompt again. Choose it for a short outside fault, such as a model provider that stops answering. If the step already pushed or sent something, first make sure a repeat does no harm."
        sources:
          - work: cursor-cloud-agent-lessons
            page: "Long-running agents need durable execution"
            quote: "Our current agent loop on Temporal can survive blips in inference reliability, pod hibernation and resumption"
          - work: upstash-background-agents
            page: "Do long-running agents need a separate workflow engine?"
            quote: "a task that already produced partial side effects, like a pushed commit or a sent request, should be safe to run twice"
          - work: upstash-background-agents
            page: "Do long-running agents need a separate workflow engine?"
            quote: "A retry re-runs the whole prompt on any error"
          - work: upstash-background-agents
            page: "Do I need a workflow engine like Temporal for a background agent?"
            quote: "add a workflow engine when you need step-level retries across many services"
      - id: recover-resume
        name: "Resume the session"
        plain: "The saved conversation and files come back and the agent carries on. Choose it for a long run, where starting again is slow and costly. Saved files return, but a server or test that was running does not."
        sources:
          - work: anthropic-multi-agent-research
            page: "Production reliability and engineering challenges"
            quote: "restarts are expensive and frustrating for users. Instead, we built systems that can resume from where the agent was when the errors occurred."
          - work: upstash-background-agents
            page: "How should a background agent handle idle time?"
            quote: "That field shows the limit of pause and resume: state comes back, a running process does not."
      - id: recover-fresh
        name: "Start fresh from notes"
        plain: "A new session reads the commits and a progress file, then takes the next piece. Choose it when the work is too big for one context window. It fails when the last session left a half-built feature and no notes, because the new one has to guess."
        sources:
          - work: anthropic-long-running-harnesses
            page: "Getting up to speed"
            quote: "Read the git logs and progress files to get up to speed on what was recently worked on."
          - work: anthropic-long-running-harnesses
            page: "The long-running agent problem"
            quote: "leaving the next session to start with a feature half-implemented and undocumented. The agent would then have to guess at what had happened"
          - work: anthropic-long-running-harnesses
            page: "Effective harnesses for long-running agents"
            quote: "Because context windows are limited, and because most complex projects cannot be completed within a single window, agents need a way to bridge the gap between coding sessions."
      - id: recover-discard
        name: "Throw it away"
        plain: "The branch is dropped and the change is made again from the start. Choose it when a new attempt is cheap, as with one piece of a large-scale change. It stops being cheap when every piece is affected."
        sources:
          - work: software-engineering-google
            page: "ch. 22, Cattle Versus Pets"
            url: https://abseil.io/resources/swe-book/html/ch22.html
            quote: "Having automation means that tooling can be updated and new changes generated at very low cost, so losing a few cattle now and then isn’t a problem."
          - work: software-engineering-google
            page: "ch. 22, Cattle Versus Pets"
            url: https://abseil.io/resources/swe-book/html/ch22.html
            quote: "rolled back or otherwise rejected at any given time with little cost unless the entire herd is affected"
      - id: recover-person
        name: "Hand it to a person"
        plain: "The run stops and a person gets the branch. Choose it when the allowed tries are used up. Stripe does this after the second push and round of checks, because more rounds bring less and less."
        sources:
          - work: stripe-minions-part-2
            page: "… and iterate"
            quote: "After the second push and CI run, we send the branch back to its human operator for manual scrutiny."
          - work: stripe-minions-part-2
            page: "… and iterate"
            quote: "there are diminishing marginal returns if an LLM is running against indefinitely many rounds of a full CI loop"
sources:
  - work: cursor-cloud-agent-lessons
    page: "Long-running agents need durable execution"
    quote: "running in a VM creates exposure to disruptions like inference provider outages, pods needing to be replaced, and EC2 nodes going down"
  - work: anthropic-long-running-harnesses
    page: "The long-running agent problem"
    quote: "a later agent instance would look around, see that progress had been made, and declare the job done"
  - work: anthropic-long-running-harnesses
    page: "Incremental progress"
    quote: "ask the model to commit its progress to git with descriptive commit messages and to write summaries of its progress in a progress file"
  - work: upstash-background-agents
    page: "Do long-running agents need a separate workflow engine?"
    quote: "an in-progress loop dies with its process, and restarting interrupted work safely stays the application's job"
  - work: spotify-coding-no-longer-constraint
    page: "Meet Honk, our background coding agent"
    quote: "A team running a migration can see at a glance how many PRs have been created, how many have been merged, and which ones need attention."
---
