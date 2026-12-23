---
term: "Large-scale change"
aka:
  - "fleet-wide change"
  - "fleet-wide refactoring"
  - "mass migration"
  - "one change across many repositories"
  - "batch of pull requests"
kind: process
plain: "One change made in many places, such as moving hundreds of services to a new library. It is cut into small pieces, often one pull request for each repository or owner, and each piece can be tested, reviewed and merged by itself. The work has four phases: get agreement, make the edits, manage the pieces, and clean up so the old pattern does not come back. One Spotify team faced about 1,800 data pipelines and rolled out 240 automated pull requests. It left one framework out, because its code varied too much for one prompt."
does: "Moves the work from every owner to the few people who understand the change, so it can finish."
ask: "Which targets are done, which are stuck, and what stops the old pattern coming back?"
cues:
  - "A tracking page that counts pull requests created, merged and needing attention"
  - "The same title on pull requests in many repositories"
  - "A check that rejects new uses of the old pattern"
range: "One pull request for each repository or owner, a cap on how many are open at once, and a prompt that says when to leave a target alone."
trouble: "The last odd targets never finish, owners approve without a careful read, or new code keeps using the old pattern."
at: [0.02, 0.69, 0.06]
links:
  - {to: parallel-runs, rel: see also}
  - {to: review-queue, rel: raises}
  - {to: merge-policy, rel: see also}
  - {to: ratchet, rel: see also}
  - {to: run-recovery, rel: see also}
variants:
  - label: "What makes the edit"
    items:
      - id: lsc-codemod
        name: "Codemod"
        plain: "A script or syntax-tree tool makes the same edit everywhere. Choose it when a fixed rule describes the edit, such as replacing one deprecated method call. It gets costly to maintain as the exceptions pile up. Spotify’s script for updating Java dependencies passed 20,000 lines."
        sources:
          - work: spotify-honk-part-1
            page: "Automating toil using Fleet Management"
            quote: "Executing simple code refactors, like removing or replacing a deprecated method call"
          - work: spotify-honk-part-1
            page: "Automating toil using Fleet Management"
            quote: "handling all corner cases has led to the transformation script growing to over 20,000 lines of code"
      - id: lsc-agent
        name: "Coding agent"
        plain: "A prompt describes the end state and an agent edits each target. Choose it when a script could not list every case. It does badly where each team’s code looks different, and where the repository has no tests it cannot check its own work."
        sources:
          - work: stripe-minions-part-2
            page: "Blueprints"
            quote: "tricky LLM-assisted migrations across the codebase that couldn’t be accomplished with a straightforward fully deterministic codemod"
          - work: spotify-honk-part-4
            page: "With Honk, context is key"
            quote: "This lack of standardisation across our data landscape made it hard to write all-in-one prompts for Honk"
          - work: spotify-honk-part-4
            page: "With Honk, context is key"
            quote: "rarely used any build-time unit testing. This meant that one of Honk’s key features, its ability to verify its work and then adjust based on the results, was unavailable to us"
      - id: lsc-person
        name: "A person"
        plain: "Someone edits the targets the tool failed on or should not decide. Choose it for the last odd cases and for judgement calls. The tool can still help: Spotify’s agent left such fields alone and added a comment that linked to the guide for people."
        sources:
          - work: google-llm-migrations
            page: "3.3. Change & Validate Categorized References"
            quote: "it is discarded without running further validations, and marked to be migrated manually by developers"
          - work: spotify-honk-part-4
            page: "With Honk, context is key"
            quote: "we asked Honk to leave the fields unchanged, but to add comments above them with links to human engineer migration guides"
  - label: "Who approves the pieces"
    items:
      - id: lsc-owners
        name: "Each owner"
        plain: "Every piece goes to the people who own that code. Choose it when the review needs their knowledge of the code, or when they must test by hand because the repository has no tests. Do not count it as a careful gate for routine edits: Google found that owners often gave such changes only a cursory look."
        sources:
          - work: software-engineering-google
            page: "ch. 22, Reviewing"
            url: https://abseil.io/resources/swe-book/html/ch22.html
            quote: "We’ve come to only send changes to local owners for which their review is required for context, not just approval permissions."
          - work: software-engineering-google
            page: "ch. 22, Reviewing"
            url: https://abseil.io/resources/swe-book/html/ch22.html
            quote: "local project owners have come to trust infrastructure teams to the point where these changes are often given only cursory review"
          - work: spotify-honk-part-4
            page: "With Honk, context is key"
            quote: "we had to rely on the downstream owning teams to perform their own manual testing before merging the automated PRs"
      - id: lsc-global-approver
        name: "One global approver"
        plain: "One person who knows the change approves every piece. Tools accept the pieces that match the expected pattern, and the person reads the odd ones. Choose it for mechanical edits. It is wrong when the right answer depends on local context."
        sources:
          - work: software-engineering-google
            page: "ch. 22, Authorization"
            url: https://abseil.io/resources/swe-book/html/ch22.html
            quote: "for most mechanical LSCs, it’s cheaper to have a single expert understand the nature of the change and build automation around reviewing it properly"
          - work: software-engineering-google
            page: "ch. 22, Reviewing"
            url: https://abseil.io/resources/swe-book/html/ch22.html
            quote: "they need to manually examine only a small subset that are anomalous because of merge conflicts or tooling malfunctions"
          - work: software-engineering-google
            page: "ch. 22, Reviewing"
            url: https://abseil.io/resources/swe-book/html/ch22.html
            quote: "We’ve come to only send changes to local owners for which their review is required for context, not just approval permissions."
      - id: lsc-automerge
        name: "Passing checks"
        plain: "A piece merges by itself once its tests pass. Choose it when the repositories have tests good enough to catch a bad change. Passing is no guarantee. In 2026 one automated dependency upgrade passed Spotify’s checks and still failed in production."
        sources:
          - work: spotify-fleet-refactoring
            page: "Getting automated code changes into production"
            quote: "we’ve built the capability for authors to configure their automated refactoring to be automatically merged, as long as the code change passes all tests and checks"
          - work: spotify-quality-velocity
            page: "Fleet Updates"
            quote: "an automated dependency upgrade passed our checks, but still failed in production, impacting end users"
  - label: "Order of landing"
    items:
      - id: lsc-any-order
        name: "Any order"
        plain: "Each piece lands as soon as it is ready. Choose it when no piece needs another one. Watch each target after the merge too, because tests before the merge miss some faults. Spotify does not rely on them alone."
        sources:
          - work: software-engineering-google
            page: "ch. 22, Testing"
            url: https://abseil.io/resources/swe-book/html/ch22.html
            quote: "individual shards should be committable independently. This means that they don’t have any interdependence"
          - work: spotify-fleet-refactoring
            page: "Getting automated code changes into production"
            quote: "we don’t want to rely on pre-merge testing alone to catch problems in automated fleet-wide refactoring"
      - id: lsc-cohorts
        name: "In cohorts"
        plain: "The targets are split into groups. The next group starts only when enough of the group before it runs well. Choose it when tests before merge cannot show the fault, or when code runs once a day and a fault shows late. Put the most critical targets last."
        sources:
          - work: spotify-fleet-refactoring
            page: "Enabling gradual rollouts of some fleet-wide changes"
            quote: "is only applied to each cohort once the change has been successfully applied to enough repos in the previous cohort"
          - work: spotify-fleet-refactoring
            page: "Enabling gradual rollouts of some fleet-wide changes"
            quote: "the most critical system only receives the new version once it has been successfully deployed in a majority of other backend components"
          - work: spotify-fleet-refactoring
            page: "Enabling gradual rollouts of some fleet-wide changes"
            quote: "The typical batch data pipeline is executed once per hour or once per day, dramatically increasing the feedback loop between when a code change is merged and when the results of it can be observed."
      - id: lsc-side-by-side
        name: "Old and new together"
        plain: "The old name keeps working while callers move to the new one, and it goes last. Choose it when too much code depends on the old version to change everything in one commit. Decide in advance whether the old name must go. Some changes stop once the important callers have moved."
        sources:
          - work: software-engineering-google
            page: "ch. 22, Language Support"
            url: https://abseil.io/resources/swe-book/html/ch22.html
            quote: "allowing existing users to continue to function while we introduce new systems and migrate users to them non-atomically"
          - work: software-engineering-google
            page: "ch. 22, Case Study: scoped_ptr to std::unique_ptr"
            url: https://abseil.io/resources/swe-book/html/ch22.html
            quote: "performing the textual substitution between the old alias and the new, before eventually just removing the old scoped_ptr alias"
          - work: software-engineering-google
            page: "ch. 22, Cleanup"
            url: https://abseil.io/resources/swe-book/html/ch22.html
            quote: "can vary from completely removing an old system to migrating only high-value references and leaving old ones to organically disappear"
sources:
  - work: software-engineering-google
    page: "ch. 22, The LSC Process"
    url: https://abseil.io/resources/swe-book/html/ch22.html
    quote: "This roughly breaks down into four phases (with very nebulous boundaries between them)"
  - work: software-engineering-google
    page: "ch. 22, Sharding and Submitting"
    url: https://abseil.io/resources/swe-book/html/ch22.html
    quote: "Rosie takes a large change and shards it based upon project boundaries and ownership rules into changes that can be submitted atomically."
  - work: software-engineering-google
    page: "ch. 22, Sharding and Submitting"
    url: https://abseil.io/resources/swe-book/html/ch22.html
    quote: "it caps the number of outstanding shards for any given LSC"
  - work: software-engineering-google
    page: "ch. 22, Who Deals with LSCs?"
    url: https://abseil.io/resources/swe-book/html/ch22.html
    quote: "it is globally inefficient to expect them to each relearn expertise that infrastructure teams already have"
  - work: software-engineering-google
    page: "ch. 22, Cleanup"
    url: https://abseil.io/resources/swe-book/html/ch22.html
    quote: "it’s important to have a system that prevents additional introductions of the symbol or system that the large-scale change worked hard to remove"
  - work: spotify-honk-part-4
    page: "With Honk, context is key"
    quote: "we successfully rolled out 240 automated migration PRs using Fleetshift"
  - work: spotify-honk-part-4
    page: "Dataset migrations can be painful"
    quote: "We faced the prospect of migrating ~1,800 direct downstream data pipelines in only six months"
  - work: spotify-honk-part-2
    page: "The proof is in the prompt"
    quote: "It helps to clearly state in the prompt when not to take action."
  - work: spotify-coding-no-longer-constraint
    page: "Meet Honk, our background coding agent"
    quote: "A team running a migration can see at a glance how many PRs have been created, how many have been merged, and which ones need attention."
  - work: will-larson-migrations
    page: "Finish"
    quote: "At this point you’re pretty close to complete, but have the long tail of weird or unstaffed. Your tool now is finish it yourself."
  - work: spotify-honk-part-4
    page: "With Honk, context is key"
    quote: "Trying to write a good, fully-comprehensive prompt for Scio pipelines, which can vary hugely between teams due to the relative flexibility that the framework provides, got very unwieldy"
---
