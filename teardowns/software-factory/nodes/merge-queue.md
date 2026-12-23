---
term: "Merge queue"
aka:
  - "submit queue"
  - "keep main green"
  - "landing many pull requests"
  - "merge skew"
kind: part
plain: "A line that approved pull requests join before they merge. Each one is tested on top of the newest main branch and the changes ahead of it. Two changes can each pass alone and break main together, and the queue finds that before the second one lands. At Uber, with 16 changes in flight that could conflict, there was a 40% chance of a real conflict."
does: "Keeps the main branch working while many runs finish at the same time."
ask: "What did the checks test: this change alone, or this change with everything that lands before it?"
cues:
  - "A place in line shown on the pull request"
  - "Temporary branches that hold several changes at once"
  - "A note on the pull request that says why it was removed from the queue"
range: "Set how many builds run at once, the smallest and largest number of changes to merge together, and how long to wait for the smallest group."
trouble: "The line grows faster than it clears, or a required check never reports. On GitHub Actions a check must listen for the merge_group event, or the merge fails. The merge itself can go wrong too. On 23 April 2026 a GitHub fault made grouped squash merges undo earlier changes. It affected 2,092 pull requests in 658 repositories."
at: [-0.38, 1.14, 0.06]
links:
  - {to: pull-request, rel: controls}
  - {to: branch-protection, rel: see also}
  - {to: parallel-runs, rel: see also}
  - {to: automated-checks, rel: see also}
variants:
  - label: "How green changes land"
    items:
      - id: land-queue
        name: "Queue, one at a time"
        plain: "The queue updates and tests the first change, lands it, then takes the next. Choose it when checks finish faster than new changes arrive. It stops working at large volume. With a thousand changes a day and 30-minute checks, the last would wait more than 20 days."
        sources:
          - work: adrian-colyer-master-green
            page: "The challenge: build fails at scale"
            quote: "with a thousand changes per day, where each change takes 30 minutes to pass all build steps, the turnaround time of the last enqueued change will be over 20 days"
            flag: "When to choose it is an inference."
      - id: land-parallel
        name: "Queue, several places at once"
        plain: "The queue tests several places in line at the same time. Each test assumes that the changes ahead of it will pass. Choose it when the line is long and you have machines for more builds. If one change fails, the tests behind it start again without it, so it does badly when changes often fail."
        sources:
          - work: adrian-colyer-master-green
            page: "The challenge: build fails at scale"
            quote: "given enough compute we can start builds in parallel on, with the assumption that all pending changes submitted will succeed. This approach suffers from high failure rates and turnaround times still though as failure of a change can abort many optimistically executing builds."
          - work: github-merge-queue
            page: "Failing CI"
            quote: "The merge queue recreates the temporary branch with the prefix of main/pr-2 to only contain changes from the target branch and pull request #2."
      - id: land-batches
        name: "Queue in batches"
        plain: "The queue tests several changes as one build. If it fails, the queue splits the group and tests again. Choose it for independent changes that you expect to pass together, when you want to spend less on builds. It saves least when changes often fail. Check that your tool can do it. A larger merge group in GitHub’s own queue does not combine builds."
        sources:
          - work: mergify-agent-queues
            page: "A queue built for throughput"
            quote: "The queue combines them into one validation, and when the batch is green the whole group lands. If something fails, it bisects to find the culprit"
          - work: adrian-colyer-master-green
            page: "Future work"
            quote: "batching independent changes expected to succeed together before running their build steps. This will enable Uber to make trade-offs between cost and turnaround time."
          - work: github-merge-queue
            page: "Managing a merge queue"
            quote: "Merge limits do not combine merge_group builds."
      - id: land-up-to-date
        name: "Branch up to date"
        plain: "The branch must contain the newest main before it merges, so the checks run again after each update. Choose it when a few changes a day land and you want main tested. When many are ready together, every merge sends the rest back to update and wait."
        sources:
          - work: github-protected-branches
            page: "Require status checks before merging"
            quote: "More builds may be required, as you'll need to bring the head branch up to date after other collaborators update the target branch."
            flag: "When to choose it is an inference."
      - id: land-own-checks
        name: "On its own checks"
        plain: "The pull request merges once its own checks pass, even if main has moved since. Choose it for a quiet branch, where changes rarely meet. It saves builds, but on a busy branch main can break after the merge."
        sources:
          - work: github-protected-branches
            page: "Require status checks before merging"
            quote: "You'll have fewer required builds, as you won't need to bring the head branch up to date after other collaborators merge pull requests."
          - work: adrian-colyer-master-green
            page: "The challenge: build fails at scale"
            quote: "Each individual submitted change will have passed all local tests, but when you put large numbers of concurrent changes together conflicts can still happen."
          - work: github-protected-branches
            page: "Require status checks before merging"
            quote: "Status checks may fail after you merge your branch if there are incompatible changes with the base branch."
sources:
  - work: github-merge-queue
    page: "About merge queues"
    quote: "The merge queue will ensure the pull request's changes pass all required status checks when applied to the latest version of the target branch and any pull requests already in the queue."
  - work: mergify-agent-queues
    page: "The queue he’s describing"
    quote: "it kills merge skew, where two changes each pass on their own and break once they sit on the same main"
  - work: adrian-colyer-master-green
    page: "The challenge: build fails at scale"
    quote: "At ‘only’ 16 concurrent and potentially conflicting changes, there’s a 40% chance of a problem."
  - work: github-availability-april-2026
    page: "April 23 merge queue incident"
    quote: "changes from previously merged pull requests and prior commits were inadvertently reverted by subsequent merges"
  - work: github-availability-april-2026
    page: "April 23 merge queue incident"
    quote: "658 repositories and 2,092 pull requests were affected"
  - work: github-merge-queue
    page: "Failing CI"
    quote: "The pull request timeline will display the reason why the pull request was removed from the queue."
  - work: github-merge-queue
    page: "Managing a merge queue"
    quote: "You can specify a timeout for reaching the minimum group size, which allows smaller groups to merge"
  - work: github-merge-queue
    page: "Managing a merge queue"
    quote: "Build concurrency: The maximum number of merge_group webhooks to dispatch (between 1 and 100)"
  - work: github-merge-queue
    page: "Triggering merge group checks with GitHub Actions"
    quote: "Otherwise, status checks will not be triggered when you add a pull request to a merge queue. The merge will fail as the required status check will not be reported."
---
