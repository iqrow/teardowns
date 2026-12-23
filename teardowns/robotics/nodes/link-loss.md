---
term: Remote link and link loss
aka: [communication failure, comms dropout, lost signal, radio link, data link loss, wireless connection, tether, communication cable]
kind: process
plain: The remote link carries commands and pictures between the robot and its operators, by radio or by cable. It can fail at any time, so the robot needs a rule for what it does alone.
does: It sets what happens between losing the operator and getting the operator back.
ask: What does the robot do in the first seconds without its operator, and what does it do if nobody comes back?
cues:
  - Robot standing still in the middle of a task
  - Connection warning at the operator station
  - Robot turning back along its own path
range: At the DARPA Robotics Challenge Finals in 2015, team WPI-CMU recorded 6:45 of standing still where 0:45 was expected, after a total loss of communication.
trouble: The robot waits for a command that cannot arrive. A cable can snag too. That stranded the robot Quince inside a Fukushima Daiichi reactor building in October 2011.
at: [0.45, 0.05, 0.5]
links:
  - {to: operator-control, rel: see also}
  - {to: fault-recovery, rel: see also}
variants:
  - label: Response to a lost link
    items:
      - id: link-hold
        name: Hold
        plain: The robot stops and holds a stable state. Choose it for the first moments of most dropouts, if the robot can hold still safely. It is wrong as the only rule, because a link that stays down leaves the robot waiting.
        sources:
          - work: px4-safety-failsafe-configuration
            page: Failsafe Actions
            quote: "When a failsafe is triggered, the default behavior (for most failsafes) is to enter Hold for COM_FAIL_ACT_T seconds before performing an associated failsafe action. This gives the user time to notice what is happening and override the failsafe if needed."
          - work: drc-teams-what-happened-at-the-darpa-robotics
            page: WPI-CMU (Atlas) self-report
            quote: "Day 2: 6:45 standing still before stairs. Should have been 0:45."
            flag: team self-report; its video is marked as still to be found
      - id: link-backtrack
        name: Retrace the path
        plain: The robot goes back the way it came until the link returns. Choose it when the robot has driven out of range and no one has told it to keep going. It works only if the robot has stored its path and can find its place on it without help.
        sources:
          - work: marco-tranzatto-mihir-dharmadhikari-lukas
            quote: "If the connection is lost (based on a threshold on consecutive, failed pings), it commands the robot to backtrack its path until the connection is reestablished."
            flag: the need for a stored path and a position is inferred
      - id: link-continue
        name: Carry on for a set time
        plain: The robot keeps working alone and starts home when its time budget runs out. Choose it when the useful work lies beyond radio range. It needs a robot that can finish the step without help.
        sources:
          - work: marco-tranzatto-mihir-dharmadhikari-lukas
            quote: "If the Human Supervisor allocated a time budget for exploration out of communication range, the Homing Timer block checks whether the given budget has elapsed and if so, it triggers the homing functionality of the exploration planner."
          - work: drc-teams-what-happened-at-the-darpa-robotics
            page: WPI-CMU (Atlas) self-report
            quote: "Robot takes more autonomy when it knows comms are down. Robot is more autonomous in general."
            flag: team self-report, written as the fix it wanted
      - id: link-land
        name: Return or land
        plain: A drone flies home, or lands where it is. Choose return when the drone knows its position. Without a usable position it can only land.
        sources:
          - work: ardupilot-gcs-failsafe
            quote: "Enabled Always RTL (Value 1) will switch the copter to RTL Mode. If the GPS position is not usable, the copter will change to Land Mode instead."
sources:
  - work: drc-teams-what-happened-at-the-darpa-robotics
    page: WPI-CMU (Atlas) self-report
    quote: "Day 2: 6:45 standing still before stairs. Should have been 0:45."
    flag: team self-report
  - work: px4-safety-failsafe-configuration
    page: Data Link Loss Failsafe
    quote: "The Data Link Loss failsafe is triggered if the connection to the last MAVLink ground station like QGroundControl is lost."
  - work: nuclear-engineering-international-exploring-inside
    quote: "reactor-building missions require a wired connection because the robot cannot receive wireless signals inside."
  - work: nuclear-engineering-international-exploring-inside
    quote: "has been stranded on the third floor of the unit 2 reactor building after its communications cable snagged while conducting a survey in October 2011."
deeper: The next level would hold radio range and bandwidth, cable handling, relay nodes, heartbeat messages, timeouts, message priority and what to log while disconnected.
---
