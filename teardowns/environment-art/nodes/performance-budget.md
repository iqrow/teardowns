---
term: Performance budget
aka:
  - budget
  - poly budget
  - triangle budget
  - optimisation
  - the game runs slowly
  - frame budget
kind: measure
plain: "The limits a scene must fit inside to hold its frame rate: memory, triangles and vertices, draw calls and overdraw. Artists spend it like money and read it off profiling tools."
does: "Decides where detail can go: the play space gets most of it, distant views and small props get what is left."
ask: "What does this scene cost, and is the detail spent where the player looks?"
cues:
  - "Grass and small props that fade or pop in at a set distance"
  - "Distant hills and skylines made of flat cards or simple shapes"
  - "Models that switch to a simpler version as the camera pulls back (LOD pop)"
range: "Each LOD step should at least halve the vertex count."
trouble: "Low or uneven frame rate; stacked transparent foliage cards that cost far more than their triangle count (overdraw); detail spent on things the player never looks at."
links:
  - {to: detail-hierarchy, rel: see also}
  - {to: scatter-density, rel: see also}
children: [frame-time, draw-calls, level-of-detail]
pattern: pattern-set-point
variants:
  - label: "What is over budget"
    items:
      - id: over-memory
        name: "Memory"
        plain: "Too many different models, textures, sounds or animations are loaded at once. Suspect it when a level is full of one-off assets. Reuse and shared textures help. Baked lighting takes memory too."
        sources:
          - work: robert-yang-the-level-design-book
            url: https://book.leveldesignbook.com/process/env-art/optimization
            page: "Performance budget"
            quote: "If your level uses lots of different detailed models, textures, sounds, or animations, then it might be overrunning its memory budget."
          - work: robert-yang-the-level-design-book
            url: https://book.leveldesignbook.com/process/lighting
            page: "Static vs dynamic"
            quote: "rebaking constantly gets annoying, and lighting data can consume a lot of memory."
      - id: over-cpu
        name: "CPU"
        plain: "Too many things are being simulated: characters, physics, scripts. Suspect it in a busy level that is simple to look at, then check with a profiler. Fewer active objects help. Every draw call costs the CPU some work too."
        sources:
          - work: robert-yang-the-level-design-book
            url: https://book.leveldesignbook.com/process/env-art/optimization
            page: "Performance budget"
            quote: "If your level features many different simulated objects, then it might be CPU-bound."
          - work: robert-yang-the-level-design-book
            url: https://book.leveldesignbook.com/process/env-art/optimization
            page: "Profiling"
            quote: "Never try to optimize on faith or a hunch, because you could be wrong about what's making the game run slowly. Profiling should be the first step of any optimization pass!"
          - work: randima-fernando-gpu-gems
            url: https://developer.nvidia.com/gpugems/gpugems/part-v-performance-and-practicalities/chapter-28-graphics-pipeline-performance
            page: "Chapter 28 by Cem Cebenoyan, Graphics Pipeline Performance"
            quote: "Every API function call to draw geometry has an associated CPU cost"
      - id: over-gpu
        name: "GPU"
        plain: "Too much is being drawn, or the shaders are too heavy. Suspect it first in most levels, above all with dense scenery or thousands of small objects. Fewer draw calls, cheaper lights and less transparency help."
        sources:
          - work: robert-yang-the-level-design-book
            url: https://book.leveldesignbook.com/process/env-art/optimization
            page: "Performance budget"
            quote: "If your level features visually dense objects, or even thousands of simple objects, then it might be GPU-bound."
          - work: robert-yang-the-level-design-book
            url: https://book.leveldesignbook.com/process/env-art/optimization
            page: "Draw calls"
            quote: "Unless there's a lot complicated gameplay systems or scripting happening, most game levels are usually GPU-bound: there's too much work for the graphics card to perform."
sources:
  - work: robert-yang-the-level-design-book
    url: https://book.leveldesignbook.com/process/env-art/optimization
    page: Performance budget
    quote: "Laggy low framerates happen when your project is overusing its budget for one or more of these resource types"
  - work: robert-yang-the-level-design-book
    url: https://book.leveldesignbook.com/process/env-art/optimization
    page: Profiling
    quote: "Never try to optimize on faith or a hunch, because you could be wrong about what's making the game run slowly."
  - work: epic-games-ue-performance-guidelines-for-artists
    page: For Artists
    quote: "Opaque materials are fastest due to having the best z buffer culling, masked are a bit slower, and translucent materials are slowest because of overdraw."
  - work: epic-games-ue-performance-guidelines-for-artists
    page: For Level Designers
    quote: "Adjust the draw distance on smaller objects to allow for better culling."
  - work: epic-games-ue-performance-guidelines-for-artists
    page: For Level Designers
    quote: "Verify LOD are setup with aggressive transition ranges. A LOD should use vertex count by at least 2x."
  - work: daniel-mcgowan-stages-environment-art
    page: Environment Assets
    quote: "In order to make the level beautiful and convincing the artist needs to use most of their polygons inside the play-space itself, and the vista will get what is left in the budget."
  - work: daniel-mcgowan-stages-environment-art
    page: Environment Assets
    quote: "Vista assets are usually cards or volumes with no back-faces on them."
  - work: polycount-wiki
    url: http://wiki.polycount.com/wiki/Polygon_Count
    page: Polygon Count
    quote: "Vertex count is ultimately more important for performance and memory than the triangle count, but for historical reasons artists more commonly use triangle count as a performance measurement."
---
