---
term: Local planning
aka: [obstacle avoidance, local planner, path follower, trajectory planner, reactive planning]
kind: process
plain: Local planning picks the next short stretch of motion from what the sensors see now. It steers toward the route from the motion planner and may leave that route to miss an obstacle.
does: It keeps a mobile robot moving around people and objects that the planned route did not know about.
ask: Does this robot need to react to moving obstacles, follow its path exactly, or both?
cues:
  - Robot curving around a person and rejoining its route
  - Fan of short candidate paths in front of the robot
  - Slowing down near obstacles
range: For one sampling method, MPPI, a 2023 survey by ROS 2 maintainers reports good results with 1,000 samples at 50 Hz or 2,000 samples at 30 Hz.
trouble: The robot stops or dithers in front of an obstacle although a way round exists.
at: [-0.344, -0.0318, 0.02]
links:
  - {to: motion-planning, rel: see also}
  - {to: collision-checking, rel: see also}
  - {to: drive-base, rel: controls}
variants:
  - label: Local planner
    items:
      - id: lp-dwb
        name: Dynamic window (DWA, DWB)
        plain: It scores a fan of short arcs that the robot can reach from its present speed. Choose it for a base that turns on the spot, where little else moves and leaving the path a little helps. It needs little computing. It is wrong where getting round needs a move that looks worse at first, because it can stick.
        sources:
          - work: steve-macenski-et-al-from-the-desks-of-ros
            page: p. 6
            quote: "This set contains constant velocities which create circular arcs when projected forward - a simple trajectory. Each arc is scored against a set of critic functions and the best weighted average velocity is selected"
          - work: steve-macenski-et-al-from-the-desks-of-ros
            page: p. 6
            quote: "While this can be effective in a number of environments and boasts low computational com-plexity, it is often susceptible to local minima."
          - work: steve-macenski-et-al-from-the-desks-of-ros
            page: p. 24
            quote: "DWB is a middle-ground all-around option when not in dynamic scenes but deviations from the path would be beneficial"
      - id: lp-mppi
        name: Sampled prediction (MPPI)
        plain: It adds random changes to its last best trajectory, scores each result and moves toward the good ones. Choose it when people or vehicles cross the robot's way. It needs enough computing power to score many samples at a high rate.
        sources:
          - work: steve-macenski-et-al-from-the-desks-of-ros
            page: p. 8
            quote: "It is exceptionally effective at reacting to dynamic obstacles intelligently even when not explicitly modeled as dynamic in the cost map."
          - work: steve-macenski-et-al-from-the-desks-of-ros
            page: p. 8
            quote: "it is important that this controller runs at a sufficiently high rate with a sufficiently large number of samples."
      - id: lp-teb
        name: Timed elastic band (TEB)
        plain: It bends a chain of timed poses until the whole chain costs least. Choose it for a car-like base that needs to plan its turns ahead. Its limits are soft, so a badly set weight can let it pass too close to an obstacle.
        sources:
          - work: steve-macenski-et-al-from-the-desks-of-ros
            page: p. 25
            quote: "TEB and MPPI provide predictive controllers while RPP provides exact path following behaviors to car-like robots."
          - work: steve-macenski-et-al-from-the-desks-of-ros
            page: p. 7
            quote: "no guarantees can be given on the optimized solution, e.g., kinematic constraints may not be perfectly respected, or an insufficient weight on the obstacle distance constraint may result in the TEB skirting close to obstacles."
      - id: lp-rpp
        name: Regulated pure pursuit
        plain: It drives an arc to a point ahead on the path, and slows near obstacles and in tight turns. Choose it when the robot must stay on its path. It is wrong when the robot has to go around something. It slows, then stops and waits for a new route or for the obstacle to move.
        sources:
          - work: steve-macenski-et-al-from-the-desks-of-ros
            page: p. 9
            quote: "RPP still has great utility in exact path following behaviors, including respecting direction changes in feasible plans."
          - work: steve-macenski-et-al-from-the-desks-of-ros
            page: p. 9
            quote: "the robot is slowed when close to obstacles or the curvature of the turn exceeds configurable limits."
          - work: steve-macenski-et-al-from-the-desks-of-ros
            page: p. 8
            quote: "rather than adaptively avoiding collisions, these controllers will simply stop without going around an obstacle in its way. They will wait for a new global route to be selected or the obstacle moves from its path."
sources:
  - work: steve-macenski-et-al-from-the-desks-of-ros
    page: p. 5
    quote: "Reactive trajectory planners use knowledge of the sur-rounding environment to construct collision-free trajectories towards the objective. They do so separately from global planning to ensure obstacle avoidance which is reactive to changes in the local environment"
  - work: steve-macenski-et-al-from-the-desks-of-ros
    page: p. 8
    quote: "1000 samples at 50 Hz or 2000 samples at 30 Hz yield good results"
unverified: No local planner here is a safety function. Protecting people needs a separate stop or separation function, built to the performance level that the risk assessment requires.
deeper: The next level would hold the cost map, critic weights, velocity and acceleration limits, robot footprint, goal tolerance and progress checks.
---
