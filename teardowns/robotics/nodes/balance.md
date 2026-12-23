---
term: Balance
aka: [staying upright, stability, falling over, fall prevention, push recovery, ZMP, capture point]
kind: process
plain: A legged robot balances by shifting where the ground pushes on its feet. When that is not enough it swings its body or takes a step.
does: It keeps a robot with a small base of support from falling while it walks, reaches or is pushed.
ask: Can the robot stop without taking a step, and how early does the measure warn of a fall?
cues:
  - Feet and the area between them
  - Body or arms swinging after a push
  - A quick extra step
trouble: A warning based on the centre of mass alone comes too late. A warning based on raw centre of pressure raises many false alarms.
at: [0.5, 0, 0.02]
links:
  - {to: drive-base, rel: see also}
  - {to: robot-dynamics, rel: see also}
  - {to: model-predictive-control, rel: see also}
  - {to: fault-recovery, rel: see also}
variants:
  - label: Balance measure
    items:
      - id: bal-com
        name: Centre of mass over the feet
        plain: This checks that the centre of mass lies above the area between the feet. Choose it for a robot that stands still or moves very slowly. It is wrong once the body has speed, because it leaves speed out and so warns too late.
        sources:
          - work: c-g-atkeson-et-al-what-happened-at-the-darpa
            page: p. 6
            quote: "usually provide a fall warning too late, because the CoM velocity is not included."
            flag: the slow-motion rule is inferred from the missing velocity
      - id: bal-cop
        name: Centre of pressure (ZMP)
        plain: This is the point where the ground force acts. It always lies inside the area the feet enclose, which includes the gap between two planted feet. Its place sets how the centre of mass speeds up. Choose it to plan and track walking on flat ground. On its own it is a poor fall alarm, because it is noisy.
        sources:
          - work: russ-tedrake-underactuated-robotics
            url: https://underactuated.mit.edu/humanoids.html
            page: Ch. 5
            quote: "So the location of the center of pressure completely determines the acceleration of the center of mass, and vice versa!"
            flag: open online notes; holds when the centre of mass stays at one height and the body does not spin up
          - work: c-g-atkeson-et-al-what-happened-at-the-darpa
            page: p. 6
            quote: "The center of pressure (CoP) is noisy and gives too many false alarms."
      - id: bal-capture
        name: Capture point
        plain: This adds speed to position and marks where the robot must put its support to come to rest. Choose it to decide whether a push needs a step. The plain version leaves out outside forces, so a robot pressed against something needs a corrected one.
        sources:
          - work: milad-shafiee-ashtiani-et-al-push-recovery-of-a
            page: p. 3
            quote: "Using the concept of CP we can determine when and where to take a step to recover from a push"
          - work: c-g-atkeson-et-al-what-happened-at-the-darpa
            page: p. 6
            quote: "The capture point (CP) does not include information about external forces."
          - work: c-g-atkeson-et-al-what-happened-at-the-darpa
            page: p. 5
            quote: "We developed an automatic balance error detector based on estimating forces between the robot and the world represented as a “corrected” capture point, which saved us from several falls both in practices and in the DRC"
  - label: Response to a push
    items:
      - id: push-ankle
        name: Ankle
        plain: The ankles push on the ground to move the centre of pressure. Choose it for a small push, while the capture point is still under the feet. Too much ankle torque tips the foot onto its edge.
        sources:
          - work: milad-shafiee-ashtiani-et-al-push-recovery-of-a
            page: p. 3
            quote: "When the CP is located within the support polygon, it can be controlled by the CoP"
          - work: milad-shafiee-ashtiani-et-al-push-recovery-of-a
            page: p. 3
            quote: "if the ankle torque becomes large, the CoP locates on the edge of the support polygon and the foot starts to rotate."
      - id: push-hip
        name: Hip
        plain: The hips swing the upper body to add angular momentum. Choose it when the ankles are not enough and there is no room to step.
        sources:
          - work: christopher-mcgreavy-et-al-unified-push-recovery
            page: p. 1
            quote: "Hip Strategy applies torque at the hip joint to induce angular momentum around the CoM."
          - work: milad-shafiee-ashtiani-et-al-push-recovery-of-a
            page: p. 3
            quote: "However, several situations might occur where stepping is not possible. In this situation the balance recovery by Hip-Ankle strategy is necessary"
      - id: push-step
        name: Step
        plain: The robot puts a foot down in a new place, which changes its area of support. Choose it for a large push. It is no help where there is no safe place for the foot.
        sources:
          - work: milad-shafiee-ashtiani-et-al-push-recovery-of-a
            page: p. 3
            quote: "With increasing the disturbance the useful strategy will be stepping"
          - work: christopher-mcgreavy-et-al-unified-push-recovery
            page: p. 1
            quote: "Step Strategy modulates the Support Polygon (SP) halting the CoM. Its effectiveness especially during large distur-bances has been shown both in humans [6] and robots [2]."
          - work: milad-shafiee-ashtiani-et-al-push-recovery-of-a
            page: p. 3
            quote: "However, several situations might occur where stepping is not possible."
sources:
  - work: c-g-atkeson-et-al-what-happened-at-the-darpa
    page: p. 7
    quote: "Compared to wheeled and quadruped robots, bipedal humanoids usually have higher centers of mass and a smaller support region, which results in a smaller stability margin and a higher risk of hardware damage when falling."
  - work: russ-tedrake-underactuated-robotics
    url: https://underactuated.mit.edu/humanoids.html
    page: Ch. 5
    quote: "the CoP must live inside the convex hull of the ground contact points"
    flag: open online notes
deeper: The next level would hold footstep planning, gait timing, swing-leg motion, contact detection, fall handling and getting up again.
---
