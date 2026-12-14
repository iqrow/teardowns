---
term: Loading, empty and error states
aka: [empty states, error states, system status, first use, unavailable data]
kind: part
plain: A panel may be loading, genuinely empty, filtered to nothing or unable to show data.
does: Give each state its own message and recovery. Reserve zero for a successfully measured absence.
ask: Can the duty lead distinguish a quiet shift from a broken feed?
cues: [Loading rows before results arrive, Reason and recovery when data is absent]
trouble: The interface shows zero both when no one is waiting and when the feed fails.
children: [loading, none, failure, denied, refresh, feedback, first, performance]
at: [-2, -2, 0.14]
variants:
  - label: What happened
    items:
      - id: loading
        name: Loading
        plain: The request is running.
        sources:
          - work: ibm-carbon-loading
            quote: information on the page has not fully loaded yet
      - id: none
        name: No matches
        plain: Clear a filter to widen the search.
        sources:
          - work: ibm-carbon-empty-states
            quote: if there are no search results suggest adjusting the search or filters
      - id: failure
        name: Unavailable
        plain: Check the failed source.
        sources:
          - work: ibm-carbon-empty-states
            quote: Problems with a related system are preventing the data from being supplied
      - id: denied
        name: Restricted
        plain: Show the access route.
        sources:
          - work: ibm-carbon-empty-states
            quote: Suggest steps or process to request access
      - id: first
        name: First use
        plain: Help connect the first inbox.
        sources:
          - work: ibm-carbon-empty-states
            quote: explaining what will be in the space once it is populated with data
sources:
  - work: ibm-carbon-empty-states
    quote: Empty states occur when there is no data to display
  - work: ibm-carbon-loading
    quote: information on the page has not fully loaded yet
---
