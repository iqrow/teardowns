---
term: Global illumination
aka:
  - GI
  - bounced light
  - indirect light
kind: part
plain: "Global illumination is light that reaches a surface after bouncing from other surfaces or through the sky. It carries colour bleed and softens the gap between direct light and shadow."
does: "Makes the environment sit in one light field, so walls, ground and foliage receive related indirect colour."
ask: "Which bounce method supplies indirect light here, and where does it fail or leak?"
cues:
  - "Warm soil colour bleeds into the underside of a wall"
  - "An enclosed space is darker than its open surroundings"
  - "Dynamic objects receive a probe or real-time approximation of the baked environment"
range: "Choose baked lightmaps, light probes, real-time GI or a flat ambient term according to motion, platform and lighting change."
trouble: "Light leaks, black interiors, missing bounce colour and stale bakes reveal a mismatch between the GI method and the scene."
at: [0, 0.4, -0.4]
links:
  - {to: fill-light, rel: controls}
  - {to: ambient-occlusion, rel: see also}
variants:
  - label: GI method
    items:
      - id: baked-lightmaps
        name: Baked lightmaps
        plain: "Indirect lighting for contributing static objects is included during baking or precomputing. Choose it when lights and buildings stay put, since the work is done before play. It fails when the sun moves or walls break, and every edit needs a new bake."
        sources:
          - work: robert-yang-the-level-design-book
            url: https://book.leveldesignbook.com/process/lighting
            page: "Static vs dynamic"
            quote: "Static lighting is almost always better for framerate because the engine can \"bake\" lighting data like lightmaps and reflections -- but rebaking constantly gets annoying, and lighting data can consume a lot of memory."
          - work: unity-lightmapping
            page: "Static versus Dynamic"
            quote: "Unity will only consider objects that are marked as ‘Contribute GI’ during the baking/precomputing of the lighting."
      - id: light-probes
        name: Light probes
        plain: "Baked samples in empty space that approximate indirect light on moving objects and LOD scenery. Add them wherever things move through a baked scene. They do that job beside lightmaps, which still light the fixed walls and ground."
        sources:
          - work: unity-light-probes
            quote: "The primary use of light probes is to provide high quality lighting (including indirect bounced light) on moving objects in your scene."
          - work: unity-light-probes
            page: "Light Probes"
            quote: "At runtime, the indirect light that hits dynamic GameObjects is approximated using the values from the nearest Light Probes to that object."
      - id: real-time-gi
        name: Real-time GI
        plain: "A runtime solution that updates indirect light as sources and geometry change. Choose it when the sun, lamps or walls change during play and the target hardware is strong. A big change, such as switching off the sun, can still take seconds to settle."
        sources:
          - work: epic-games-lumen-global-illumination
            quote: "Lumen is Unreal Engine's fully dynamic global illumination and reflections system that is designed for next-generation consoles"
          - work: epic-games-lumen-global-illumination
            page: "Lumen Lighting Update Speed"
            quote: "global lighting changes, like disabling the Sun, can take multiple seconds to propagate"
          - work: epic-games-lumen-global-illumination
            page: "Lumen Global Illumination"
            quote: "Lumen is Unreal Engine's fully dynamic global illumination and reflections system"
      - id: flat-ambient
        name: Flat ambient
        plain: "A constant ambient-light term: one colour for all ambient light in the scene, useful for lifting overall brightness without adjusting individual lights. Choose it for a bright style without dark shadows, or when light is painted into the textures. It adds the same light in a cave as in the open."
        sources:
          - work: unity-ambient-light
            page: Lighting window, Environment Lighting
            url: https://docs.unity3d.com/2020.1/Documentation/Manual/lighting-window.html
            quote: "Color: Use a flat color for all ambient light."
          - work: unity-ambient-light
            page: Ambient light
            quote: "Ambient light, also known as diffuse environmental light, is light that is present all around the Scene"
          - work: unity-ambient-light
            page: Ambient light
            quote: "Ambient light … can also be useful if you need to increase the overall brightness of a scene without adjusting individual lights."
          - work: unity-ambient-light
            page: "Ambient light"
            quote: "An example would be bright, cartoon-style rendering … where dark shadows may be undesirable or where lighting is perhaps hand-painted into textures."
sources:
  - work: epic-games-lumen-global-illumination
    page: "Lumen Global Illumination"
    quote: "Light bouncing diffusely off a surface picks up the color of that surface and reflects the colored light onto other nearby surfaces, creating an effect called color bleed."
  - work: unity-lightmapping
    page: "Static versus Dynamic"
    quote: "Dynamic (i.e. non-static) objects have to rely on the Light Probes you placed throughout the scene to receive indirect lighting."
---
