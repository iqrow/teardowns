---
term: Bayes filter
aka: [Kalman filter, sensor fusion]
kind: loop
plain: A Bayes filter predicts a belief through a motion model and then conditions it on a new measurement.
does: Fuses sensors into one state estimate with an explicit belief or covariance.
ask: Which filter matches the motion, measurement, and uncertainty distributions?
children: [prediction-step, update-step, noise-covariances]
at: [0.2545, 0, 0.02]
pattern: pattern-predict-correct
loop:
  type: cycle
  through: [prediction-step, update-step]
variants:
  - label: Filter
    items:
      - id: filter-ekf
        name: Extended Kalman filter
        plain: Linearizes nonlinear motion and measurement models near the current estimate and propagates a Gaussian mean and covariance. Choose it when there is one good first guess and the models are close to straight lines. It is wrong when the robot could be in one of several places.
        sources:
          - work: timothy-d-barfoot-state-estimation-for-robotics
            url: https://asrl.utias.utoronto.ca/~tdb/bib/barfoot_ser24.pdf
            page: Ch. 6
            quote: "The EKF is still the mainstay of estimation and data fusion in many circles, and can often be effective for mildly nonlinear, non-Gaussian systems."
            flag: author PDF
          - work: steve-macenski-et-al-from-the-desks-of-ros
            page: p. 19
            quote: "Particle filters represent non-Gaussian statistical distributions using a discrete set of hypotheses (particles)."
            flag: that one Gaussian cannot hold several places at once is inferred from this contrast
      - id: filter-ukf
        name: Unscented Kalman filter
        plain: The unscented Kalman filter is a nonlinear Gaussian filtering method in the state-estimation family.
        sources:
          - work: timothy-d-barfoot-state-estimation-for-robotics
            url: https://asrl.utias.utoronto.ca/~tdb/bib/barfoot_ser24.pdf
            page: Sec. 6.3.1
            quote: "The result is the sigmapoint Kalman filter"
            flag: author PDF
      - id: filter-particle
        name: Particle filter
        plain: A particle filter represents a belief with weighted samples. Choose it to find a robot in a known map when its starting place is unknown, because the samples can cover many places at once.
        sources:
          - work: timothy-d-barfoot-state-estimation-for-robotics
            url: https://asrl.utias.utoronto.ca/~tdb/bib/barfoot_ser24.pdf
            page: Ch. 6, particle filter
            quote: "The particle filter is one of the only practical techniques able to handle non-Gaussian noise"
            flag: open PDF
          - work: steve-macenski-et-al-from-the-desks-of-ros
            page: p. 19
            quote: "If an initial pose is not set, a particle filter may initialize the particle cloud by uniformly distributing it throughout the space."
      - id: filter-factor-graph
        name: Factor graph smoother
        plain: Represents states and measurements as factors and optimizes a window or history together; this is common in SLAM back ends. Choose it when past poses must be corrected too, or when accuracy is worth more computing. In one ROS 2 test over about 541 m, a smoother with a half-second window ended 2.81 m from the reference position and a Kalman filter 4.25 m. The smoother used about 3.7 times the processor time.
        sources:
          - work: timothy-d-barfoot-state-estimation-for-robotics
            url: https://asrl.utias.utoronto.ca/~tdb/bib/barfoot_ser24.pdf
            page: Chs. 8–9
            quote: "The fixed-interval smoother is usually presented in a recursive formulation."
            flag: author PDF
          - work: cesar-cadena-et-al-past-present-and-future-of
            page: Survey of SLAM back ends
            quote: "The variables correspond to nodes in the factor graph. The terms p ( z k |X k ) and the prior p ( X ) are called factors, and they encode probabilistic constraints over a subset of nodes."
            flag: open PDF
          - work: steve-macenski-et-al-from-the-desks-of-ros
            page: p. 18
            quote: "At the end of the path, the fuse estimate was 1.44 meters closer to the ground truth position than the r l estimate"
            flag: the past-poses rule is inferred
          - work: steve-macenski-et-al-from-the-desks-of-ros
            page: p. 18
            quote: "The CPU usage for fuse was approximately 3.7x that of r l"
          - work: steve-macenski-et-al-from-the-desks-of-ros
            page: p. 19, Table V
            quote: "robot localization 30 542.16 4.25 0.78 1.38 ± 1.17 fuse 20 542.46 2.81 0.52 5.19 ± 1.37"
            flag: columns are update rate, distance in metres, final error in metres, error in percent and processor use; fuse is the smoother and robot localization the Kalman filter
          - work: steve-macenski-et-al-from-the-desks-of-ros
            page: p. 18
            quote: "The fixed lag smoothing window in fuse was set to 0.5 seconds"
sources:
  - work: timothy-d-barfoot-state-estimation-for-robotics
    url: https://asrl.utias.utoronto.ca/~tdb/bib/barfoot_ser24.pdf
    page: Chs. 6–8
    quote: "The Bayes filter seeks to come up with an entire PDF to represent the likelihood of the state"
    flag: author PDF
---
