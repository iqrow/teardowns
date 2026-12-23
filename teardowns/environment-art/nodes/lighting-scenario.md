---
term: "Lighting scenario"
aka:
  - "time of day"
  - "weather light"
  - "night lighting"
  - "golden hour"
  - "overcast"
  - "day and night"
  - "relighting a scene"
  - "mood lighting"
kind: knob
plain: "The time of day and weather a scene is lit for. Each scenario is a full set of sun, sky, fog, lamps and exposure."
does: "Sets contrast and colour for every surface at once, and decides which forms stand out."
ask: "What does this hour and weather do to contrast, and can the player still read the route?"
cues:
  - "Shadows are short under a high sun and long under a low one"
  - "Under cloud, shadows are weak and light is even"
  - "After dark, lamps and lit windows carry the scene"
range: "From clear midday (hard light) through low sun (long shadows, warm) and overcast (even and cool) to dusk and night."
trouble: "The scene looks flat, exposure and bloom set at noon make dusk and night unreadable, or a material that was fine by day shows distracting bright spots after dark."
at: [-0.8, 1.15, 0.35]
links:
  - {to: key-light, rel: controls}
  - {to: sky, rel: controls}
  - {to: exposure, rel: controls}
  - {to: fog, rel: controls}
  - {to: local-lights, rel: controls}
  - {to: gameplay-readability, rel: see also}
  - {to: wetness, rel: see also}
variants:
  - label: "Time and weather"
    items:
      - id: scenario-midday
        name: "Clear midday"
        plain: "The sun is high, so light is hard and shadows are short and dark. Choose it for bright open places, such as a beach with clear water. It fails in a cluttered scene, where hard shadows tangle: keep the shapes few and well apart."
        sources:
          - work: envato-tuts-natural-light
            page: "Shooting at Noon"
            quote: "The light during the middle of the day is hard."
          - work: envato-tuts-natural-light
            page: "Shooting at Noon"
            quote: "Landscapes, especially those bright saturated beachscapes without clouds in the sky, with transparent sea waters you see in travel brochures are often shot during midday."
          - work: fstoppers-light-bad
            quote: "With fewer elements competing for attention, the harsh shadows have less to tangle with."
      - id: scenario-low-sun
        name: "Low sun"
        plain: "The sun is near the horizon: warm light, long shadows. Choose it when a big form looks flat, because one side catches the light and the other falls into shadow. Shadows are long, so check the route again at this hour."
        sources:
          - work: envato-tuts-natural-light
            quote: "At this hour the shadows are longer, contributing to create more patterns and define volume on subjects, be it a mountain range or the shoreline."
          - work: nicolas-pablos-decaying-orthodox-church
            quote: "I started by creating a more overcast lighting setup, but it was flattening the scene too much, so I decided to go with this late sundown."
          - work: nicolas-pablos-decaying-orthodox-church
            quote: "The best way to create contrast is to have light on shadow. Notice how half of the bell tower is lit, and the other is in shadow."
          - work: beamng-level-atmosphere-and-lighting
            page: "7.3 Requirements and considerations"
            quote: "validate visibility and contrast at multiple times of day"
      - id: scenario-overcast
        name: "Overcast"
        plain: "Cloud spreads the light, so it is even and cool with weak shadows. Choose it when detail must show everywhere, in the dark parts too. It fails when the scene needs light against shadow to look deep."
        sources:
          - work: envato-tuts-natural-light
            quote: "diffused light (when a cloud layer creates like a studio softbox effect) lowers contrast and creates a cooler look to the photograph"
          - work: art-wolfe-angles-of-light
            page: "Overcast"
            quote: "It provides even illumination from light to dark, without creating harsh shadows or blown-out highlights. It does the most to show all aspects of your subject"
          - work: nicolas-pablos-decaying-orthodox-church
            quote: "I started by creating a more overcast lighting setup, but it was flattening the scene too much"
      - id: scenario-twilight
        name: "Dawn or dusk"
        plain: "The sun is below the horizon and the sky is the main light. Choose it to show the main shapes as silhouettes against a brighter sky. Exposed for that sky, the shapes go dark, so it fails where the player must read detail on them."
        sources:
          - work: estelle-cozot-times-of-day
            quote: "Dawn: The goal for this scene was to silhouette the main elements, so I focused heavily on adjusting the sky’s intensity."
          - work: timeanddate-twilight-types
            quote: "Twilight is the time between day and night when there is light outside, but the Sun is below the horizon. It occurs when Earth’s upper atmosphere scatters and refracts sunlight, which illuminates the lower atmosphere."
          - work: estelle-cozot-times-of-day
            quote: "I adjusted the exposure to ensure the sky’s brightness was at the right level to achieve this effect."
            flag: "Supports exposing for the sky. That the shapes then lose detail is an inference."
      - id: scenario-night
        name: "Night"
        plain: "Lamps, windows and glowing surfaces supply most of the light. Aim lamps at the places that matter, such as a crossing or a tunnel. It fails when a key route is lost in the dark or washed out by glare."
        sources:
          - work: estelle-cozot-times-of-day
            quote: "Night: For this scenario, I relied heavily on emissive shaders, as nearly all the interior GI originates from them."
          - work: beamng-level-atmosphere-and-lighting
            page: "7.5 Local lighting"
            quote: "Prefer targeted point/spot lights for points of interest and road furniture (intersections, tunnels)."
          - work: beamng-level-atmosphere-and-lighting
            quote: "Ensure key routes remain readable at dusk and night with minimal discomfort (glare, excessive darkness)."
sources:
  - work: estelle-cozot-times-of-day
    quote: "I create sub-levels for each lighting scenario and load them into the persistent level."
  - work: beamng-level-atmosphere-and-lighting
    quote: "An exposure or bloom setup that looks good at noon can make dusk and night scenes unreadable."
  - work: estelle-cozot-times-of-day
    quote: "I realized that the ground material produced distracting specular spots due to the emissive planes. To resolve this, I increased the roughness of the material"
deeper: "Moving day and night cycles, moonlight, storms and lightning, seasonal light, and blending from one scenario to the next."
---
