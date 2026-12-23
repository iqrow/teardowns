---
term: "Collision"
aka:
  - "collider"
  - "collision mesh"
  - "invisible wall"
  - "getting stuck on the scenery"
  - "snagging"
  - "walking through walls"
  - "blocking volume"
kind: part
plain: "The unseen shape that stops players, shots and falling objects. It is separate from the mesh the player sees."
does: "Lets the player walk past, lean on and land on scenery without falling through it or catching on its detail."
ask: "What must stop here, and would the visible shape catch a player who slides along it?"
cues:
  - "A player slides along a ruined wall without catching"
  - "A dropped ball rests on a chair seat"
  - "The editor view shows plain boxes round detailed props"
trouble: "The player walks through a door, catches on a loose brick, or a dropped object slides off a slope nobody can see."
at: [0.48, 0.3, 0.24]
links:
  - {to: blockout, rel: see also}
  - {to: gameplay-readability, rel: see also}
  - {to: modular-kit, rel: see also}
variants:
  - label: "Collision shape"
    items:
      - id: collision-simple
        name: "Simple shapes"
        plain: "Boxes, spheres, capsules or a loose hull round the object. Choose it for most props and for anything that moves. One hull over a chair makes a slope that objects slide off, so build the seat and back from separate boxes."
        sources:
          - work: epic-games-simple-versus-complex-collision
            quote: "Simple Collision are primitives like cubes, spheres, capsules, and convex hulls. Complex Collision is the trimesh of a given object."
          - work: unity-mesh-colliders
            quote: "A good approach is to use Mesh colliders for static scene geometry, and compound colliders for moving GameObjects."
          - work: epic-games-simple-versus-complex-collision
            quote: "the chair on the left has simple collision, and when the Pawn above it falls onto it, it will slide off the large angled surface that covers the seat"
          - work: unity-compound-colliders
            quote: "They are useful when you need an accurate collider for a concave shape"
      - id: collision-mesh
        name: "The mesh itself"
        plain: "Every triangle of the mesh stops things. Choose it for fixed scenery whose exact shape matters, such as a chair seat. It costs more than simple shapes, and in Unreal Engine an object set up this way cannot itself fall or tumble as a physics object."
        sources:
          - work: epic-games-simple-versus-complex-collision
            quote: "the chair on the right is using Use Complex Collision As Simple, and when the Pawn above it falls, it will land on the seat of the chair and stay there"
          - work: unity-mesh-colliders
            quote: "The precision of a Mesh collider comes with a higher processing overhead than primitive colliders"
          - work: epic-games-simple-versus-complex-collision
            quote: "if you are using UseComplexAsSimple you cannot simulate the object, but you can use it to collide with other simulated (simple) objects"
      - id: collision-blocking
        name: "Blocking volume"
        plain: "One smooth unseen wall placed in front of rough scenery. Choose it along ruined walls, cliffs and clutter, so the player slides past."
        sources:
          - work: epic-games-fortnite-clean-collision
            quote: "put an invisible barrier along such a shape that will help the player slide smoothly along the barrier surface"
          - work: epic-games-volume-actors
            page: "Blocking Volume"
            quote: "You can use Blocking Volumes instead of collision surfaces on Static Meshes, particularly in the case of walls in structures."
sources:
  - work: epic-games-static-mesh-collision
    page: "Collision On a Simple Shaped Mesh"
    quote: "Without collision, the player can walk through the door."
  - work: epic-games-fortnite-clean-collision
    quote: "Some walls and other props have irregular shapes. A player walking past one of these can snag on the shape if they touch it."
unverified: "That a blocking volume across visibly open space reads as an invisible wall is common player language, with no opened source here."
deeper: "Collision channels, step height and slope limits, cover and climb markers, camera collision, physics materials and nav meshes."
---
