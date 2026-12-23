---
term: "Texture strategy"
aka:
  - "tileables and trim sheets"
  - "trim sheet"
  - "trim texture"
  - "tileable texture"
  - "tiling texture"
  - "texture atlas"
  - "unique unwrap"
  - "texture reuse"
  - "how to texture a building"
kind: knob
plain: "How a surface gets its images: one image repeated across it, strips shared by many edges, many small images packed on one sheet, or one image made for one object."
does: "Decides how sharp a surface can stay up close, how much memory it takes and how many objects can share it."
ask: "How big is this part, how unusual is it, and what else could share its texture?"
cues:
  - "One brick pattern runs on across a whole wall"
  - "Frames, cornices and skirting on different buildings carry the same strip of detail"
  - "A single prop has marks that appear nowhere else"
trouble: "The same crack or bright patch comes back at every repeat, or weeks go into unique textures for surfaces that could have shared one."
at: [-1.15, 0.4, 0.05]
links:
  - {to: modular-kit, rel: see also}
  - {to: texel-density, rel: raises}
  - {to: tiling-breakup, rel: see also}
  - {to: hero-asset, rel: see also}
  - {to: draw-calls, rel: see also}
variants:
  - label: "Texture layout"
    items:
      - id: texture-tileable
        name: "Tileable texture"
        plain: "One image that repeats without a seam. Choose it for large unbroken parts such as walls and ground. On its own it soon looks dull, so plan trims or breakup to go with it."
        sources:
          - work: lea-kronenberger-modularity-and-uniqueness
            quote: "if you have very big parts like walls that need to be seamlessly placed, tileable materials make more sense for those parts."
          - work: nicolas-pablos-decaying-orthodox-church
            quote: "Tileable textures are great to cover large surfaces, but are often boring. One way I give more detail to my environments is by combining tileables with trim sheets."
      - id: texture-trim-sheet
        name: "Trim sheet"
        plain: "Strips of detail that repeat along one axis. Choose it when a model splits into small parts that can share strips. Keep a mark that suits one object off the sheet, because every other object using that strip would show it too."
        sources:
          - work: lea-kronenberger-modularity-and-uniqueness
            quote: "If parts are visibly split into smaller chunks, you might be able to use just trim sheets / texture atlases"
          - work: lea-kronenberger-modularity-and-uniqueness
            quote: "Trim sheets are texture atlases that tile along one axis, or oftentimes a combination of tiling parts and some unique parts that are shared throughout a scene"
          - work: roblox-develop-polished-assets
            quote: "The most fundamental rule for trim sheets is to avoid contextual details that you can only apply to a single object."
      - id: texture-atlas
        name: "Texture atlas"
        plain: "Many small images packed into one large one. Choose it to let separate objects share a material, which saves draw calls and memory. It suits a long wall badly, because one packed image is hard to repeat."
        sources:
          - work: robert-yang-the-level-design-book
            url: https://book.leveldesignbook.com/process/env-art/optimization
            page: "How to optimize draw calls"
            quote: "\"packing\" many textures into a single larger texture is a useful optimization to reduce draw calls and efficiently use memory. The drawback is that the resulting assets are less flexible to use (UVs correspond to a small area, textures cannot be tiled easily)"
      - id: texture-unique
        name: "Unique texture"
        plain: "One set of images made for one object. Choose it for a hero piece with its own damage and history. Used on surfaces that could tile, it spends time and memory for nothing."
        sources:
          - work: nicolas-pablos-decaying-orthodox-church
            quote: "Bigger props were created as hero assets, like the boat, and had unique texture maps."
          - work: alex-senechal-tiling-textures
            quote: "Tiling textures are important because they give you the flexibility to add a lot of high texel density and detail to an environment without requiring unique bakes thus not wasting time and memory."
sources:
  - work: nicolas-pablos-decaying-orthodox-church
    quote: "I also drew color-coded diagrams to know where I'm going to need tileables and where I will need trim sheets."
  - work: robert-roeder-trim-sheets
    quote: "They have to be inconspicuous, meaning they can’t have any outstanding features like a big crack or eye-catching colour"
deeper: "Sheet layout and strip heights, UV mapping to a sheet, the 45 degree bevel trim, hotspot mapping, padding and channel packing."
---
