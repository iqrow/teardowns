---
term: Drive base
aka: [wheels, tracks, caterpillar tracks, mobile base, locomotion]
kind: part
plain: A drive base produces the robot's gross motion with wheels, tracks, legs or rotors.
does: It moves the arm and tool to the work area and determines which body motions are direct.
ask: Which body velocities can the base command without a manoeuvre?
cues:
  - Wheels, tracks, legs or rotors under the robot
  - Gross motion toward the work area
at: [0.34, 0.1, 0.04]
links:
  - {to: balance, rel: see also}
variants:
  - label: Drive
    items:
      - id: drive-differential
        name: Differential drive
        plain: Two driven wheels give forward motion and turning, but no instantaneous sideways motion; Stretch 3 uses this base type.
        why: A base with two driven wheels that gives forward motion and turning without instantaneous sideways motion defines it; Stretch 3 is one example.
        sources:
          - work: kevin-m-lynch-and-frank-c-park-modern-robotics
            url: https://hades.mech.northwestern.edu/images/7/7f/MR.pdf
            page: Ch. 13 §13.1
            quote: "Many mobile bases, however, such as cars and differential-drive robots, use more typical wheels, which do not slip sideways."
            flag: author preprint
          - work: hello-robot-stretch-3-mobile-manipulator
            url: https://docs-arch.hello-robot.com/0.3/hardware/hardware_guide_stretch_3/
            page: Base
            quote: "The base is a two wheel differential drive with a passive omniwheel for a caster."
      - id: drive-mecanum
        name: Mecanum / omni wheels
        plain: Mecanum or omni wheels use angled rollers to create planar motion in more directions than a conventional wheel.
        sources:
          - work: kevin-m-lynch-and-frank-c-park-modern-robotics
            url: https://hades.mech.northwestern.edu/images/7/7f/MR.pdf
            page: Ch. 13 §§13.1–13.2
            quote: "Mecanum wheels are similar, except that the spin axes of the circumferential rollers are not in the plane of the wheel."
            flag: author preprint
      - id: drive-ackermann
        name: Ackermann (car-like)
        plain: "Ackermann steering is car-like: steering geometry constrains the instantaneous turn and normally prevents turning in place."
        sources:
          - work: kevin-m-lynch-and-frank-c-park-modern-robotics
            url: https://hades.mech.northwestern.edu/images/7/7f/MR.pdf
            page: Ch. 13 §13.1
            quote: "To prevent slipping of the front wheels, they are steered using Ackermann steering."
            flag: author preprint
      - id: drive-legged
        name: Legs
        plain: Legged bases place feet and shift body balance to cross terrain that wheels may not traverse; Spot is a four-legged example. Choose legs for ground that stops wheels, and compare them with tracks there. On flat floors with little debris, robots that combined legs and wheels did well at the DARPA Robotics Challenge. A two-legged robot usually has a higher centre of mass and smaller support than a wheeled or four-legged one, so a fall is more likely to damage it.
        why: A base that places feet and shifts body balance across terrain wheels may not traverse defines it; Spot is one example.
        sources:
          - work: boston-dynamics-spot
            page: Locomotion and terrain sensing
            quote: "Our agile mobile robot for dynamic sensing and industrial inspection"
          - work: c-g-atkeson-et-al-what-happened-at-the-darpa
            page: p. 3
            quote: "Leg/wheel hybrids were very successful when flat floors and sparse light debris are present."
          - work: c-g-atkeson-et-al-what-happened-at-the-darpa
            page: p. 7
            quote: "Compared to wheeled and quadruped robots, bipedal humanoids usually have higher centers of mass and a smaller support region, which results in a smaller stability margin and a higher risk of hardware damage when falling."
      - id: drive-tracked
        name: Tracks
        plain: A belt runs round the wheels on each side, so the base rests on a long strip of ground. Consider it for rough ground and stairs. Quince, a robot used inside the Fukushima Daiichi reactor buildings, manages both with wide body tracks and four swivelling arms that carry tracks too. Tracks skid when the robot steers, so measuring how far each belt has run gives a poor position.
        sources:
          - work: nuclear-engineering-international-exploring-inside
            quote: "is able to navigate rough terrain and climb stairs with wide caterpillar tracks on its body and four independently-adjustable swivelling ‘legs’, which are also mounted with tracks."
            flag: the choice is inferred from this one robot
          - work: kevin-m-lynch-and-frank-c-park-modern-robotics
            url: https://hades.mech.northwestern.edu/images/7/7f/MR.pdf
            page: Ch. 13
            quote: "We also assume that the robots roll on hard, flat, horizontal ground without skidding (i.e., tanks and skid-steered vehicles are excluded)."
            flag: author preprint; the poor-position warning is inferred
sources:
  - work: kevin-m-lynch-and-frank-c-park-modern-robotics
    url: https://hades.mech.northwestern.edu/images/7/7f/MR.pdf
    page: Ch. 13 §§13.1–13.2
    quote: "Mecanum wheels are similar, except that the spin axes of the circumferential rollers are not in the plane of the wheel."
    flag: author preprint
deeper: "Next level: wheel geometry, nonholonomic constraints, odometry, traction, gait or flight dynamics and safety limits."
---
