---
term: Factory evals
aka:
  - eval suite
  - regression evals
  - replayed tickets
  - blinded ablation
  - negative control
kind: process
plain: A fixed set of past tickets and scenarios that the factory reruns after any change to its models, prompts, tools or gates. Regression tasks should keep passing at close to 100%. Capability tasks show whether the change made the factory better at work it used to fail. To test an instruction, run the same tickets with and without it, keeping the model fixed. Decide what counts as a win up front. Hide which version produced each patch from the person grading it.
does: Shows whether a change to the factory helped or hurt before the change meets real tickets.
ask: Which past tasks prove the factory still works, and what result blocks a change to the factory?
cues:
  - A suite of past tickets with known good outcomes
  - A migration checklist tested on both a schema change and a typo fix
  - A factory change held back by a failing regression eval
trouble: The checklist catches a missed migration, but the agent also starts a database review for a spelling correction. That unrelated ticket is the negative control.
at: [0.575, 1.07, 0.06]
links:
  - {to: instructions, rel: see also}
  - {to: improvement-loop, rel: see also}
  - {to: model-choice, rel: see also}
sources:
  - work: lauren-tan-no-prose
    page: 3. Run a blinded ablation eval on surviving prose
    quote: Grade blinded diffs and built artifacts only.
  - work: lauren-tan-eval
    page: "1. Frame and preregister"
    quote: "Add a negative-control task when the edit could over-trigger or bloat unrelated work."
  - work: anthropic-demystifying-evals
    page: Demystifying evals for AI agents
    quote: "Once evals exist, you get baselines and regression tests for free"
  - work: anthropic-demystifying-evals
    page: Demystifying evals for AI agents
    quote: "Regression evals ask, ‘Does the agent still handle all the tasks it used to?’ and should have a nearly 100% pass rate."
  - work: ai-engineering-chip-huyen
    page: "Agents, adapted from the Agents section of the book (author's blog)"
    url: https://huyenchip.com/2025/01/07/agents
    quote: "To evaluate an agent, identify its failure modes and measure how often each of these failure modes happens"
---
