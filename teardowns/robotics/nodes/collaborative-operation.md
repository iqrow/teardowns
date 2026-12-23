---
term: Collaborative operation
aka: [cobot safety]
kind: concept
plain: Collaborative operation is a deliberately designed state in which a robot and a person can work in a shared workspace.
does: Sets which monitored stop, guiding, separation, or force-limiting functions the application needs.
ask: Which collaborative mode and contact assumptions did the application risk assessment justify?
children: [contact-force-limit]
at: [0.62, 0.37, 0.12]
links:
  - {to: interaction-control, rel: see also}
  - {to: safeguarding, rel: see also}
variants:
  - label: Collaborative mode
    items:
      - id: collab-sms
        name: Safety-rated monitored stop
        plain: The robot holds still while a person is in the shared area, and its drives can stay powered. The 2025 edition of ISO 10218 uses the term monitored standstill. Choose it when people only visit, for example to load a part by hand. It is wrong when robot and person need to move at the same time.
        why: It counts here because the collaborative function is a safety-rated monitored stop; the shared workspace is not the defining feature.
        sources:
          - work: fanuc-collaborative-robot-options-safety
            page: Collaborative robot operations
            quote: "there are four different types of collaborative robot operation: Safety rated monitored stop Hand guiding Speed and separation monitoring Power and force limiting by inherent design."
          - work: fanuc-collaborative-robot-options-safety
            page: Collaborative robot operations
            quote: "does not allow robot motion when an operator is within the “collaborative workspace,” but the drives of the robot can maintain power."
          - work: fanuc-collaborative-robot-options-safety
            page: Collaborative robot operations
            quote: "A common use of the safety rated monitored stop operation is a manual loading station."
          - work: daniel-hartmann-et-al-evolution-of-safety
            page: p. 9
            quote: "Introduces Section 3.1.8, e.g., monitored standstill (3.1.8.4)"
            flag: that the new term replaces the old one is inferred from the paper's side-by-side table
      - id: collab-hand
        name: Hand guiding
        plain: Near a person, the robot moves only while that person guides it with a hand-operated device and holds its enabling switch. It can run by itself when nobody is there. Choose it for lifting help, or for teaching a path. It is wrong for work the robot should do alone while the person is there.
        why: It counts here because the collaborative function lets a person hand-guide the robot; the shared workspace is not the defining feature.
        sources:
          - work: fanuc-collaborative-robot-options-safety
            page: Collaborative robot operations
            quote: "there are four different types of collaborative robot operation: Safety rated monitored stop Hand guiding Speed and separation monitoring Power and force limiting by inherent design."
          - work: fanuc-collaborative-robot-options-safety
            page: Collaborative robot operations
            quote: "allows robot motion through the direct input of an operator from a hand-operated device."
          - work: fanuc-collaborative-robot-options-safety
            page: Collaborative robot operations
            quote: "Hand guiding creates an easier way to jog a robot or teach a process."
          - work: fanuc-collaborative-robot-options-safety
            page: Collaborative robot operations
            quote: "As an operator enters the collaborative workspace, the robot will stay in a safety rated monitored stop until the operator actuates the hand-guiding device through an enabling switch."
          - work: fanuc-collaborative-robot-options-safety
            page: Collaborative robot operations
            quote: "but can also operate autonomously when no operators are around."
      - id: collab-ssm
        name: Speed and separation monitoring
        plain: Robot and person can both move while they stay far enough apart, usually watched by a safety laser scanner. The distance is calculated from both speeds and the response time. Choose it when people pass by but seldom come close. It is wrong when they come close often, because the robot keeps stopping.
        why: It counts here because the function monitors speed and separation; the shared workspace is not the defining feature.
        sources:
          - work: fanuc-collaborative-robot-options-safety
            page: Collaborative robot operations
            quote: "there are four different types of collaborative robot operation: Safety rated monitored stop Hand guiding Speed and separation monitoring Power and force limiting by inherent design."
          - work: fanuc-collaborative-robot-options-safety
            page: Collaborative robot operations
            quote: "both the robot and operator can move concurrently in the collaborative workspace as long as the operator maintains the pre-determined protective separation distance from the robot."
          - work: fanuc-collaborative-robot-options-safety
            page: Collaborative robot operations
            quote: "The more frequently operators breach the separation distance, the more often the robot will be held at a zero speed."
          - work: fanuc-collaborative-robot-options-safety
            page: Collaborative robot operations
            quote: "A safety rated laser area scanner typically monitors this type of collaborative application."
          - work: fanuc-collaborative-robot-options-safety
            page: Collaborative robot operations
            quote: "The separation distance is determined through a calculation based off the speed of the robot, speed of the operator, and the response time of the system"
      - id: collab-pfl
        name: Power and force limiting
        plain: The robot is built to sense contact with a person, and its design or controls limit its power and force. Choose it when a person often works in the same space as the robot. It needs the most thorough risk assessment, and it is slower than a fenced robot.
        why: It counts here because the function limits power and force; the shared workspace is not the defining feature.
        sources:
          - work: fanuc-collaborative-robot-options-safety
            page: Collaborative robot operations
            quote: "there are four different types of collaborative robot operation: Safety rated monitored stop Hand guiding Speed and separation monitoring Power and force limiting by inherent design."
          - work: fanuc-collaborative-robot-options-safety
            page: Collaborative robot operations
            quote: "is ideal for applications that require an operator to frequently be in the same workspace as the robot. It requires the most extensive risk assessment since the robot is able to continue with its task as an operator stays within reach of the robot. The maximum speed of the robot will also be less than a traditional robot."
          - work: fanuc-collaborative-robot-options-safety
            page: Collaborative robot operations
            quote: "requires a special robot designed to have power or force feedback built in, allowing it to detect contact with a person."
sources:
  - work: fanuc-collaborative-robot-options-safety
    page: Collaborative robot operations
    quote: "there are four different types of collaborative robot operation"
unverified: No opened source here says how a sharp tool or workpiece changes the choice. A force-limited arm that carries one still needs its own assessment.
---
