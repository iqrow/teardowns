---
term: "Reflections"
aka:
  - "mirror image"
  - "reflection probe"
  - "screen space reflections"
  - "SSR"
  - "planar reflection"
  - "wet floor reflections"
  - "cubemap"
kind: part
plain: "What a smooth surface shows of its surroundings. An engine takes it from a stored picture, from the current screen, from a second render of the scene, or from traced rays."
does: "Ties water, glass, metal and wet ground to the place around them."
ask: "Does this surface need a true mirror image, or is a rough stored one enough?"
cues:
  - "A pool repeats the building beside it"
  - "A reflection fades out near the edge of the screen"
  - "A moving figure is missing from the glass"
trouble: "A reflection vanishes when its object leaves the screen, shows the room in the wrong place, or leaves out anything that moves."
at: [0.75, 0.1, 0.75]
links:
  - {to: roughness, rel: see also}
  - {to: water, rel: see also}
  - {to: wetness, rel: see also}
  - {to: global-illumination, rel: see also}
  - {to: frame-time, rel: raises}
variants:
  - label: "Reflection method"
    items:
      - id: reflect-capture
        name: "Capture or probe"
        plain: "A picture of the surroundings stored from one point. Choose it as the cheap base layer. It fails on a long flat mirror, where the picture is less right the further you go from that point, and a baked one leaves out moving things."
        sources:
          - work: epic-games-reflections-environment
            page: "Reflection Capture Actors"
            quote: "Reflection Capture Actors are a low-cost, static capture of the area the reflection probe is placed."
          - work: unity-hdrp-reflection
            quote: "for a long plane, the reflections become less accurate the further they are from the Reflection Probe’s capture point"
          - work: unity-hdrp-reflection
            quote: "Only captures static GameObjects during the baking process."
      - id: reflect-screen-space
        name: "Screen space"
        plain: "The surface reuses pixels already on screen. Choose it for wet ground and glossy floors that need moving reflections for less than a planar mirror costs. It fails when the reflected thing is off screen or hidden behind something."
        sources:
          - work: epic-games-reflections-environment
            page: "Screen Space Reflections"
            quote: "Screen Space Reflections (SSR) are a dynamic post process effect that is limited to only reflecting what is visible on the screen. Objects off screen or occluded by objects on screen are not able to be represented in screen space reflections"
          - work: epic-games-planar-reflections
            quote: "Screen Space Reflections (SSR) are much more efficient than Planar Reflections when it comes to rendering, but are also much less reliable."
            flag: "Supports the lower cost. That it suits wet ground and glossy floors is an inference."
      - id: reflect-planar
        name: "Planar"
        plain: "The scene is drawn a second time from the mirror side. Choose it for one flat pool or mirror that must be exact. It draws the level again, so it is too costly for every shiny floor. In Unreal Engine it needs Lumen turned off."
        sources:
          - work: epic-games-planar-reflections
            quote: "This higher rendering cost is due to how Planar Reflection works, as Planar Reflection actually renders the level again from the direction of the reflection."
          - work: epic-games-planar-reflections
            quote: "Planar Reflections can reflect objects that are off-screen regardless of camera view."
          - work: epic-games-planar-reflections
            quote: "To use Planar Reflections, use a project or scalability setting where Lumen Global Illumination and Lumen Reflections is off."
      - id: reflect-ray-traced
        name: "Ray traced"
        plain: "Rays find what each point reflects, in software or hardware. Choose it when many surfaces of different shapes need true reflections and the target is a strong PC or a new console. It costs more and does not run on every platform."
        sources:
          - work: epic-games-reflections-environment
            quote: "using Lumen Global Illumination and Reflections emulates light and reflections more accurately to ground objects in the scene, but comes at a higher rendering cost and is not supported on all platforms."
sources:
  - work: unity-reflection-probes
    quote: "highly realistic reflections, which are important for giving a sense of \"connectedness\" among the objects in the scene"
  - work: epic-games-reflections-environment
    quote: "For example, using a combination of static Reflection Captures with a dynamic Screen Space Reflections post process effect works well for most platforms and is fast to render but has rendering artifacts due to their nature."
deeper: "Box and sphere projection, probe placement and blending, roughness blur, fallbacks between methods, and reflections in translucent surfaces."
---
