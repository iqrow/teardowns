---
term: "Water"
aka:
  - "water surface"
  - "pond"
  - "lake"
  - "swamp"
  - "river"
  - "sea and ocean"
  - "shoreline"
  - "water shader"
kind: part
plain: "The surface of a pond, swamp, river or sea. It has its own motion, and light passes into it, scatters, fades and reflects."
does: "Marks the low ground, mirrors the sky and shore, and can show the player which way to go."
ask: "Is this water still, flowing or open sea, and how far down should the player see?"
cues:
  - "The surface stays level or falls along one course while the ground around it rises and dips"
  - "Ripples slide across it, or a current bends round rocks"
  - "Shallows show the bed and deep water hides it"
  - "Lamps, sky and shore repeat in it"
trouble: "The ripple pattern repeats across the whole surface, the current runs straight through a rock, or a lamp by the shore has a reflection brighter than the lamp."
at: [1.12, 0.1, 0.1]
links:
  - {to: landform, rel: see also}
  - {to: reflections, rel: see also}
  - {to: wetness, rel: see also}
  - {to: tiling-breakup, rel: see also}
variants:
  - label: "Water body"
    items:
      - id: water-still
        name: "Still: pond, lake or swamp"
        plain: "One level surface held in by its banks. Choose it where the whole shore sits at one height. A strong white foam line is rare on a natural lake, so add one only when the style asks for it."
        sources:
          - work: epic-games-water-body-actors
            page: "Lake Water Body"
            quote: "Each of its spline points is limited to having all points reside at the same height, unlike river spline points."
          - work: kolja-bopp-stylized-water-shader-nimue
            page: "Foam Lines"
            quote: "Due to the weaker waves, distinctive foam lines are rarely observed on natural lakes, but they can be included in a stylization for aesthetic purposes."
      - id: water-river
        name: "River or stream"
        plain: "A surface that follows a course and can drop along it. Choose it where water runs downhill or joins two other waters. Do not drive it with wind waves: the current along the course moves the surface."
        sources:
          - work: epic-games-water-body-actors
            page: "River Water Body"
            quote: "Rivers allow spline points to have varying heights. They do not drive surface motion using waves. Instead, rivers use velocity from the individual points along the spline to drive motion."
          - work: epic-games-water-body-actors
            page: "River Water Body"
            quote: "River Water Bodies act as connections between other water bodies."
      - id: water-ocean
        name: "Open sea"
        plain: "A surface with one shoreline that runs out to the horizon. Choose it when the view has no far bank. Do not carry the detailed mesh all the way out: a simpler mesh in the same colour fills the distance."
        sources:
          - work: epic-games-water-body-actors
            page: "Ocean Water Body"
            quote: "The Ocean Water Body is defined by a closed loop spline that forms a shoreline and renders water out to a far distance from those spline points."
          - work: epic-games-water-body-actors
            page: "Ocean Water Body"
            quote: "The example below demonstrates how the simplified water mesh can fill the empty space without the added cost of a highly tessellated mesh and complex material."
  - label: "Surface motion"
    items:
      - id: water-panning-normals
        name: "Sliding ripple maps"
        plain: "Two samples of a ripple normal map slide across each other on a flat mesh. Choose it for small ripples on calm water. It cannot show large waves, because the mesh stays flat."
        sources:
          - work: catlike-coding-flow
            url: https://catlikecoding.com/unity/tutorials/flow/waves/
            page: "Waves"
            quote: "Animating textures can create the illusion of a moving surface, but the mesh surface itself remains motionless. This is fine for small ripples, but cannot represent larger waves."
          - work: kolja-bopp-stylized-water-shader-nimue
            quote: "create a wave normal map in Substance 3D Designer, sample it twice, and continuously offset the samples' UV coordinates in opposing directions at different speeds"
      - id: water-flow-map
        name: "Flow map"
        plain: "An authored map gives each point its own direction, so the ripples bend round obstacles. Valve made theirs with a 3D tool, Houdini, because painting one directly was impractical. Choose it when the player should read the current: in playtests of one swamp level, flowing water cut wrong turns by 17%. It costs more per pixel than sliding two ripple maps."
        sources:
          - work: alex-vlachos-water-flow-in-portal-2
            page: "p. 9, Algorithm Overview"
            quote: "Artists author a flow map (a texture containing 2D flow vectors)"
          - work: alex-vlachos-water-flow-in-portal-2
            page: "p. 7"
            quote: "In practice, we found testers took 17% fewer wrong turns and decreased the time it took to traverse the level!"
          - work: alex-vlachos-water-flow-in-portal-2
            page: "p. 40, Performance"
            quote: "Additional arithmetic pixel shader instructions: 21"
          - work: alex-vlachos-water-flow-in-portal-2
            page: "p. 12, Artists Author Flow Maps"
            quote: "Impractical to paint directly • We use Houdini to create vector flow maps"
      - id: water-displaced-waves
        name: "Displaced waves"
        plain: "The mesh itself rises and falls. Choose it for a sea or a big lake, where wind raises large waves that last. Plain sine waves look rounded; a rough sea needs sharper peaks and broader troughs."
        sources:
          - work: catlike-coding-flow
            url: https://catlikecoding.com/unity/tutorials/flow/waves/
            page: "Waves"
            quote: "On large bodies of water—like an ocean of big lake—the wind can create big waves that can persist for a long time."
          - work: randima-fernando-gpu-gems
            url: https://developer.nvidia.com/gpugems/gpugems/part-i-natural-effects/chapter-1-effective-water-simulation-physical-models
            page: "ch. 1 by Mark Finch, Gerstner Waves"
            quote: "sine waves have a rounded look to them—which may be exactly what we want for a calm, pastoral pond. But for rough seas, we need to form sharper peaks and broader troughs."
  - label: "Clarity"
    items:
      - id: water-murky
        name: "Murky"
        plain: "The bed is hidden, so an opaque surface is enough. Choose it for water full of mud, or covered in weed, debris or foam. It fails for clear water, where the player should see into it."
        sources:
          - work: catlike-coding-flow
            url: https://catlikecoding.com/unity/tutorials/flow/looking-through-water/
            page: "Looking Through Water"
            quote: "This works for water or other liquids that are very murky, or are covered with a layer of debris, foam, plants, or something else that blocks light. But clear water is transparent, which requires a transparent shader."
      - id: water-clear
        name: "Clear"
        plain: "Light scatters and fades on its way down, so shallow objects show and deep ones disappear. Choose it when the player should see what lies under the surface. Full translucency is very costly to render. In Unreal Engine the single-layer water model is the cheaper choice."
        sources:
          - work: epic-games-single-layer-water
            page: "Absorption Coefficients"
            quote: "Small coefficients allow for light to transmit easily through the medium, giving it a more transparent appearance."
          - work: kolja-bopp-stylized-water-shader-nimue
            quote: "While a Default Lit Translucent material with Surface Forward Shading offers the most control, it is very costly to render. The more efficient choice is the Single Layer Water shading model"
sources:
  - work: epic-games-single-layer-water
    quote: "It is a physically-based shading model that supports proper light scattering, absorption, reflection and refraction, and shadowing on water surfaces."
  - work: alex-vlachos-water-flow-in-portal-2
    page: "p. 7"
    quote: "Early Left 4 Dead 2 playtests showed players were confused and got lost often in the swamps"
  - work: toivo-huhtaniska-outskirts
    quote: "because he was standing by the pool of water, the reflection of the lantern was somehow brighter than a thousand suns"
deeper: "Shoreline foam and wet banks, caustics, underwater fog and light, waterfalls, wakes round a moving figure, and buoyancy."
---
