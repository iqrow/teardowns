---
term: Operator control
aka: [teleoperation, remote control, supervisory control, human in the loop, shared autonomy]
kind: process
plain: Operator control settles how much of each action a person commands and how much the robot works out for itself. The level can change from one step of a task to the next.
does: It brings human judgement to a step the robot cannot finish alone, and it costs operator attention and a working link.
ask: Which level does this step need, and how quickly can the operator change it?
cues:
  - Operator station showing the robot's camera view
  - Target marked on an image or point cloud
  - Small position offsets sent by hand
trouble: Operator errors cause falls, resets, long delays and failed tasks. All of the top six teams at the DARPA Robotics Challenge Finals had major ones. An operator who only watches can stop paying attention and then react wrongly to an alarm.
at: [0.5409, 0.1909, 0.02]
links:
  - {to: link-loss, rel: see also}
  - {to: task-planning, rel: see also}
  - {to: demonstrations, rel: see also}
variants:
  - label: Level of control
    items:
      - id: op-direct
        name: Direct teleoperation
        plain: The person steers the robot's motion all the time. Choose it for a step where the person perceives the scene better than the robot does. It is slow over a long delay, because operators move, wait and then correct.
        sources:
          - work: jenay-m-beer-et-al-toward-a-framework-for-levels
            quote: "Constant interaction is required at the teleoperation level, where a person is remotely controlling the robot."
          - work: drc-teams-what-happened-at-the-darpa-robotics
            page: WPI-CMU (Atlas) self-report
            quote: "Alignment with the egress platform was done manually because human perception was much better than our robot perception for things below the robot"
            flag: team self-report
          - work: parinaz-farajiparvar-et-al-a-brief-survey-of
            quote: "the move and wait strategy works; however, it takes a longer time and has smoothness implications."
      - id: op-nudge
        name: Nudge
        plain: The robot plans the motion and the person shifts its target by a small fixed step, usually 1 cm on the WPI-CMU Atlas. Choose it when the automatic aim is close and only needs a small correction.
        sources:
          - work: drc-teams-what-happened-at-the-darpa-robotics
            page: WPI-CMU (Atlas) self-report
            quote: "could be and was typically \"nudged\" by the operator (command Cartesian position/orientation fixed displacement, usually 1cm position offset)."
            flag: team self-report; when to choose it is inferred from this use
      - id: op-target
        name: Mark the target
        plain: The person marks an object or region in an image or point cloud, and the robot plans and makes the move. Choose it when delay spoils direct steering and the robot can carry out a short command by itself. It is wrong for a robot that cannot do that.
        sources:
          - work: c-g-atkeson-et-al-what-happened-at-the-darpa
            page: p. 7
            quote: "Operators designated targets by indicating regions of interest in images and point clouds"
          - work: kimberly-hambuchen-et-al-towards-supervising
            page: p. 2
            quote: "supervisory control, attempts to circumvent the time delay problem by breaking the direct link between the teleoperator and the remote robot. Commands flowing from the supervisor are primarily symbolic. This form of control requires autonomous capabilities on the remote robot to execute the symbolic commands."
      - id: op-goal
        name: Goal only
        plain: The person sets a goal and the robot does the rest. While the link holds, the person watches and can override it. Beyond the link, the robot works alone within a limit set beforehand, such as a time budget. Choose it when the robot has to work where the link does not reach. It is risky when the person has nothing to do but watch, because attention drifts.
        sources:
          - work: jenay-m-beer-et-al-toward-a-framework-for-levels
            quote: "Robot performs all aspects of task, but the human continuously monitors the robot. The human has over-ride capability and may set a new goal/plan."
          - work: marco-tranzatto-mihir-dharmadhikari-lukas
            quote: "If the Human Supervisor allocated a time budget for exploration out of communication range, the Homing Timer block checks whether the given budget has elapsed"
          - work: drc-teams-what-happened-at-the-darpa-robotics
            quote: "Another issue is operator vigilance, in which operators stop paying attention to the robot and what it is doing"
            flag: opinion of one organiser of the self-reports
sources:
  - work: c-g-atkeson-et-al-what-happened-at-the-darpa
    page: p. 2
    quote: "Across teams, robot operators wanted to be able to control the robot at many levels, and rapidly and conveniently switch between them"
  - work: c-g-atkeson-et-al-what-happened-at-the-darpa
    page: p. 2
    quote: "The top six teams all had major operator errors leading to a fall, a reset or large delay, or a task failure"
deeper: The next level would hold operator displays, input devices, force feedback, delay prediction and operator training.
---
