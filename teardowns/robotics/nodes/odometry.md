---
term: Odometry
aka: [dead reckoning]
kind: process
plain: Odometry estimates incremental motion by accumulating wheel, image, inertial, or scan-matching measurements.
does: Provides smooth, high-rate motion between absolute fixes.
ask: How quickly does each odometry source drift on this floor, scene, or route?
cues:
  - Wheel, image, inertial or scan-matching measurements
  - Incremental path between absolute fixes
  - Drift along a floor, scene or route
children: [drift]
at: [-0.3182, -0.1909, 0.02]
links:
  - {to: encoder, rel: made from}
  - {to: imu, rel: made from}
variants:
  - label: Odometry
    items:
      - id: odom-wheel
        name: Wheel
        plain: Integrates encoder increments with the wheel geometry; slip and calibration error create drift. Choose it as the cheap first source on wheels that grip. On its own it drifts quickly. One survey calls it unusable after a few metres. With an IMU added, one ROS 2 test ended 4.25 m out after about 541 m.
        sources:
          - work: timothy-d-barfoot-state-estimation-for-robotics
            url: https://asrl.utias.utoronto.ca/~tdb/bib/barfoot_ser24.pdf
            page: Ch. 3
            quote: "Measurements of this type can arise from a lower-level dead-reckoning method such as wheel odometry, visual odometry, or inertial sensing."
            flag: author PDF
          - work: cesar-cadena-et-al-past-present-and-future-of
            page: "§I"
            quote: "The pose estimate obtained from wheel odometry quickly drifts, making the estimate unusable after few meters"
          - work: steve-macenski-et-al-from-the-desks-of-ros
            page: p. 19, Table V
            quote: "robot localization 30 542.16 4.25 0.78 1.38 ± 1.17 fuse 20 542.46 2.81 0.52 5.19 ± 1.37"
            flag: columns are update rate, distance in metres, final error in metres, error in percent and processor use; robot localization is the Kalman filter fed with wheel and IMU data
      - id: odom-visual
        name: Visual
        plain: Tracks image motion or features across frames to estimate camera motion. Choose it where there is light and texture. It weakens in the dark beyond its own lights, in smoke or dust, and in front of blank walls.
        sources:
          - work: timothy-d-barfoot-state-estimation-for-robotics
            url: https://asrl.utias.utoronto.ca/~tdb/bib/barfoot_ser24.pdf
            page: Ch. 3
            quote: "Measurements of this type can arise from a lower-level dead-reckoning method such as wheel odometry, visual odometry, or inertial sensing."
            flag: author PDF
          - work: marco-tranzatto-mihir-dharmadhikari-lukas
            quote: "it only illuminated the nearby structure and effectively missed regions further away. Such areas posed a challenge for visual odometry estimation"
          - work: marco-tranzatto-mihir-dharmadhikari-lukas
            quote: "b) visual obscurants (e.g., smoke and dust), c) lack of visual texture"
          - work: marco-tranzatto-mihir-dharmadhikari-lukas
            quote: "The artificial smoke introduced many incorrect feature detections for visual tracking and led to the loss of good visual landmarks in the scene."
      - id: odom-vio
        name: Visual-inertial
        plain: Combines camera motion with inertial measurements so each sensor constrains the other's weaknesses.
        sources:
          - work: timothy-d-barfoot-state-estimation-for-robotics
            url: https://asrl.utias.utoronto.ca/~tdb/bib/barfoot_ser24.pdf
            page: Chs. 6–8
            quote: "An inertial measurement unit has three linear accelerometers and three rate gyros that measure quantities in the sensor frame."
            flag: author PDF
      - id: odom-lidar
        name: Lidar
        plain: Registers consecutive lidar scans to estimate their relative transform. Choose it where cameras fail for lack of texture. It weakens in a long smooth corridor, where each scan looks like the last. Smoke can also give it false readings.
        sources:
          - work: point-cloud-library-the-pcl-registration-api
            page: Registration API
            quote: "Estimate a (rigid) transformation between camera poses (motion estimate) and minimize error metric."
          - work: marco-tranzatto-mihir-dharmadhikari-lukas
            quote: "LiDAR data are not affected by lack of visual texture which challenges visible-light cameras but it can be challenged in conditions of geometric similarity"
          - work: marco-tranzatto-mihir-dharmadhikari-lukas
            quote: "the artificial smoke might lead to incorrect measurements for the LiDAR sensors"
sources:
  - work: timothy-d-barfoot-state-estimation-for-robotics
    url: https://asrl.utias.utoronto.ca/~tdb/bib/barfoot_ser24.pdf
    page: Chs. 3 and 6
    quote: "Measurements of this type can arise from a lower-level dead-reckoning method such as wheel odometry, visual odometry, or inertial sensing."
    flag: author PDF
  - work: point-cloud-library-the-pcl-registration-api
    page: Registration API
    quote: "The last step is to actually compute the transformation."
---
