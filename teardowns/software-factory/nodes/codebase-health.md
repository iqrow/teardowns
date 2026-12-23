---
term: Codebase health
aka:
  - code health
  - deep modules
  - architecture hygiene
  - duplicate code
kind: concept
plain: How easy the code is to find and change. A healthy codebase has a predictable layout, much of its behaviour behind small interfaces, and names that say what things do. Consistency helps too. Spotify sees agents do measurably worse in its more fragmented codebases. One agent’s mistake can become an example for the next run. In Lauren Tan’s Dune example, the renderer and main process both import common types from a shared directory. A lint rule catches even a type import that crosses the boundary directly.
does: Lets an agent find and change the right code without reading everything, which keeps its changes small enough to verify.
ask: Can an agent find where this change belongs and make it behind one small interface?
cues:
  - A lint rule that blocks imports across a module boundary
  - Large modules with small public interfaces
  - Folder and file names that say what the code does
  - A regular architecture sweep that proposes deepening work
at: [-0.27, 0.5, 0.08]
links:
  - {to: instructions, rel: see also}
  - {to: merge-rate, rel: raises}
sources:
  - work: lauren-tan-all-code
    page: "Slide notes, 6:28"
    quote: "Dune’s lint rules block imports between Electron’s renderer and main directories, even for types."
  - work: matt-pocock-ai-coding-dictionary
    page: AX
    url: https://www.aihero.dev/ai-coding-dictionary/ax
    quote: "A codebase the agent can navigate without reading everything: predictable structure, a lot of behaviour behind small interfaces, names that say what things do"
  - work: matt-pocock-skills
    page: "#4: We Built A Ball Of Mud"
    quote: "Because agents can radically speed up coding, they also accelerate software entropy. Codebases get more complex at an unprecedented rate."
  - work: matt-pocock-skills
    page: "#4: We Built A Ball Of Mud"
    quote: "surveys a codebase for deepening opportunities and hands you the candidates. I recommend running it on your codebase once every few days."
  - work: code-complete-steve-mcconnell
    page: "Chapter 5, Design in Construction (publisher's sample chapter PDF)"
    url: https://ptgmedia.pearsoncmg.com/images/9780735619678/samplepages/9780735619678.pdf
    quote: "Managing complexity is the most important technical topic in software development"
  - work: spotify-coding-no-longer-constraint
    page: "Developer experience is for agents, too"
    quote: "in our more fragmented codebases, agent performance is measurably worse"
---
