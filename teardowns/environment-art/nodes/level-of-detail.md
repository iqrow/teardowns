---
term: "Level of detail"
aka:
  - "LOD"
  - "LODs"
  - "popping"
  - "pop-in"
  - "far version of a model"
  - "impostor"
  - "HLOD"
  - "Nanite"
  - "culling"
  - "draw distance"
kind: knob
plain: "Drawing a simpler version of an object, or nothing at all, when it is small on screen or out of sight."
does: "Takes work off the renderer, so the budget goes to what the player can see up close."
ask: "How small does this get on screen, can the player reach it, and which machines must run it?"
cues:
  - "A tree changes shape as the camera pulls back"
  - "A far forest is made of flat cards"
  - "Small props vanish past a set distance"
trouble: "An object pops as it changes version, or a distant tree on cards looks wrong from the side."
at: [-0.5, 0.69, 0.02]
links:
  - {to: detail-hierarchy, rel: see also}
  - {to: trees, rel: see also}
  - {to: scatter-density, rel: see also}
  - {to: frame-time, rel: lowers}
variants:
  - label: "Way to draw less"
    items:
      - id: lod-simpler-meshes
        name: "Simpler meshes"
        plain: "A few versions of the mesh, each with fewer polygons, swapped as the object shrinks on screen. Choose it for objects seen from near and far. A plain swap is abrupt, so blend the two versions. With very many objects the swapping itself can cost more than it saves."
        sources:
          - work: unity-level-of-detail
            quote: "With a LOD solution, as a GameObject becomes smaller on the screen, Unity can reduce the rendering workload"
          - work: unity-level-of-detail
            page: "LOD transitions"
            quote: "When Unity transitions from one LOD to another, the transition is noticeable and abrupt."
          - work: robert-yang-the-level-design-book
            url: https://book.leveldesignbook.com/process/env-art/optimization
            page: "How to optimize draw calls"
            quote: "if you have lots of objects, overhead of LOD isn't worth it (Naughty Dog)"
      - id: lod-impostor
        name: "Impostor or billboard"
        plain: "A flat card that shows stored pictures of the object. Choose it for trees and other complex shapes that stay far away. Plain billboards use fixed views, so they look wrong from some angles; an impostor blends the nearest views instead."
        sources:
          - work: epic-games-impostor-baker
            quote: "In Fortnite Battle Royale (FNBR), we use Upper Hemisphere Imposters for all of our trees when Nanite is disabled."
          - work: epic-games-impostor-baker
            quote: "billboards which use specific fixed-perspective sprite planes that won't look entirely correct from some angles"
      - id: lod-merged-proxy
        name: "Merged proxy (HLOD)"
        plain: "Many far objects merged into one simple mesh and material. Choose it for mountains, trees and cliffs that must stay visible in a large open world but that nobody can touch from there. Do not use it for things the player interacts with."
        sources:
          - work: epic-games-world-partition-hlod
            quote: "there are times when you want actors that are distant and non-interactive — such as distant mountains, trees, and cliffs — to still be visible."
          - work: epic-games-world-partition-hlod
            quote: "generate a proxy representation of them, such as a single merged mesh and material"
      - id: lod-virtual-geometry
        name: "Virtualised geometry"
        plain: "The engine picks the detail for each cluster of triangles, so nobody makes the versions by hand. Choose it wherever the platform supports it, above all for dense or often repeated meshes. In Unreal Engine it takes opaque and masked materials, so glass and other translucent surfaces need another way."
        sources:
          - work: epic-games-nanite
            page: "What Types of Meshes Should Nanite Be Used For?"
            quote: "Nanite should generally be enabled wherever possible on platforms that support it."
          - work: epic-games-nanite
            page: "Benefits of Nanite"
            quote: "Level of Detail (LOD) is automatically handled and no longer requires manual setup for individual mesh's LODs"
          - work: epic-games-nanite
            page: "Supported Features"
            quote: "Nanite supports materials that have their Blend Mode set to Opaque and Masked."
      - id: lod-culling
        name: "Culling"
        plain: "The object is not drawn at all. Without any setup, Unreal Engine already skips what is outside the camera's view or hidden behind something else. Choose distance culling for props too small to matter from far off. Occlusion culling pays most where walls and gates hide the next room. It helps little on open ground, which is hard to divide."
        sources:
          - work: epic-games-visibility-culling
            page: "Cull Distance Volumes"
            quote: "This culling method is ideal for large outdoor levels where you would have buildings or structures of some type with detailed interiors where you'd wanted to cull those objects that are too small to consider important at far distances."
          - work: robert-yang-the-level-design-book
            url: https://book.leveldesignbook.com/process/env-art/optimization
            page: "Planning for optimization"
            quote: "A narrow indoor level with frequent gates can make better use of occlusion culling, while a big open outdoor landscape is difficult to divide into segments."
          - work: epic-games-visibility-culling
            page: "How Culling Works"
            quote: "To get a sense of what Unreal Engine offers by default without any setup, we'll look specifically at View Frustum culling and Hardware Occlusion Queries."
sources:
  - work: unity-level-of-detail
    quote: "Level of detail (LOD) is a technique that improves performance by reducing the rendering workload."
  - work: nicolas-pablos-decaying-orthodox-church
    quote: "Splitting the building into smaller modules was great for optimization since it allowed camera culling to only render the pieces that were in view and disregard the rest."
deeper: "Switch distances, dithered fades, material and texture versions, foliage versions, and streaming."
---
