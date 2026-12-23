---
term: Runner
aka: [worker, execution environment, build machine, server, box, sandbox]
kind: part
plain: The disposable machine or container that executes one run. It supplies the filesystem, tools, network path, and credentials that the task can reach.
does: Turns a queued run into an isolated working copy and returns its files, status, and evidence.
ask: What can this run reach, and what survives when it ends?
cues:
  - "The runner image, machine size, and status appear on the run page"
  - "A fresh workspace path and a run timer"
  - "Runner labels or a sandbox provider on the run page"
range: "One runner per run is the safe default. Choose a CI worker, a sandbox API, a bundled agent platform, a worker you operate, your own container cluster, or a local worktree for a few runs on one machine."
trouble: "Two runs share files or credentials, a worker stays alive after failure, or a task depends on state from an earlier run."
children: [disposable-environment, run-timeout, cache, network-egress, secrets, security-boundary]
at: [0, 0.6, 0.3]
variants:
  - label: Runner type
    items:
      - id: ci-runner
        name: CI runner
        plain: "A hosted CI service runs each job on a fresh instance of a runner image. Choose it when repository events start the work and a job fits the time limit, which is six hours on GitHub’s hosted runners."
        why: The CI provider hosts the worker and starts a new one for every job.
        sources:
          - work: github-actions-runner
            page: Choosing GitHub-hosted runners
            quote: "If you use a GitHub-hosted runner, each job runs in a fresh instance of a runner image specified by `runs-on`."
          - work: github-actions-limits
            page: "Existing system limits"
            quote: "Each job in a workflow can run for up to 6 hours of execution time."
            flag: "When to choose it is an inference."
      - id: microvm-sandbox-api
        name: MicroVM sandbox API
        plain: "An API creates a strong isolation boundary for code, then destroys or pauses the sandbox by policy. Choose it to run code you do not trust. The wall around the machine is only half the job: you still decide which sites and credentials it may use."
        why: The service exposes a sandbox boundary as an API call.
        sources:
          - work: e2b-security
            page: Isolation and tenancy
            quote: "Every E2B sandbox runs in its own Firecracker microVM with its own kernel. Isolation is at the hypervisor boundary, not the container or process boundary"
          - work: vercel-sandbox
            page: "Vercel Sandbox"
            quote: "Before running untrusted code, decide which network destinations and managed credentials the task needs."
      - id: bundled-agent-platform
        name: Bundled agent platform
        plain: The agent service provisions a Linux workspace, runs the task, and returns its artifacts through one product surface.
        why: Agent execution and environment provisioning arrive as one managed service.
        sources:
          - work: openai-hosted-sandboxes
            page: OpenAI-hosted sandboxes
            quote: "An OpenAI-hosted sandbox gives your agent a Linux workspace with Python, Node.js, and command-line tools. OpenAI provisions and connects it; your application supplies the task and retrieves the results."
      - id: bring-your-own-worker
        name: Bring-your-own worker
        plain: "You register a machine you operate as a self-hosted runner and choose its labels, image, and cleanup. Choose it when the checks need hardware or software that hosted runners do not offer. Avoid it for a public repository, where anyone can open a pull request that takes over the machine."
        why: The operator supplies the host while the orchestrator still assigns jobs.
        sources:
          - work: github-self-hosted-runners
            page: Requirements for self-hosted runner machines
            quote: "You can use a machine as a self-hosted runner as long as it meets these requirements"
          - work: github-actions-secure-use
            page: "Hardening for self-hosted runners"
            quote: "self-hosted runners should almost never be used for public repositories on GitHub, because any user can open pull requests against the repository and compromise the environment"
          - work: github-self-hosted-runners
            page: "Self-hosted runners"
            url: https://docs.github.com/en/actions/concepts/runners/self-hosted-runners
            quote: "Give you more control of hardware, operating system, and software tools than GitHub-hosted runners provide."
      - id: own-vps-containers
        name: Own container cluster
        plain: You run ephemeral runners on a container cluster you operate. A controller such as Actions Runner Controller creates a runner for each job and cleans it up afterwards. Choose it when many runs start at once and you already operate a cluster, as Spotify does.
        why: The operator owns the cluster that hosts the runners, and automation gives each job a clean environment.
        sources:
          - work: github-self-hosted-runners
            page: Actions Runner Controller
            quote: "ARC handles the full lifecycle of runners within your cluster, from provisioning to job execution to cleanup."
          - work: github-self-hosted-runners
            page: Ephemeral runners for autoscaling
            quote: "This approach allows you to manage your runners as ephemeral systems, since you can use automation to provide a clean environment for each job."
          - work: spotify-coding-no-longer-constraint
            page: "Meet Honk, our background coding agent"
            quote: "deployed in Kubernetes pods so we can schedule many sessions concurrently across our cloud environment"
      - id: local-worktree
        name: Local worktree
        plain: The run works in its own git worktree on a developer's machine, with its own files and branch. Files are isolated, while the machine, its ports and its credentials stay shared, so a laptop holds only a few runs at once. Choose it for a few runs you watch yourself. It is a weak base for unattended work, because it does not limit what the agent can do on your machine.
        why: The worktree isolates the working copy, and nothing else.
        sources:
          - work: claude-code-worktrees
            page: Run parallel sessions with worktrees
            quote: "A git worktree is a separate working directory with its own files and branch"
          - work: lauren-tan-pstack
            page: Give parallel work its own machine
            url: https://raw.githubusercontent.com/cursor/plugins/9580c23696ac8d7abed0c166f2f9918800afb819/pstack/docs/guide/02-poteto-mode.md
            quote: "Worktrees cost disk and machine resources, so a laptop runs only a handful at once."
          - work: stripe-minions-part-2
            page: "Devboxes, hot and ready"
            quote: "Containerization or git worktrees can help, but they’re hard to combine and it’s fundamentally difficult to build local agents that have all the power of a developer’s shell but are appropriately constrained."
sources:
  - work: github-actions-runner
    page: Choosing GitHub-hosted runners
    quote: "If you use a GitHub-hosted runner, each job runs in a fresh instance of a runner image specified by `runs-on`."
  - work: github-self-hosted-runners
    page: Ephemeral runners for autoscaling
    quote: "With ephemeral runners, this can be guaranteed because GitHub only assigns one job to a runner."
  - work: e2b-security
    page: Isolation and tenancy
    quote: "Sandboxes are destroyed on timeout or shutdown. Filesystem and memory state can be preserved across a pause and restored on resume."
  - work: daytona-isolation
    page: Isolation
    quote: "Daytona sandboxes are isolated by default. Code running in a sandbox cannot read another sandbox’s filesystem or memory, is not on a shared network with other sandboxes, and its credentials and API access are scoped to its own organization."
  - work: modal-sandboxes
    page: Timeouts
    url: https://modal.com/docs/guide/sandbox-lifecycle
    quote: "Sandboxes have a default maximum lifetime of 5 minutes. You can change this by passing a `timeout` of up to 24 hours to the `Sandbox.create(...)` function."
  - work: vercel-sandbox
    page: Vercel Sandbox
    quote: "Vercel Sandbox gives you an isolated Linux microVM in the cloud, separate from your local machine. Use it to test untrusted code, run builds, or give a coding agent its own workspace."
  - work: matt-pocock-ralph-tips
    page: 9. Use Docker Sandboxes
    quote: "This runs Claude Code inside a container. Your current directory is mounted, but nothing else."
---
