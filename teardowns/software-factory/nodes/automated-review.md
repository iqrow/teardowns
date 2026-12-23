---
term: Automated review
aka:
  - agent review
  - second opinion
  - LLM as a judge
  - scope creep check
kind: process
plain: A separate run checks a proposed change with fresh context and reports findings before human review.
does: Adds a second, independent judgement, so the run that wrote the change is not the only one that checks it.
ask: Is the reviewer separate enough to catch what the author missed, and does it report evidence for each finding?
cues:
  - A review check authored by a different bot or run
  - Findings linked to changed lines with severity and evidence
  - A second review status beside deterministic checks
at: [-0.58, 0.74, 0.12]
links:
  - {to: human-review, rel: see also}
  - {to: review-rework-loop, rel: see also}
variants:
  - label: "What it checks"
    items:
      - id: review-scope-judge
        name: "Scope judge"
        plain: "Compares the diff with the original request and turns down work nobody asked for, such as extra refactoring or a disabled test. Choose it when agents do more than the prompt asked. At Spotify it stopped about a quarter of sessions, and the agent recovered in half of those. That is no measure of how often the judge is right. Spotify had not tested that yet."
        sources:
          - work: spotify-honk-part-3
            page: "Using LLMs in the verification loops"
            quote: "It uses the diff of the proposed change and the original prompt, and sends them to an LLM for evaluation."
          - work: spotify-honk-part-3
            page: "Using LLMs in the verification loops"
            quote: "trying to solve problems that weren’t strictly in their prompt, like refactoring code or disabling flaky tests"
          - work: spotify-honk-part-3
            page: "Using LLMs in the verification loops"
            quote: "the judge vetoes about a quarter of them. When that happens, the agent is able to course correct half the time"
          - work: spotify-honk-part-3
            page: "Using LLMs in the verification loops"
            quote: "We have yet to invest in evals for our judge."
      - id: review-generalist
        name: "One general reviewer"
        plain: "One reviewer reads the whole diff. Choose it for a small, ordinary change. Size alone is a bad guide. Cloudflare gives any change to login or encryption files its full team, however short the diff."
        sources:
          - work: cloudflare-ai-code-review
            page: "Risk tiers: don't send the dream team to review a typo fix"
            quote: "You don't need seven concurrent AI agents burning Opus-tier tokens to review a one-line typo fix in a README."
          - work: cloudflare-ai-code-review
            page: "Risk tiers: don't send the dream team to review a typo fix"
            quote: "anything touching auth/, crypto/, or file paths that sound even remotely security-related always trigger a full review"
      - id: review-specialists
        name: "A team of specialists"
        plain: "Several reviewers each look for one kind of fault, such as security or speed, and a coordinator merges their findings into one comment. Choose it for a large or sensitive change. On a typo it only adds cost."
        sources:
          - work: cloudflare-ai-code-review
            page: "Orchestrating AI Code Review at scale"
            quote: "These specialists are managed by a coordinator agent that deduplicates their findings, judges the actual severity of the issues, and posts a single structured review comment."
          - work: cloudflare-ai-code-review
            page: "Risk tiers: don't send the dream team to review a typo fix"
            quote: "anything touching auth/, crypto/, or file paths that sound even remotely security-related always trigger a full review"
          - work: cloudflare-ai-code-review
            page: "Risk tiers: don't send the dream team to review a typo fix"
            quote: "You don't need seven concurrent AI agents burning Opus-tier tokens to review a one-line typo fix in a README."
sources:
  - work: anthropic-claude-code-best-practices
    page: Give Claude a check to run
    quote: "/code-review reviews the diff in a fresh subagent that hasn’t seen your conversation."
  - work: addy-osmani-agentic-code-review
    page: The tools are good, but not always for the reason they advertise
    quote: "A second model with different priors genuinely catches real bugs, and it catches a lot of them"
  - work: software-engineering-google
    page: Critique
    url: https://abseil.io/resources/swe-book/html/ch19.html
    quote: "Uploading a snapshot of the change triggers code analyzers"
  - work: anthropic-building-effective-agents
    page: Agents in practice
    quote: "However, whereas automated testing helps verify functionality, human review remains crucial for ensuring solutions align with broader system requirements."
  - work: gene-kim-steve-yegge-vibe-coding
    url: https://itrevolution.com/articles/from-line-cookto-head-chef-orchestrating-ai-teams/
    page: "From Line Cook to Head Chef: Orchestrating AI Teams (book excerpt)"
    quote: "Generators and verifiers: Separate concerns by creating dedicated agents for implementation versus testing."
  - work: lauren-tan-pstack
    page: When the night holds a queue, not a task
    url: https://raw.githubusercontent.com/cursor/plugins/9580c23696ac8d7abed0c166f2f9918800afb819/pstack/docs/guide/07-overnight.md
    quote: "Each PR gets one owner agent that carries it from build through merge, and no owner merges on its own verdict. A swarm of fresh verifiers checks the owner's code-ready head."
  - work: lauren-tan-pstack
    page: Land the stack with Shipping
    url: https://raw.githubusercontent.com/cursor/plugins/9580c23696ac8d7abed0c166f2f9918800afb819/pstack/docs/guide/06-verify-and-ship.md
    quote: "the agent that judges a change is never the one that wrote it."
  - work: matt-pocock-software-factory-skill
    page: Start slow
    quote: "a separate run that reads the diff cold against the codebase's standards and the ticket, when there is one."
  - work: matt-pocock-ai-coding-dictionary
    page: Automated review
    url: https://www.aihero.dev/ai-coding-dictionary/automated-review
    quote: "An agent reviewing another agent's work, often with a different model or system prompt. Non-deterministic: it forms a judgement."
  - work: matt-pocock-ai-coding-dictionary
    page: Automated review
    url: https://www.aihero.dev/ai-coding-dictionary/automated-review
    quote: "A reviewer with a fresh context window has none of that attachment: it sees the diff the way a stranger would, which is what review depends on."
  - work: matt-pocock-ai-coding-dictionary
    page: Sycophancy
    url: https://www.aihero.dev/ai-coding-dictionary/sycophancy
    quote: "Biased framing — review skews positive when you signal you wrote it; negative when you signal someone else did. Same artifact, different verdict."
---
