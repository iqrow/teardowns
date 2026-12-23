---
term: Tiling breakup
aka:
  - texture repetition breakup
  - stochastic tiling
  - hiding the grid
kind: process
plain: "Tiling breakup varies samples or adds masks and decals so a repeated tile loses its visible grid."
does: "Preserves usable texture detail without letting the player see the texture's repeat period."
ask: "Which scale or sample changes before the eye finds the tile boundary?"
cues:
  - "No straight grid of identical stones or blades crosses the view"
  - "Detail scale changes over a broad macro pattern"
  - "Rotated or re-sampled marks interrupt repeated corners"
trouble: "Visible tiling, a checkerboard of identical patches, texture swimming, or breakup so strong that the material loses its identity."
at: [0.68, 0.085, -0.25]
pattern: pattern-detail-scales
links:
  - {to: macro-variation, rel: controls}
  - {to: normal-map, rel: see also}
  - {to: pattern-breakup, rel: see also}
  - {to: texture-strategy, rel: see also}
variants:
  - label: "Breakup method"
    items:
      - id: breakup-vertex-paint
        name: "Second material by vertex paint"
        plain: "A clean and a damaged version of one material, mixed by paint on the mesh. Choose it when wear should come and go across a surface, such as plaster that has fallen off brick. You must make both versions, and the mesh needs enough vertices to paint on."
        sources:
          - work: nicolas-pablos-decaying-orthodox-church
            quote: "What I ended up doing was creating two variations of the same material: a clean version of the brick and a damaged one I could later blend between in the engine."
          - work: toivo-huhtaniska-outskirts
            quote: "To get wear on the plaster walls I made a material with a paintable tessellated brick layer."
            flag: "Supports the plaster example. The need for enough vertices is an inference: the paint is stored per vertex."
      - id: breakup-decals
        name: "Decals"
        plain: "Separate images laid over the surface, such as a stain, a bullet hole or a worn edge. Choose them to break up a repeated texture. Do not repeat a striking one: players notice repeated detail sooner than repeated walls."
        sources:
          - work: nicolas-pablos-decaying-orthodox-church
            quote: "floating edge decals to break up the repetition of the textures"
          - work: joel-burgess-skyrim-modular-level-design
            quote: "players were quicker to react negatively to repeated detail elements, as opposed to broad architectural repetition"
          - work: martin-evans-deferred-screenspace-decals
            page: "What Are Decals For?"
            quote: "Decals are used in games to draw images onto others surfaces. Every time you see a bullet hole or a blood splatter appear on a surface in a game that’s a decal in action."
      - id: breakup-second-uv
        name: "Mask in a second UV set"
        plain: "A mask laid out for one whole object, on top of its tiling texture. Choose it when leaks, moss or grime should follow that object from top to bottom. Each object needs its own layout and mask, so save it for the ones worth it."
        sources:
          - work: nicolas-pablos-decaying-orthodox-church
            quote: "I made use of a second UV channel to add things like leaks and grunge stains."
          - work: toivo-huhtaniska-outskirts
            quote: "I created a second UV channel. This channel would be used for an overall AO and RGB map for moss and grime"
      - id: breakup-world-space
        name: "World-space layer"
        plain: "A dirt or colour texture projected from the world, whatever object it lands on. Choose it when identical pieces stand side by side, because each one lands on a different part of it. The layer repeats too, so blend it with a world-space mask."
        sources:
          - work: lea-kronenberger-modularity-and-uniqueness
            page: "Breaking the modular feel"
            quote: "you could add a simple dirt texture on top of your that is projected in world space, which means 2 wall parts that are placed side by side, would look different now. At some point this texture also repeats obviously, so by blending this dirt texture with a world space mask, you get even more variation."
sources:
  - work: daniel-mcgowan-stages-environment-art
    page: Environment Assets, Modular Assets
    quote: "modular pieces are usually textured using trim sheets and tiling textures, with vert blending or decals to break-up any visual repetition."
  - work: patricio-gonzalez-vivo-the-book-of-shaders
    url: https://thebookofshaders.com/12/
    page: Cellular Noise, Tiling and iteration
    quote: "So, for each tile we will have one feature point in a random position within the tile."
---
