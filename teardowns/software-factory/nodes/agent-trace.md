---
term: Agent trace
aka: [span tree, model trace, tool trace, agent trajectory, review evidence]
kind: measure
plain: A trace links one run's model requests, tool calls, and hooks into a parent-child timeline. It keeps the agent's internal path attached to the run.
does: Shows where the model waited, which tool acted, and which child operation caused a failure or cost. Estes and colleagues propose linking each review claim to the steps behind it. For a bug fix, link the failing test before the edit and the passing rerun after it. A reviewer can then check whether both runs exercised the same case.
ask: Which model call or tool span changed the run's outcome?
cues:
  - "A root interaction span with nested model and tool spans"
  - "Span duration, status, model, tool name, and run identifier"
  - "A trace link from the run page to the telemetry backend"
range: Record a root interaction span with child model, tool, and hook spans. Keep prompts, tool arguments, and results opt-in and redacted by default.
trouble: "Spans start new traces, tool calls are missing, retries are invisible, or sensitive content is recorded without a policy."
at: [0, 0.34, 0.2]
links:
  - {to: pull-request, rel: see also}
  - {to: run-log, rel: see also}
  - {to: token-cost, rel: see also}
sources:
  - work: estes-review-trajectory
    page: "Abstract"
    quote: "we propose a method to create short, extracted summaries in which each item is traceable to its corresponding trajectory steps."
  - work: claude-code-monitoring
    page: Span hierarchy
    quote: "A user prompt that starts a turn opens a claude_code.interaction root span. API calls, tool calls, and hook executions are recorded as that span’s children."
  - work: langfuse-data-model
    page: Observations and Traces
    quote: "A `trace` represents a single request or operation, for example one chatbot interaction from the user's question to the final response."
  - work: matt-pocock-ai-coding-dictionary
    page: Tool call
    url: https://www.aihero.dev/ai-coding-dictionary/tool-call
    quote: "The model's output naming a tool and its arguments — just structured text. The harness has to read it and execute."
  - work: matt-pocock-ai-coding-dictionary
    page: Model provider request
    url: https://www.aihero.dev/ai-coding-dictionary/model-provider-request
    quote: "One round-trip from the harness to the model provider. The harness sends the current context; the provider returns one response (a tool call or a final answer)."
---
