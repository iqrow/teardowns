---
term: Blockout
aka:
  - greybox
  - graybox
  - blockmesh
  - whitebox
  - grey boxes
  - rough draft of the level
kind: process
plain: "A rough 3D draft of the scene built from simple shapes, with no detail or final art. It settles layout, scale and the big shapes while they are still cheap to change."
does: "Tests layout, distances and the main shapes in the engine before anyone makes final assets. Paintovers and the first art pass start from it."
ask: "Does the scene work in grey, at the right scale, from the game's own camera?"
trouble: "Detail added before the layout is settled, so every change costs rework; no scale figure, so rooms, paths and props end up the wrong size."
links:
  - {to: scale-cues, rel: see also}
  - {to: modular-kit, rel: see also}
variants:
  - label: "Hand-over to art"
    items:
      - id: handover-approved-layout
        name: "Approved layout, then art"
        plain: "The layout is settled first, then artists replace the grey shapes. It is the usual order where designers and artists are separate people. It goes wrong when final art changes play, for example when solid cover comes back as thin poles, so test the level again after the art pass."
        sources:
          - work: robert-yang-the-level-design-book
            url: https://book.leveldesignbook.com/process/env-art
            page: "What is environment art?"
            quote: "the environment artist is usually supposed to wait for a mature blockout before beginning an art pass"
          - work: joel-burgess-skyrim-modular-level-design
            quote: "Level designers often inherit a litany of unforeseen problems when receiving final art for their levels. Cover along a street has been converted into poles too thin to take cover behind."
      - id: handover-working-kit
        name: "Working kit, art swapped in"
        plain: "Designers build with a plain but working kit while artists finish the same pieces. Choose it when designers would otherwise wait for final art. It fails when the grey pieces leave out something that has to line up from piece to piece, such as a pipe down the middle of a room."
        sources:
          - work: joel-burgess-skyrim-modular-level-design
            quote: "we get our kits to a \"functional-but-ugly\" state as soon as possible."
          - work: joel-burgess-skyrim-modular-level-design
            quote: "allows design to get working while art then can focus on their visual direction without being rushed"
          - work: joel-burgess-skyrim-modular-level-design
            quote: "If you are making a room kit that has a pipe running down the center, put that in."
sources:
  - work: robert-yang-the-level-design-book
    url: https://book.leveldesignbook.com/process/blockout
    page: Why build a blockout?
    quote: "A blockout (also blockmesh or graybox) is a 3D rough draft level built with simple 3D shapes, but without any details or polished art assets."
  - work: robert-yang-the-level-design-book
    url: https://book.leveldesignbook.com/process/blockout
    page: 2. Add ground plane, scale figures, and walls
    quote: "Add a player-humanoid scale figure to help establish scale."
  - work: daniel-mcgowan-stages-environment-art
    page: Level Design Blockout
    quote: "Often times primitive shapes like squares and cylinders are used to mock up spaces because they are easy to manipulate and allow the designers to iterate quickly if they need to rework an entire section of the level."
deeper: "Metrics (player size, wall heights, path widths, camera distance) and blockout kits whose pieces final art can replace one for one."
---
