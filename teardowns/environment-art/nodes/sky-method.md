---
term: Sky method
aka:
  - sky representation
  - sky rendering method
kind: knob
plain: "A sky method is the representation used to draw the distant sky: an image, a parameterized atmosphere, or an authored dome."
does: "Trades physical response, authoring freedom, memory and runtime cost while keeping the sky's role as background and light source."
ask: "Does this method need a changing sun and weather, or only a stable authored panorama and ambient capture?"
cues:
  - "A panorama has image detail that stays fixed as the view pans"
  - "A physical model changes horizon and sky colour as the sun moves"
  - "An authored dome carries painted shapes, stars or a deliberately simple gradient"
range: "HDRI skyboxes suit measured lighting; physical models include Preetham, Hosek-Wilkie and Bruneton; painted domes and gradients are authored surface choices."
trouble: "The chosen method cannot represent the required view range or time of day, and the sky background no longer agrees with its lighting capture."
variants:
  - label: Sky method
    items:
      - id: hdri-skybox
        name: HDRI skybox
        plain: "A high-dynamic-range panorama or cubemap surrounds the level and supplies image-based sky detail. Choose it for a believable sky at a low price when the time of day stays fixed. A stored picture cannot follow a moving sun."
        why: "It counts as an HDRI skybox because the distant appearance is stored as an HDR environment image, whatever its photographed subject."
        sources:
          - work: nicolas-pablos-decaying-orthodox-church
            quote: "I created a simple dome with inverted UVs where I could project my HDR skybox texture. I panned the texture with some simple shader math. It was way more performance-friendly than volumetric clouds."
            flag: "Supports the low cost. That a stored picture cannot follow a moving sun is an inference from the sky being one fixed texture."
          - work: unity-hdrp-hdri-sky
            page: "HDRI Sky"
            quote: "A High-dynamic-range imaging (HDRI) Sky is a simple sky representation that uses a cubemap texture."
      - id: physical-sky-model
        name: Physical sky model
        plain: "A parameterized atmosphere computes sky radiance from the sun and scattering; examples include Preetham, Hosek-Wilkie and Bruneton. Choose it when the sun moves through the day, or for the air of another planet. It is the wrong tool when the sky is a painted design."
        why: "It counts as a physical sky model because sky radiance changes from atmospheric parameters and light direction rather than a fixed panorama."
        sources:
          - work: epic-games-sky-atmosphere
            quote: "It's flexible enough to create an Earth-like atmosphere with time-of-day featuring sunrise and sunset, or to create extraterrestrial atmospheres of an exotic nature."
            flag: "Supports when to choose it. The limit is an inference from the sky being computed."
          - work: sebastien-hillaire-physically-based-and-scalable-atmospheres
            page: "Sky rendering methods, slide 8"
            quote: "Model fit [Perez 93] [CIE 03] [Preetham 99] [Hosek & Wilkie 12]"
          - work: sebastien-hillaire-physically-based-and-scalable-atmospheres
            page: "Sky rendering methods, slide 8"
            quote: "LUT-Based [Bruneton 08]"
      - id: painted-skydome
        name: Painted skydome
        plain: "An authored dome mesh or unlit sky material carries designed clouds, stars, silhouettes or graphic colour. Choose it when artists must decide where each cloud and star sits."
        why: "It counts as a painted skydome because an authored dome supplies the visible sky surface, whatever its art style."
        sources:
          - work: epic-games-sky-atmosphere
            page: "Rendering the Sky using a Skydome Mesh"
            quote: "For some projects, you will want to position the skydome mesh around the world, enabling artists to control the way the sky is composited with clouds, stars, sun and any other celestial bodies."
      - id: gradient-sky
        name: Gradient
        plain: "A simple procedural or authored colour gradient fills the sky with minimal geometry and shading. Choose it for a plain stylised sky. It draws no clouds."
        why: "It counts as a gradient because the sky's visible variation is a designed colour ramp rather than stored image detail or atmospheric transport."
        sources:
          - work: unity-hdrp-gradient-sky
            quote: "controls settings relevant to rendering a simple representation of the sky. It allows you to define three colors"
            flag: "Supports how simple the method is. When to choose it, and that it draws no clouds, are inferences from that."
          - work: unity-hdrp-gradient-sky
            page: "Gradient Sky"
            quote: "HDRP interpolates between these colors to create a gradient sky."
sources:
  - work: sebastien-hillaire-physically-based-and-scalable-atmospheres
    page: "Sky rendering methods, slide 8"
    quote: "For instance, it is possible to ray march the atmosphere or fit a mathematical model on sky color itself."
  - work: epic-games-sky-atmosphere
    page: "Rendering the Sky using a Skydome Mesh"
    quote: "The sky material is rendered as the last opaque mesh during the base pass."
---
