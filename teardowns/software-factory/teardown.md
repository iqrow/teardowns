---
title: Software factory
prompt: I want agents to turn tickets into merged code while I'm away
root: software-factory
assembly:
  - title: Pick the problem and the level
    text: Start from one problem the team has now, such as untriaged tickets or pull requests waiting for review. Choose how far agents may go without a human, where the human comes back in, and how each agent is recognisable. Plan to buy the services and build the tasks.
    adds: [start-slow, buy-vs-build, autonomy-level, human-re-entry, agent-persona, slop]
    makes: factory-design
  - title: Fill the ticket tracker slot
    text: Choose where tickets live and which labels or statuses route work to a task. Connect the sources that file tickets from outside, and decide what stops each one filing the same ticket twice.
    adds: [ticket, routing-label, comment-thread, ticket-source]
    makes: ticket-tracker
  - title: Fill the git host slot
    text: Give the factory its own bot identity, protect the main branch with required checks and reviews, and send signed webhooks to the orchestrator. In a shared thread, record who authorised each action even when the same bot posts every update.
    adds: [pull-request, bot-identity, branch-protection, webhook]
    makes: git-host
  - title: Draw the security boundary
    text: Treat every ticket, comment and web page as untrusted input, and give each run only the permissions its task needs.
    adds: [prompt-injection, least-privilege]
    makes: security-boundary
  - title: Set up a disposable runner inside the boundary
    text: Give every run a fresh machine or container inside the security boundary, with a timeout, an optional cache, scoped secrets and a narrow network allowlist.
    adds: [disposable-environment, run-timeout, cache, network-egress, secrets, security-boundary]
    makes: runner
  - title: Install the brakes
    text: Make types, lint and tests a required check, and add an automated review run with a try cap on rework. Keep human review on every pull request for now. Give reviewers a short introduction and link the evidence behind each claim.
    adds: [automated-checks, automated-review, review-rework-loop, human-review]
    makes: brakes
  - title: Configure the coding agent
    text: Pick the harness, the model and how much reasoning effort it spends. Pre-approve the tools an unattended run needs, because nobody is there to answer a permission request, and let the sandbox limit what they can reach. Size each task so it fits one fresh context window.
    adds: [agent-harness, model-choice, effort, context-window, permission-mode]
    makes: coding-agent
  - title: Write the first task
    text: Define the task's trigger, its work, the coding agent that runs it, the run it triggers next and where a human re-enters.
    adds: [run, run-chain]
    makes: task
  - title: Wire the orchestrator
    text: Map each trigger to a task, decide who may set it off, record every run's state, and claim work so two runs never do the same job. Decide where the work starts again when a run stops half way. Set the concurrency limit, the throttle, the try cap and the budget cap low.
    adds: [trigger, run-state, run-recovery, work-claim, concurrency-limit, throttle, try-cap, budget-cap]
    makes: orchestrator
  - title: Measure the factory
    text: Track how many agent pull requests merge, how long work waits, how often merged changes fail, and how long the review queue is. Pair each claimed improvement with a result. For a speedup, rerun the same workload before and after the patch.
    adds: [merge-rate, lead-time, change-failure-rate, review-queue]
    makes: factory-metrics
  - title: Watch the runs
    text: Read each run's log on the run page. Add traces and token cost when the run page cannot explain a failure or a bill, and show the factory's metrics beside them.
    adds: [run-log, agent-trace, token-cost, factory-metrics]
    makes: observability
  - title: Make the codebase agent-ready
    text: Give agents a short map, a glossary, one verify command and a CLI that drives the app. Turn recurring review comments into checks. Try a known violation before retiring the written rule.
    adds: [codebase-health, instructions, shared-vocabulary, verify-command, control-cli, tool-access, ratchet]
    makes: agent-ready-codebase
  - title: Build verification
    text: Write a spec for each piece of work and turn it into scenarios. Keep some scenarios where the author cannot see them, and stand up twins of outside services. Each run proves its own change, then a separate verifier scores it against the scenarios over several trials, because the same ticket can give a different change on each run.
    adds: [spec, scenario, holdout-scenario, digital-twin, self-verification, satisfaction, non-determinism]
    makes: verification
  - title: Merge by risk
    text: Label each change by what it composes, extends or adds. Let agents merge low-risk work once checks and evidence pass, and keep a person on high-risk changes and on the gates. Widen the policy only as the evidence holds.
    adds: [risk-class, merge-policy, review-bottleneck]
    makes: brakes
  - title: Open the throttle and run in parallel
    text: Replay past tickets when the factory changes. Try a new instruction on a ticket it should help and one it should leave alone. Grade the patches without seeing which version produced them. As results hold up, give parallel workers a shared plan and separate worktrees. Put a merge queue in front of the main branch once many changes are ready at the same time. Try a change across many repositories on a few of them first. Watch the review queue and keep people responsible for irreversible decisions.
    adds: [ticket-tracker, git-host, orchestrator, runner, coding-agent, agent-ready-codebase, task, verification, brakes, observability, factory-design, parallel-runs, merge-queue, large-scale-change, human-role, factory-evals, trust-loop, improvement-loop]
    makes: software-factory
---

A ticket says the search page is slow. An agent changes a query, the checks pass and the pull request merges. Did search get faster? A reviewer needs the same workload run against both versions. The merge button alone can’t answer the question.

A software factory connects a trigger, a coding agent and a place to run it with the checks that decide what ships. Start with one kind of ticket and a person reviewing every change. Give the agent a way to reproduce the problem, test its fix and show the result. Keep some scenarios out of the agent’s view for an independent check. When a reviewer catches a recurring mistake, turn it into a test and replay old tickets to see whether the next run improves. That evidence helps the team decide which changes can merge automatically.
