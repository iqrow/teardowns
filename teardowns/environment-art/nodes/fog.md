---
term: Fog
aka:
  - aerial perspective
  - distance haze
  - volumetric fog
  - fog cards
  - height fog
kind: knob
plain: "Fog blends an object's colour with the colour of the air as distance grows. Aerial perspective also lowers contrast and can shift distant ground towards the sky colour."
does: "Separates near and far space, hides hard transitions and gives the scene a scale and weather cue."
ask: "At what distance does object colour fall away, and does the ground still keep its value structure?"
cues:
  - "Distant objects become lighter, bluer or closer to the fog colour"
  - "A foreground start distance keeps nearby ground clear"
  - "A smooth density change replaces a hard horizon cut"
  - "Fog lit by the sun shows a directional inscattering tint"
range: "The plot uses x = eye distance and y = share of the object's colour left. Linear uses f=(end-x)/(end-start), exponential uses f=exp(-density*x), and exponential squared uses f=exp(-(density*x)^2)."
trouble: "Fog and grading can wash out value structure. A hard start distance, excessive density or a mismatched fog colour makes the world look flat and removes navigation cues."
at: [-0.9, 0.22, 0]
links:
  - {to: value-structure, rel: lowers}
  - {to: tone-mapping, rel: see also}
  - {to: volumetric-fog, rel: see also}
variants:
  - label: Fog falloff
    items:
      - id: linear
        name: Linear
        plain: "Object colour falls at a fixed rate between start and end distances."
        sources:
          - work: docs-gl-glfog
            page: "Description"
            quote: "The equation for GL_LINEAR fog is f = end - c end - start"
      - id: exponential
        name: Exponential
        plain: "Object colour falls by uniform attenuation with distance."
        sources:
          - work: docs-gl-glfog
            page: "Description"
            quote: "The equation for GL_EXP fog is f = e - density · c"
      - id: exponential-squared
        name: Exponential squared
        plain: "Object colour falls more sharply at distance as the density-distance term is squared."
        sources:
          - work: docs-gl-glfog
            page: "Description"
            quote: "The equation for GL_EXP2 fog is f = e - density · c 2"
  - label: "Fog method"
    items:
      - id: fog-height
        name: "Height fog"
        plain: "One layer over the whole scene, thicker in low places. Choose it as the base layer where a scene needs distance haze or low mist. It falls flat where two objects stand close together and need air between them."
        sources:
          - work: epic-games-exponential-height-fog
            quote: "Exponential Height Fog creates more density in low places of a map and less density in high places. The transition is smooth, so you never get a hard cutoff as you increase altitude."
          - work: toivo-huhtaniska-outskirts
            quote: "Epic's Blueprint scene had some cool fog cards which I used to accent depth in parts where the default height fog fell flat."
          - work: toivo-huhtaniska-outskirts
            quote: "Using the atmospheric perspective provided by height fog with hand-curated supporting fog"
          - work: toivo-huhtaniska-outskirts
            quote: "some set pieces were so close to each other that their forms would blend into a mess"
      - id: fog-cards
        name: "Fog cards"
        plain: "See-through planes placed by hand between things. Choose them to part two shapes that merge, or when volumetric fog costs too much. They are translucent, the slowest kind of material to draw, so do not stack many over the screen."
        sources:
          - work: toivo-huhtaniska-outskirts
            quote: "This was especially useful when some set pieces were so close to each other that their forms would blend into a mess - pop a fog card in-between, and it's way more readable."
          - work: nicolas-pablos-decaying-orthodox-church
            quote: "since one of my core goals for the project was optimization, I decided not to go with volumetrics. Instead, I took inspiration from game lighting; simple fog cards and a cloudy skydome were used as the backdrop for the scene."
          - work: epic-games-ue-performance-guidelines-for-artists
            page: "For Artists"
            quote: "translucent materials are slowest because of overdraw"
      - id: fog-volumetric
        name: "Volumetric fog"
        plain: "Density and light worked out at every point in view. Choose it when lamps and sun must light the air itself, or when density must change from place to place. Unreal Engine turns it off at its Low and Medium shadow settings, so the scene must still read without it."
        sources:
          - work: epic-games-volumetric-fog
            quote: "Volumetric Fog computes participating media density and lighting at every point in the camera frustum to support varying densities and any number of lights that affect the fog."
          - work: epic-games-volumetric-fog
            page: "Performance"
            quote: "At the Low and Medium Shadow levels, Volumetric Fog is turned off."
sources:
  - work: docs-gl-glfog
    page: "Description"
    quote: "Fog blends a fog color with each rasterized pixel fragment's post-texturing color using a blending factor f."
  - work: opengl-other-atmospheric-effects
    page: "17.8 Other Atmospheric Effects"
    quote: "The exponential fog equation has some physical basis. It is the result of integrating a uniform attenuation between the object and the viewer."
  - work: epic-games-exponential-height-fog
    page: "Exponential Height Fog"
    quote: "Exponential Height Fog creates more density in low places of a map and less density in high places."
  - work: sebastien-hillaire-physically-based-and-scalable-atmospheres
    page: "What are we talking about?, slide 2"
    quote: "When light scattering happens between objects and your eyes, this physical interaction is called aerial perspective. Those objects then look like they are in a fog."
---
