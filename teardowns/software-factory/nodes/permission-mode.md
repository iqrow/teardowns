---
term: Permission mode
aka:
  - approval mode
  - tool approval setting
  - auto-approve policy
  - skip permissions
  - yolo mode
kind: knob
plain: The setting that decides which tool calls run automatically and which stop for a permission request.
does: An AFK run has nobody to answer a permission request, so pre-approve safe tools and let the sandbox contain what those tools can reach.
ask: Which tool calls may run unattended, and which must wait for a person?
cues:
  - A mode selector such as read-only, default, auto-edit, or full-auto
  - An allowed-tools list in a headless command
  - A paused run showing a permission request
range: "Default while a person watches. For a run that nobody watches, only approved tools, or full-auto inside a sandbox."
trouble: "A run waits on a person who is away, or a loose mode lets an agent edit files and run commands you meant to review first."
at: [0.55, 0.86, 0.14]
links:
  - {to: security-boundary, rel: see also}
  - {to: least-privilege, rel: see also}
variants:
  - label: "Mode"
    items:
      - id: mode-read-only
        name: "Read-only (plan)"
        plain: "The agent reads freely and its edits are blocked. Choose it for research, planning and review. Do not count on it as a wall. Some tools still run shell commands in this mode, and such a command can change files."
        sources:
          - work: matt-pocock-ai-coding-dictionary
            page: "Permission mode"
            url: https://www.aihero.dev/ai-coding-dictionary/permission-mode
            quote: "Read-only / plan | Auto | Blocked | Research, planning, reviewing"
          - work: claude-code-permission-modes
            page: "Analyze before you edit with plan mode"
            quote: "Edits through Claude’s file tools are usually blocked until you approve the edit or the plan, but a shell command that runs during planning can change your files."
      - id: mode-approved-only
        name: "Only approved tools"
        plain: "The tools on your list run, and any other call that needs approval is refused, so nothing waits. Choose it for an unattended run when you can list in advance what it needs. If the list misses a tool the job needs, the agent has to do without it."
        sources:
          - work: claude-code-permission-modes
            page: "Deny tool calls that need approval with dontAsk mode"
            quote: "Use this mode for CI pipelines or restricted environments where you pre-define what Claude may do."
          - work: claude-code-permission-modes
            page: "Deny tool calls that need approval with dontAsk mode"
            quote: "Claude Code auto-denies every tool call that would otherwise prompt you"
            flag: "What happens when the list is too short is an inference."
      - id: mode-default
        name: "Default (ask)"
        plain: "Reads are automatic and writes ask first. Choose it for daily work with a person at the screen. In an unattended run nobody answers, so the run waits or the call is refused, depending on the tool."
        sources:
          - work: matt-pocock-ai-coding-dictionary
            page: "Permission mode"
            url: https://www.aihero.dev/ai-coding-dictionary/permission-mode
            quote: "Default | Auto | Ask | Day-to-day supervised work"
          - work: matt-pocock-ai-coding-dictionary
            page: "Permission request"
            url: https://www.aihero.dev/ai-coding-dictionary/permission-request
            quote: "The agent sits blocked until you answer, which is fine while you're watching and a problem when you're not."
          - work: anthropic-claude-code-headless
            page: "Auto-approve tools"
            url: https://code.claude.com/docs/en/headless
            quote: "a call that needs approval is denied unless something approves it"
      - id: mode-auto-edit
        name: "Auto-edit"
        plain: "File edits are automatic and shell commands ask. Choose it for mechanical changes in a repository you trust."
        sources:
          - work: matt-pocock-ai-coding-dictionary
            page: "Permission mode"
            url: https://www.aihero.dev/ai-coding-dictionary/permission-mode
            quote: "Auto-edit | Auto | Edits auto, shell asks | Trusted repos, mechanical changes"
      - id: mode-reviewed
        name: "A model blocks risky actions"
        plain: "Reads and most edits in the working folder run. A second model checks the other actions in place of a person and blocks the ones it judges risky. Choose it for long tasks where constant questions wear people down. Claude Code does not require a sandbox for this mode, but says one adds defence in depth."
        sources:
          - work: claude-code-permission-modes
            page: "Eliminate permission prompts with auto mode"
            quote: "A classifier model reviews actions before they run and blocks the ones it judges risky"
          - work: claude-code-permission-modes
            page: "How auto mode evaluates actions"
            quote: "Read-only actions and file edits in your working directory are auto-approved, except writes to protected paths."
          - work: claude-code-permission-modes
            page: "Available modes"
            quote: "auto | Everything, with background safety checks | Long tasks, reducing prompt fatigue"
          - work: claude-code-permission-modes
            page: "Common setups"
            quote: "None; a sandbox or container adds defense in depth"
      - id: mode-full-auto
        name: "Full-auto"
        plain: "Nothing asks. Choose it for unattended runs inside a sandbox. Stripe runs its agents this way because a mistake stays inside one throwaway machine. It is wrong on a machine that holds your own credentials."
        sources:
          - work: matt-pocock-ai-coding-dictionary
            page: "Permission mode"
            url: https://www.aihero.dev/ai-coding-dictionary/permission-mode
            quote: "\"Yolo\" / full-auto | Auto | Auto | Sandboxes, AFK runs"
          - work: stripe-minions-part-2
            page: "The agent"
            quote: "any mistakes an agent might make are confined to the limited blast radius of one devbox, so we can safely run the agent with full permissions and skip confirmation prompts"
          - work: stripe-minions-part-2
            page: "Devboxes, hot and ready"
            quote: "Full autonomy also requires the agent to be systematically isolated from acting destructively over privileged or sensitive machines, especially with a human’s personal credentials."
sources:
  - work: matt-pocock-ai-coding-dictionary
    page: Permission mode
    url: https://www.aihero.dev/ai-coding-dictionary/permission-mode
    quote: "The permission-gating slice of an agent mode — which tool calls trigger a permission request and which run automatically."
  - work: matt-pocock-ai-coding-dictionary
    page: Permission mode
    url: https://www.aihero.dev/ai-coding-dictionary/permission-mode
    quote: "Read-only / plan | Auto | Blocked | Research, planning, reviewing"
  - work: matt-pocock-ai-coding-dictionary
    page: Permission mode
    url: https://www.aihero.dev/ai-coding-dictionary/permission-mode
    quote: "Default | Auto | Ask | Day-to-day supervised work"
  - work: matt-pocock-ai-coding-dictionary
    page: Permission mode
    url: https://www.aihero.dev/ai-coding-dictionary/permission-mode
    quote: "Auto-edit | Auto | Edits auto, shell asks | Trusted repos, mechanical changes"
  - work: matt-pocock-ai-coding-dictionary
    page: Permission mode
    url: https://www.aihero.dev/ai-coding-dictionary/permission-mode
    quote: "\"Yolo\" / full-auto | Auto | Auto | Sandboxes, AFK runs"
  - work: matt-pocock-ai-coding-dictionary
    page: Permission request
    url: https://www.aihero.dev/ai-coding-dictionary/permission-request
    quote: "The model produces a tool call; instead of running it immediately, the harness pauses and asks."
  - work: matt-pocock-ai-coding-dictionary
    page: AFK
    url: https://www.aihero.dev/ai-coding-dictionary/afk
    quote: "Usually requires a permissive permission mode plus sandboxing to be safe."
  - work: matt-pocock-ai-coding-dictionary
    page: Sandbox
    url: https://www.aihero.dev/ai-coding-dictionary/sandbox
    quote: "The safety substrate that makes AFK practical."
  - work: matt-pocock-ai-coding-dictionary
    page: Sandbox
    url: https://www.aihero.dev/ai-coding-dictionary/sandbox
    quote: "Permissions ask before an action runs; a sandbox limits what the action can reach if it does run."
  - work: matt-pocock-ai-coding-dictionary
    page: Permission mode
    url: https://www.aihero.dev/ai-coding-dictionary/permission-mode
    quote: "Too loose, and the agent edits files and runs commands you'd have wanted to see first."
  - work: matt-pocock-ai-coding-dictionary
    page: Permission request
    url: https://www.aihero.dev/ai-coding-dictionary/permission-request
    quote: "The agent sits blocked until you answer, which is fine while you're watching and a problem when you're not."
  - work: anthropic-claude-code-headless
    page: Start faster with bare mode
    quote: "This example runs a one-off summarize task in bare mode and pre-approves the Read tool so the call completes without a permission prompt:"
---
