---
term: "Wet surfaces"
aka:
  - "wetness"
  - "rain-soaked ground"
  - "puddles"
  - "damp ground"
  - "muddy"
  - "wet look"
kind: knob
plain: "How much water sits in and on a surface, from filled pores to a standing puddle. A rough material turns darker and shinier as the water fills its pores."
does: "Shows rain, mud or nearby water without a new model, and gives lamps and sky something to shine in."
ask: "Which of these materials soak up water, and where would it collect?"
cues:
  - "Soil, brick and bark turn darker and shinier"
  - "Glass, metal and polished stone hardly change"
  - "Puddles lie in hollows, cracks and ruts"
range: "One published wet-road model multiplies diffuse by 0.1 to 0.3 and specular by 5 to 10. For wet ground with no standing water, Sébastien Lagarde's own shader code multiplies diffuse by as little as 0.3 and gloss by up to 2.5, and does not touch specular. Where water stands, it moves specular to 0.02, the value for water."
trouble: "Every material darkens by the same amount, so glass and polished stone look wrong, or puddles sit where no hollow would hold them."
at: [-0.15, 0.1, 0.05]
links:
  - {to: roughness, rel: lowers}
  - {to: albedo, rel: lowers}
  - {to: reflections, rel: see also}
  - {to: water, rel: see also}
  - {to: decals, rel: see also}
  - {to: lighting-scenario, rel: see also}
variants:
  - label: "Wet state"
    items:
      - id: wet-damp
        name: "Wet"
        plain: "Water fills the pores but none stands on top: darker and shinier, with the relief still showing. Choose it for porous ground and walls after rain or beside water. It does almost nothing on polished stone, glass or metal."
        sources:
          - work: sebastien-lagarde-water-drop
            page: "Water influence on material, water accumulation and puddles"
            quote: "Type 2: a wet region; i.e., the region where the road surface is wet but no water gathers"
          - work: sebastien-lagarde-wet-surfaces
            page: "Wet surfaces, Theory"
            quote: "smooth materials (glass, marble, plastic, metal, painted surface, polished surface…) don’t change."
          - work: nicolas-pablos-decaying-orthodox-church
            quote: "The closeness to the water meant the ground had to be muddy and wet, so I paid extra attention to the Albedo and Roughness maps."
      - id: wet-drenched
        name: "Drenched"
        plain: "Water lingers in cracks and at the edge of a puddle, but no puddle forms. Choose it as the band between wet ground and a puddle, so the puddle fades out instead of stopping at a line."
        sources:
          - work: sebastien-lagarde-water-drop
            page: "Water influence on material, water accumulation and puddles"
            quote: "Type 3: a drenched region; i.e., the region where water remains to some extent but no puddles are formed, or the region of the margin of a puddle"
          - work: sebastien-lagarde-water-drop
            page: "Water influence on material, water accumulation and puddles"
            quote: "For the margin region of puddles (type 3) a simple weighting function between the two previous models is proposed."
          - work: sebastien-lagarde-water-drop
            page: "Water influence on material, water accumulation and puddles"
            quote: "When it rains water accumulate in ground crack, gap and deformation."
      - id: wet-puddle
        name: "Puddle"
        plain: "Standing water, flat and mirror-like, that hides the relief under it. Choose it in cracks, gaps and dips after heavy rain; it can stay long after the rain stops. Let an artist control where each one lies."
        sources:
          - work: sebastien-lagarde-water-drop
            page: "Water influence on material, water accumulation and puddles"
            quote: "When it rains water accumulate in ground crack, gap and deformation. With sufficient precipitation puddles can appear and stay a long time even after it stop to rain"
          - work: sebastien-lagarde-water-drop
            page: "Water influence on material, water accumulation and puddles"
            quote: "Puddles placement need to be control by the artists and we use the alpha channel of vertex colors of a mesh for this purpose."
sources:
  - work: sebastien-lagarde-wet-surfaces
    page: "Wet surfaces, Theory"
    quote: "The main visual cue people retain is that wet surfaces look darker, more specular and exhibit subtle changes in saturation and hue when wet"
  - work: sebastien-lagarde-wet-surfaces
    page: "Wet surfaces, Theory"
    quote: "A rough material has small air gaps or pores which will be filling by water when wetting process begin."
  - work: sebastien-lagarde-water-drop
    page: "Water influence on material, water accumulation and puddles"
    quote: "When a surface is wet (type 2), the paper suggest to apply a reflection coefficient of 5 to 10 on the specular and 0.1 to 0.3 on the diffuse."
  - work: toivo-huhtaniska-outskirts
    quote: "To highlight the wetness of roofs and ground, I added little blue lights to give juicy specular reflections."
  - work: sebastien-lagarde-water-drop
    page: "Water influence on material, water accumulation and puddles"
    quote: "Diffuse *= lerp(1.0, 0.3, WetLevel); // Not the same boost factor than the paper Gloss = min(Gloss * lerp(1.0, 2.5, WetLevel), 1.0);"
    flag: "That specular stays the same on wet ground is read from the function, which takes only diffuse and gloss."
  - work: sebastien-lagarde-water-drop
    page: "Water influence on material, water accumulation and puddles"
    quote: "Water F0 specular is 0.02 (based on IOR of 1.33)"
deeper: "Rain ripples and streaks, a wetness value driven by weather, porosity maps, drying over time and snow melt."
---
