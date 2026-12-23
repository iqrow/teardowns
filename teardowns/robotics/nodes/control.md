---
term: Control
aka: [feedback control]
kind: process
plain: A controller reads a target and measured robot state, computes a correction, and updates actuator commands.
does: Feedback makes the robot follow a motion or force objective while reducing disturbance and model error.
ask: Is the loop stable, how quickly does it respond, and how large is the tracking error?
cues:
  - Target and measured robot state
  - Motion or force objective followed
range: A representative robot controller evaluates its law about 1,000 times per second; exact rates depend on the drive and robot.
children: [control-loop, robot-dynamics, interaction-control, model-predictive-control, balance]
at: [0.62, 0.82, 0.05]
variants:
  - label: Control law
    items:
      - id: law-independent
        name: Independent joint control
        plain: Each joint has its own controller and ignores the others. Choose it for gantry robots, and for highly geared arms when gravity is small or cancelled. It may not perform well enough when gravity is strong and coupled between joints.
        sources:
          - work: kevin-m-lynch-and-frank-c-park-modern-robotics
            url: https://hades.mech.northwestern.edu/images/7/7f/MR.pdf
            page: "Ch. 11 §11.4.2.1"
            quote: "Decentralized control is appropriate when the dynamics are decoupled, at least approximately."
            flag: author preprint
          - work: kevin-m-lynch-and-frank-c-park-modern-robotics
            url: https://hades.mech.northwestern.edu/images/7/7f/MR.pdf
            page: "Ch. 11 §11.4.2.1"
            quote: "Approximate decoupling is also achieved in highly geared robots in the absence of gravity."
            flag: author preprint
          - work: kevin-m-lynch-and-frank-c-park-modern-robotics
            url: https://hades.mech.northwestern.edu/images/7/7f/MR.pdf
            page: Ch. 11 §11.4.2.2
            quote: "When gravity forces and torques are significant and coupled, or when the mass matrix M(θ) is not well approximated by a diagonal matrix, decentralized control may not yield acceptable performance."
            flag: author preprint
      - id: law-computed-torque
        name: Computed torque
        plain: A dynamics model works out the torque that all the joints need together, and feedback removes the remaining error. Choose it when gravity or coupling between joints is large. It needs a dynamics model of the robot.
        sources:
          - work: kevin-m-lynch-and-frank-c-park-modern-robotics
            url: https://hades.mech.northwestern.edu/images/7/7f/MR.pdf
            page: "Ch. 11 §11.4.2.2"
            quote: "When gravity forces and torques are significant and coupled, or when the mass matrix M(θ) is not well approximated by a diagonal matrix, decentralized control may not yield acceptable performance."
            flag: author preprint
      - id: law-whole-body
        name: Whole-body control
        plain: It solves for every joint at once, including the forces at the feet or hands that touch something. Choose it for a legged robot that has to track body motion quickly while in contact. It plans only one time step, so it cannot prepare for what comes later.
        sources:
          - work: donghyun-kim-et-al-highly-dynamic-quadruped
            page: p. 1
            quote: "WBC provides a solution to the MPC’s limitation by running a high-frequency feedback loop while still accounting for full-body dynamics with contact. On the other hand, the prediction horizon of MPC compliments the WBC perfectly to fill in the WBC’s limitation that it cannot consider more than a single time step ahead."
      - id: law-mpc
        name: Model predictive control
        plain: It plans ahead with a model of the robot, does the first step, then plans again. Choose it when the robot must prepare for a contact that is still to come, as in a run. On the MIT Mini-Cheetah it plans foot forces with a simple model 40 times a second. That rate and that model limit its position control, so a faster controller runs beneath it.
        sources:
          - work: donghyun-kim-et-al-highly-dynamic-quadruped
            page: Abstract
            quote: "MPC finds an optimal reaction force profile over a longer time horizon with a simple model"
          - work: donghyun-kim-et-al-highly-dynamic-quadruped
            page: p. 1
            quote: "using MPC with a simple model has a fundamental limitation in position control because of its low update frequency (40 Hz in our implementations) and model simplifications."
sources:
  - work: kevin-m-lynch-and-frank-c-park-modern-robotics
    url: https://hades.mech.northwestern.edu/images/7/7f/MR.pdf
    page: Ch. 11, robot control
    quote: "We can combine the advantages of feedforward control, which commands motion even when there is no error, with the advantages of feedback control, which limits the accumulation of error."
    flag: author preprint
---
