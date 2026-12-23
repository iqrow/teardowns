---
term: Fault detection and recovery
aka: [error handling, watchdog, failsafe, recovery behaviour, health monitoring, fall detector, retry]
kind: process
plain: Fault detection and recovery is ordinary robot software that notices when a part, a reading or a task has gone wrong and makes a first response. It is separate from the emergency stop, which overrides it.
does: It turns a fault into a pause, a retry or a change of plan before it becomes a crash or a fall.
ask: What does the robot notice first, what does it do then, and who takes over if that fails?
cues:
  - Robot freezing or backing away by itself
  - The same step tried again
  - Operator called to take over
trouble: The plan still counts on a part that has already failed.
at: [0, 0.2641, 0.02]
links:
  - {to: task-planning, rel: see also}
  - {to: emergency-stop, rel: see also}
  - {to: link-loss, rel: see also}
  - {to: thermal-limit, rel: see also}
  - {to: logging-and-replay, rel: see also}
variants:
  - label: First response
    items:
      - id: fault-freeze
        name: Freeze
        plain: "The robot stops moving and holds its pose. Its drives may still have power and no safety function is watching the stop, so it is not safe to walk up to. Choose it when the robot can stand still safely and someone can take over. It is wrong for a drone that is flying itself and has no position estimate at all: PX4 makes it descend."
        sources:
          - work: c-g-atkeson-et-al-what-happened-at-the-darpa
            page: p. 5
            quote: "We found that simply stopping what the robot was doing gave the remote operator enough time to successfully intervene"
            flag: the warning about live drives and the unwatched stop is inferred
          - work: px4-safety-failsafe-configuration
            quote: "PX4 instead attempts Return mode (needs a valid global position and home position), falling back to Land mode (needs a local position estimate), and finally to Descend mode (MC) if no position estimate is available at all."
      - id: fault-retry
        name: Wait or clear, then retry
        plain: The robot waits for the obstacle to move, or throws away a doubtful map of obstacles, and tries again. Choose it when the cause may pass or the reading may be wrong. It is wrong for a broken part, because the retry meets the same fault. Retry only while the sensors can still see the way ahead.
        sources:
          - work: nav2-navigation-plugins
            page: Behaviors
            quote: "Wait behavior with configurable time to wait in case of time based obstacle like human traffic or getting more sensor data"
          - work: nav2-navigation-plugins
            page: Behaviors
            quote: "A service to clear the given costmap in case of incorrect perception or robot is stuck"
            flag: the broken-part and working-sensor warnings are inferred
      - id: fault-backoff
        name: Back off
        plain: The robot returns along the path it has already travelled. Choose it when the robot has stopped making progress and the way back is known.
        sources:
          - work: marco-tranzatto-mihir-dharmadhikari-lukas
            quote: "triggers a backtracking of the traversed path, called “Recovery Homing,” in case the robot does not move for a predefined amount of time."
      - id: fault-workaround
        name: Work around it
        plain: The robot carries on with the parts that still work. Choose it when the task has a second way through, such as either hand for a one-handed job. It is wrong when the only plan needs both hands. Never carry on when the failed part is a brake, a guard or a safety sensor.
        sources:
          - work: c-g-atkeson-et-al-what-happened-at-the-darpa
            page: p. 3
            quote: "The Atlas robots also needed to be able to do any one-handed task with either the left or the right hand."
          - work: c-g-atkeson-et-al-what-happened-at-the-darpa
            page: p. 3
            quote: "Two handed drill task strategies turned out to be a big mistake, even though they were more robust than one handed strategies when both arms were working."
            flag: the rule about brakes, guards and safety sensors is inferred
      - id: fault-handover
        name: Hand over to a person
        plain: The robot asks an operator to set a new goal or take control. Choose it when the robot cannot settle the cause by itself. It is wrong as the only response when the link can drop, because the call for help never arrives.
        sources:
          - work: jenay-m-beer-et-al-toward-a-framework-for-levels
            quote: "If the robot encounters difficulty, it can prompt the human for assistance in setting new goals/plans."
          - work: drc-teams-what-happened-at-the-darpa-robotics
            page: WPI-CMU (Atlas) self-report
            quote: "Cause: Total comms loss How avoided/fixed: Robot takes more autonomy when it knows comms are down."
            flag: team self-report
sources:
  - work: c-g-atkeson-et-al-what-happened-at-the-darpa
    page: p. 3
    quote: "We should have done a better job developing behaviors that worked when unreliable components actually turned out to be not working"
  - work: drc-teams-what-happened-at-the-darpa-robotics
    page: WPI-CMU (Atlas) self-report
    quote: "Fall detector froze system. Forearm failure should have been detected and froze system earlier."
    flag: team self-report
  - work: idec-group-safety-standard-iec-60204-1-2016
    page: Emergency stop, 9.2.3.4.2
    quote: "An emergency stop function shall override all other functions and operations in all modes."
unverified: None of these responses is a safety function. A safety function is designed, built and validated separately, to the performance level that the risk assessment requires.
deeper: The next level would hold heartbeat checks, plausibility limits, fault trees, retry limits, degraded modes and recovery tests.
---
