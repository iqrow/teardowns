---
term: "Local lights"
aka:
  - "practical lights"
  - "lamps"
  - "street lights"
  - "lantern"
  - "window light"
  - "point light"
  - "spot light"
  - "area light"
  - "emissive light"
  - "light fixture"
kind: part
plain: "Lights with a place in the scene, such as lamps, fires and windows. The visible fixture and the light the engine casts are separate things, and one fixture can hide several lights."
does: "Lights interiors and night scenes, and marks doors, paths and places worth a look."
ask: "What visible thing explains this light, which way does it throw, and does it need to cast a shadow?"
cues:
  - "A pool of light sits round each lamp and fades with distance"
  - "A lamp, fire or window explains each pool"
  - "Wet ground near a lamp shows a bright streak"
trouble: "Light has no visible cause, or so many shadow-casting lamps overlap that the frame rate drops."
at: [1.35, 0.72, -0.6]
links:
  - {to: key-light, rel: see also}
  - {to: shadows, rel: controls}
  - {to: volumetric-light, rel: see also}
  - {to: focal-point, rel: see also}
  - {to: reflections, rel: see also}
  - {to: frame-time, rel: raises}
variants:
  - label: "Light type"
    items:
      - id: light-point
        name: "Point light"
        plain: "Light thrown in every direction from one spot. Choose it for a bare bulb or an open flame. Where it spills onto a ceiling or wall that should stay dark, use a spot light instead."
        sources:
          - work: robert-yang-the-level-design-book
            url: https://book.leveldesignbook.com/process/lighting
            page: "Core light source types"
            quote: "Point lights (omnidirectional / \"omni\" light) are like light bulbs, throws light in all directions."
          - work: robert-yang-the-level-design-book
            url: https://book.leveldesignbook.com/process/lighting/three-point
            page: "Three point lighting"
            quote: "wide-angled dim spotlights are also useful when you want to direct the fill and, for example, avoid any fill splashing onto the ceiling"
      - id: light-spot
        name: "Spot light"
        plain: "A cone of light from one spot. Choose it to light one crossing, doorway or object and leave the rest dark. It is the wrong shape for a source that should glow all round."
        sources:
          - work: robert-yang-the-level-design-book
            url: https://book.leveldesignbook.com/process/lighting
            page: "Core light source types"
            quote: "Spotlights cast a cone of light in a certain direction from a certain position."
          - work: beamng-level-atmosphere-and-lighting
            page: "7.5 Local lighting"
            quote: "Prefer targeted point/spot lights for points of interest and road furniture (intersections, tunnels)."
      - id: light-area
        name: "Rectangular area light"
        plain: "A glowing rectangle that shines from its front. Choose it for screens, ceiling panels and wall lights. It throws nothing behind it, so it cannot stand in for a bare bulb. In Unreal Engine one that can move or change usually costs much more than a point or spot light."
        sources:
          - work: epic-games-rect-lights
            quote: "You can use them to simulate any kind of light sources that have rectangular areas, such as televisions or monitor screens, overhead lighting fixtures, or wall sconces."
          - work: epic-games-rect-lights
            quote: "the Rect Light emits light within its sphere of attenuation only in the positive direction of its local X axis"
          - work: epic-games-rect-lights
            quote: "Rect Lights that are set to Stationary or Movable are typically much more expensive to render than a Point Light or Spot Light with the same mobility."
      - id: light-emissive
        name: "Glowing surface (emissive)"
        plain: "A material that looks lit from within. Choose it for windows, signs and panels whose own face must be bright. With a light bake or dynamic GI it also lights the room; without either, only its own face glows. Under dynamic GI a small, very bright patch gives noisy light, so put a placed light there."
        sources:
          - work: robert-yang-the-level-design-book
            url: https://book.leveldesignbook.com/process/lighting
            page: "Core light source types"
            quote: "Emissive materials / \"texture lighting\" use self-illuminated pixels like point lights"
          - work: epic-games-lumen-global-illumination
            page: "Lumen and Emissive Materials"
            quote: "there's a limit to how small and bright emissive areas can be before they begin to cause noise artifacts to appear. It is inherently much more difficult to solve than manually placed light sources."
          - work: unity-material-emission
            page: "Examples"
            quote: "Baked emissive values from the computer terminal's emission map light up the surrounding areas in this dark Scene"
            flag: "The caption is about baked emissive values. That nothing else is lit without a bake or dynamic GI is an inference from it."
sources:
  - work: robert-yang-the-level-design-book
    url: https://book.leveldesignbook.com/process/lighting
    page: "Fixture vs light source"
    quote: "Note that a single fixture may actually motivate multiple invisible in-engine light sources."
  - work: robert-yang-the-level-design-book
    url: https://book.leveldesignbook.com/process/lighting
    page: "Fixture vs light source"
    quote: "A light fixture is a visible plausible source of light, like a light bulb or a fireplace."
  - work: robert-yang-the-level-design-book
    url: https://book.leveldesignbook.com/process/lighting
    page: "Static vs dynamic"
    quote: "if there's too many light sources, then it might overload the player's machine and the framerate will suffer"
  - work: toivo-huhtaniska-outskirts
    quote: "I swapped the window material to a translucent one and added some warm point lights to light selected windows."
  - work: beamng-level-atmosphere-and-lighting
    page: "7.8 Performance guidance"
    quote: "Overlapping lights and shadow-casting lights increase rendering cost."
deeper: "Colour temperature, falloff and radius, IES profiles, flicker, specular scale, light culling and many-light methods."
---
