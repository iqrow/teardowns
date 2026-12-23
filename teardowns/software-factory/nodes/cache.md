---
term: Cache
aka: [dependency cache, reusable build cache]
kind: part
plain: An optional store for dependencies or intermediate files that a run can regenerate. It speeds later runs without becoming their source of truth. A run that reads strangers’ text should not share a cache with the job that makes releases, because what the first one stores, the second one may run. By default, GitHub now lets a run started by a comment read the main cache but not write to it. A workflow can turn that protection off. A scheduled run can still write to it, so an agent that reads tickets on a timer is still a risk.
does: Cuts repeated downloads and setup time while leaving a clean run able to recover from a miss.
ask: Can this run recreate the files when the cache is empty or poisoned?
cues:
  - "A cache hit or miss line in the run log"
  - "A key based on a lockfile or runner image"
  - "A cache retention and eviction setting"
range: "Cache dependencies and intermediate outputs. Keep secrets and sensitive data out."
trouble: "A stale or poisoned cache changes the result, a cache miss breaks the task, or cache growth evicts useful entries."
at: [-0.7, 0.35, 0.65]
links:
  - {to: disposable-environment, rel: see also}
sources:
  - work: github-actions-cache
    page: Artifacts versus dependency caching
    quote: "Use caching when you want to reuse files that don't change often between workflow runs, such as dependencies downloaded by a package management system, intermediate build outputs, or other files that are expensive to regenerate."
  - work: github-actions-cache
    page: Artifacts versus dependency caching
    quote: "a job should always be able to re-download or regenerate these files if a cache isn't available."
  - work: github-actions-cache
    page: Cache security
    quote: "Any run that can read a cache restores its contents as-is, so you should treat restored files as untrusted input and never store secrets or other sensitive data in a cache."
  - work: adnan-khan-clinejection
    page: "The Vulnerable Workflow"
    quote: "This means the low-privilege triage workflow shares the same cache scope as the high-privilege nightly release workflow."
  - work: github-actions-cache
    page: "Cache access for low-trust workflow triggers"
    url: https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching
    quote: "These runs can restore existing caches but cannot create or overwrite them. This includes triggers whose payload or initiating actor can be influenced by someone outside the repository, such as pull_request_target, issue_comment, and workflow_run."
  - work: github-actions-cache
    page: "Cache access for low-trust workflow triggers"
    url: https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching
    quote: "only these workflow triggers can create or overwrite caches in the default branch’s scope: push workflow_dispatch repository_dispatch delete registry_package page_build schedule"
    flag: "The risk of an agent on a timer is an inference from this list."
  - work: github-actions-cache
    page: "Cache access for low-trust workflow triggers"
    url: https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching
    quote: "A repository can opt out of this restriction for a specific workflow or job by explicitly declaring a write-capable cache-mode"
---
