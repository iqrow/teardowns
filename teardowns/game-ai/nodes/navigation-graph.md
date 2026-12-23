---
term: Navigation graph
aka: [map representation, navigation mesh, waypoint graph]
kind: part
plain: "The locations and connections that pathfinding is allowed to search."
does: "Compresses the world into a representation with enough detail for useful routes and few enough nodes for the available budget."
ask: "Which places are nodes, which connections are edges, and what detail is lost by this representation?"
cues: ["Grid cells, waypoint dots, polygon borders or coarse regions", "Edges that stop at doors, bridges or corners", "A debug view showing the graph separate from render geometry"]
trouble: "The graph is too dense to search, too coarse to express a useful route, or disconnected at a real crossing."
at: [-0.62, 1.1, 0.08]
variants:
  - label: Representation
    items:
      - id: nav-grid
        name: Grid
        plain: "A regular array of walkable cells connected to their neighbours. Choose it when the cost of movement differs from tile to tile. Where large areas cost the same, the search repeats identical steps."
        why: "It counts as a grid when the representation divides space into uniform tiles, even if the rendered world is not tiled."
        sources:
          - work: patel-map-representations
            page: "Grids"
            quote: "A grid map uses a uniform subdivision of the world into small regular shapes sometimes called \"tiles\"."
          - work: patel-map-representations
            page: "Grids"
            quote: "If your movement costs are uniform across large areas of space (as in the examples I’ve used in this document), then using grids can be quite wasteful."
      - id: nav-waypoints
        name: Waypoints
        plain: "A sparse graph of meaningful points such as corners, doors, intersections or cover positions. When every pair of obstacle corners that can see each other is joined (a visibility graph), paths are the shortest possible. Avoid that in large open areas, because the number of links grows with the square of the number of corners."
        why: "It counts as waypoints when authored or computed points carry the route graph instead of every walkable cell."
        sources:
          - work: patel-map-representations
            page: "Polygonal maps"
            quote: "we choose those corners (red circles) as the key \"navigation points\" points to tell A* about"
          - work: patel-map-representations
            page: "Navigation Meshes"
            quote: "The visibility graph representation would produce the pink path, which is ideal."
          - work: patel-map-representations
            page: "Polygonal maps"
            quote: "if there are N corners (vertices), you have up to N 2 edges."
            flag: "The source writes N squared as a superscript."
      - id: nav-mesh
        name: Navigation mesh
        plain: "A graph over connected polygons that represent walkable space. Choose it to keep the graph small over large walkable areas. Routes through the middle of each polygon look poor until they are smoothed."
        why: "It counts as a navigation mesh when walkable regions, rather than obstacles or individual tiles, form the primary representation."
        sources:
          - work: patel-map-representations
            page: "Navigation Meshes"
            quote: "we can represent the walkable areas with non-overlapping polygons, also called a navigation mesh."
          - work: patel-map-representations
            page: "Navigation Meshes"
            quote: "Using a navigation mesh makes the map manageable but the path quality suffers. We can make the path look better by smoothing it."
      - id: nav-hierarchical
        name: Hierarchical graph
        plain: "Several graph resolutions, from local detail to larger regions, searched as a route and then refined. Choose it when routes are long and the search is too slow. The route may be slightly longer than the best one."
        why: "It counts as hierarchical when a coarse route limits the search before finer routes fill in local movement."
        sources:
          - work: patel-map-representations
            page: "Hierarchical"
            quote: "A hierarchical map has many levels in its representation."
          - work: patel-map-representations
            page: "Hierarchical"
            quote: "In general, pathfinding in a hierarchical map will not produce optimal paths, but they are usually close."
  - label: "Special links"
    items:
      - id: link-drop
        name: "One-way drop"
        plain: "An agent can fall off a ledge but may have no way back up. Store the link in one direction only, or a route will send agents to the foot of a wall they cannot climb."
        sources:
          - work: van-waveren-quake-iii-arena-bot
            page: "Section 6.4, p. 36"
            quote: "The player will not be able to walk back up, the player will have to jump back up or may not be able to get back up directly at all."
      - id: link-jump
        name: "Jump"
        plain: "Join two areas across a gap. Follow the whole arc of the jump before you add the link, because something may be in the way."
        sources:
          - work: van-waveren-quake-iii-arena-bot
            page: "Section 6.4, p. 38"
            quote: "Basically the full player movement along the jump arch is predicted to see if the player would bump into any obstacles."
      - id: link-carried
        name: "Lift or jump pad"
        plain: "The world carries the agent. Add a link for each direction it carries. Quake III links its lifts from bottom to top only."
        sources:
          - work: van-waveren-quake-iii-arena-bot
            page: "Section 6.4, p. 39"
            quote: "‘elevator’ reachabilities are only created from areas nearby the bottom position towards areas nearby the top position."
      - id: link-paid
        name: "Move with a price"
        plain: "A move that costs something, such as a rocket jump that burns health. Add it only where the gain is worth it. Quake III makes these links only towards areas that hold an item."
        sources:
          - work: van-waveren-quake-iii-arena-bot
            page: "Section 6.4, p. 39"
            quote: "The player of course gets damaged by the rocket but does not necessarily get killed."
          - work: van-waveren-quake-iii-arena-bot
            page: "Section 6.4, p. 39"
            quote: "For the bots, ‘rocket jump’ reachabilities are only created towards areas that have one or more items in them."
sources:
  - work: patel-map-representations
    page: "Map representations"
    quote: "The map representation can make a huge difference in the performance and path quality."
  - work: epic-unreal-navigation-system
    page: "Navigation System"
    quote: "The system generates a Navigation Mesh from the collision geometry in the Level and divides the mesh into tiles. These tiles are then divided into polygons to form a graph that is used by Agents when navigating to their destination."
---
