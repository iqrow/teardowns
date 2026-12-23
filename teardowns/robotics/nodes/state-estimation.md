---
term: State estimation
aka: [localization, localisation, where am I, positioning, GPS, GNSS]
kind: process
plain: State estimation combines a motion model with noisy sensor measurements to infer pose, velocity, and uncertainty.
does: Gives planners and controllers their best current belief about the robot.
ask: How uncertain is the estimate, and does that uncertainty match observed errors?
cues:
  - Pose, velocity and uncertainty estimate
  - Estimate checked against observed errors
children: [bayes-filter, odometry, slam]
at: [0, 0.39, 0.25]
variants:
  - label: Position problem
    items:
      - id: pos-odometry
        name: Odometry only
        plain: The robot adds up its own motion from the start. Choose it for short moves, or as the smooth input to one of the other three. On a long route the error keeps growing, though recent camera-and-IMU odometry can keep it under 0.5% of the distance.
        sources:
          - work: cesar-cadena-et-al-past-present-and-future-of
            page: "§I"
            quote: "if we sacrifice loop closures, SLAM reduces to odometry"
          - work: cesar-cadena-et-al-past-present-and-future-of
            page: "§I"
            quote: "In the absence of a map, dead-reckoning would quickly drift over time"
            flag: the short-move and smooth-input rules are inferred
          - work: cesar-cadena-et-al-past-present-and-future-of
            page: "§I"
            quote: "recent odometry algorithms are based on visual and inertial … and have very small drift (< 0.5% of the trajectory length"
      - id: pos-known-map
        name: Localise in a known map
        plain: The robot matches its sensors to a map or landmarks it already has. Choose it for a site that is mapped once and stays much the same. It is wrong when the place has changed or was never mapped.
        sources:
          - work: cesar-cadena-et-al-past-present-and-future-of
            page: "§I"
            quote: "In some robotics applications the location of a set of landmarks is known a priori. For instance, a robot operating on a factory floor can be provided with a manually-built map of artificial beacons in the environment."
          - work: cesar-cadena-et-al-past-present-and-future-of
            page: "§I"
            quote: "In such scenarios, SLAM may not be required if localization can be done reliably with respect to the known landmarks."
            flag: the changed-place warning is inferred
      - id: pos-slam
        name: Build the map while moving (SLAM)
        plain: The robot maps the place and finds itself in that map at the same time. Choose it when there is no map. It weakens in a long plain corridor, where every stretch looks the same to a lidar.
        sources:
          - work: cesar-cadena-et-al-past-present-and-future-of
            page: "§I"
            quote: "SLAM finds applications in all scenarios in which a prior map is not available and needs to be built."
          - work: marco-tranzatto-mihir-dharmadhikari-lukas
            quote: "the smooth planar walls created a featureless self-similar environment along the principal direction of the corridor. Accordingly, this rendered the underlying LiDAR pose estimation optimization briefly ill-conditioned"
      - id: pos-external
        name: Outside reference (GNSS, beacons)
        plain: Satellites or fixed beacons give the position. Choose it where their signals reach, such as open ground. GPS is no use indoors. Satellites alone may be too coarse. DJI says its Matrice 350 RTK drone hovers within 1.5 m sideways on satellites, and within 0.1 m with correction data (RTK).
        sources:
          - work: cesar-cadena-et-al-past-present-and-future-of
            page: "§I"
            quote: "Another example is the case in which the robot has access to GPS (the GPS satellites can be considered as moving beacons at known locations)."
          - work: cesar-cadena-et-al-past-present-and-future-of
            page: "§I"
            quote: "Indoor operation rules out the use of GPS to bound the localization error"
          - work: dji-matrice-350-rtk-specifications
            page: Hovering Accuracy
            quote: "Horizontal: ±0.3 m (with vision positioning) ±1.5 m (with GNSS positioning) ±0.1 m (with RTK positioning)"
            flag: maker's figures for moderate or no wind
sources:
  - work: timothy-d-barfoot-state-estimation-for-robotics
    url: https://asrl.utias.utoronto.ca/~tdb/bib/barfoot_ser24.pdf
    page: Chs. 3, 6–8
    quote: "This classic technique for linear systems (whose measurements are corrupted by Gaussian noise) is famously known as the Kalman filter, and has been the workhorse of estimation for the more than 60 years since its inception."
    flag: author PDF
---
