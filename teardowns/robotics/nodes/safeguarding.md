---
term: Safeguards and cell access
aka: [guarding, safety fence, interlock, light curtain, lockout, key exchange, robot cage]
kind: part
plain: Safeguards keep people out of reach of a hazard or stop the machine when someone comes in. People still have to go in, to clear a jam or to recover the robot, so the way in is part of the design. Nobody should be able to get shut inside without a way to call for help. One company's robot rules say a gate that a whole person can pass through must unlock easily from the inside, with or without power.
does: It separates people from a moving robot and controls how the robot starts again after someone has been inside. Closing the gate must not restart the robot by itself.
ask: While a person is inside the cell, what stops somebody else from starting the robot?
cues:
  - Fence, gate and lock around the robot
  - Key kept by the person who goes in
  - Light beams across an opening
trouble: The gate is closed and the robot is started again with a person still inside.
at: [0.62, 0.15, 0.15]
links:
  - {to: risk-assessment, rel: see also}
  - {to: performance-level, rel: see also}
  - {to: emergency-stop, rel: see also}
  - {to: collaborative-operation, rel: see also}
  - {to: fault-recovery, rel: see also}
variants:
  - label: Way in
    items:
      - id: access-lockoff
        name: Isolate and lock off
        plain: The main power is cut and the isolator is locked in the off position. Every other energy source is cut too, and any stored energy is made safe, such as compressed air, springs and a raised arm. Choose it for maintenance, and for any entry that does not need the machine powered. Cutting the control circuit is not normally enough.
        sources:
          - work: hse-hierarchy-of-risk-reduction-measures
            page: Safe isolation procedure
            quote: "Safe electrical isolation is the most reliable way of preventing an unexpected start-up, provided that there are suitable means to ensure accidental reconnection is prevented"
            flag: written for rubber-industry machinery, applied here to a robot cell
          - work: hse-hierarchy-of-risk-reduction-measures
            page: Safe isolation procedure
            quote: "Safe electrical isolation normally refers to 'high power' isolation rather than power to the control circuit, unless this has been justified as being an acceptable option in the risk assessment."
            flag: written for rubber-industry machinery
          - work: hse-work-on-electrical-equipment-machinery
            page: Planning
            quote: "This includes the isolation and release of all sources of energy (electrical, mechanical, hydraulic, pneumatic etc)."
            flag: the spring and raised-arm examples are inferred
          - work: supply-of-machinery-safety-regulations-2008
            page: Annex I, 1.6.3 Isolation of energy sources
            quote: "They must be capable of being locked if reconnection could endanger persons."
          - work: supply-of-machinery-safety-regulations-2008
            page: Annex I, 1.6.3 Isolation of energy sources
            quote: "After the energy is cut off, it must be possible to dissipate normally any energy remaining or stored in the circuits of the machinery without risk to persons."
      - id: access-key
        name: Key exchange
        plain: A key from the control panel opens the gate and stays trapped there. That frees a second key, which the person carries inside. The machine cannot restart until the second key is back and the panel key is released. Choose it when a person goes right inside, because that person controls the restart. For maintenance the isolator is still locked off.
        sources:
          - work: hse-hierarchy-of-risk-reduction-measures
            page: Key exchange interlocked on perimeter fencing
            quote: "The control panel key, which is required to restart machine operation, is then trapped in the mechanism until the gate key is returned. The operative in the danger area is therefore in control of the risk at all times."
            flag: written for rubber-industry machinery, applied here to a robot cell
          - work: hse-hierarchy-of-risk-reduction-measures
            page: Key exchange interlocked on perimeter fencing
            quote: "When maintenance work is undertaken the machine isolator should be locked off"
            flag: written for rubber-industry machinery
          - work: hse-hierarchy-of-risk-reduction-measures
            page: Key exchange interlocked on perimeter fencing
            quote: "The gate can only be opened by a key taken from the control panel of the operator's cabin, allowing removal of a second key from the gate."
            flag: written for rubber-industry machinery
      - id: access-guard-lock
        name: Locked gate (guard locking)
        plain: The gate stays locked until the danger has stopped. Choose it when a person could reach the hazard before the machine stops. It does not stop a restart if somebody closes the gate with a person inside, so lock off the isolator before going in.
        sources:
          - work: hse-hierarchy-of-risk-reduction-measures
            page: Interlocked gate with guard locking on perimeter fencing
            quote: "This has the advantage of ensuring that plant comes to a controlled stop under operator control before the gate is opened. However, the gate could be inadvertently closed allowing machinery to be started whilst someone is still in the danger area, so this operative is not in control of the risk."
            flag: written for rubber-industry machinery, applied here to a robot cell
          - work: supply-of-machinery-safety-regulations-2008
            page: Annex I, 1.4.2.2 Interlocking movable guards
            quote: "Where it is possible for an operator to reach the danger zone before the risk due to the hazardous machinery functions has ceased, movable guards must be associated with a guard locking device in addition to an interlocking device"
          - work: hse-hierarchy-of-risk-reduction-measures
            page: Interlocked gate with guard locking on perimeter fencing
            quote: "The machine isolator should be locked off."
            flag: written for rubber-industry machinery
      - id: access-gate-switch
        name: Simple interlocked gate
        plain: Opening the gate stops the machine. HSE lists it below key exchange and guard locking. Avoid it where a person can be out of sight inside, because a closed gate allows a restart. It is also wrong where a person can reach the hazard before the machine stops. That needs guard locking. Lock off the isolator before going in.
        sources:
          - work: hse-hierarchy-of-risk-reduction-measures
            page: Simple interlocked gate on perimeter fence
            quote: "The operation of the machine is automatically interrupted when someone opens the gate and enters the danger area"
            flag: written for rubber-industry machinery, applied here to a robot cell
          - work: hse-hierarchy-of-risk-reduction-measures
            page: Simple interlocked gate on perimeter fence
            quote: "the gate could be inadvertently closed allowing machinery to be started with someone in the danger area, so this operative is not in control of the risk."
            flag: the out-of-sight rule is inferred from this warning
          - work: supply-of-machinery-safety-regulations-2008
            page: Annex I, 1.4.2.2 Interlocking movable guards
            quote: "Where it is possible for an operator to reach the danger zone before the risk due to the hazardous machinery functions has ceased, movable guards must be associated with a guard locking device in addition to an interlocking device"
          - work: hse-hierarchy-of-risk-reduction-measures
            page: Simple interlocked gate on perimeter fence
            quote: "The machine isolator should be locked off."
            flag: written for rubber-industry machinery
      - id: access-curtain
        name: Light curtain
        plain: Broken light beams stop the machine. It is an option at an opening beside a crushing hazard. It is wrong where the machine cannot stop before a person reaches the hazard, so stopping performance and distance have to be worked out first.
        sources:
          - work: hse-hierarchy-of-risk-reduction-measures
            page: Photoelectric safety systems
            quote: "This may be an option to prevent access to a crushing hazard. However, the stopping performance, safety integrity standards, separation between photoelectric curtain and hazard, integration into machinery control system and the likelihood of spurious tripping etc will need careful consideration."
            flag: written for rubber-industry machinery, applied here to a robot cell; the cannot-stop-in-time rule is inferred from this warning
sources:
  - work: hse-hierarchy-of-risk-reduction-measures
    quote: "The following table gives examples of risk reduction measures, in a descending order of hierarchy."
    flag: written for rubber-industry machinery; names some withdrawn standards
  - work: microsoft-robot-safety-program
    page: Safeguarding requirements
    quote: "Must be capable of being easily unlocked from the inside of the safeguarded space with or without power when the possibility of full body access exists."
    flag: one company's internal programme
  - work: microsoft-robot-safety-program
    page: Safeguarding requirements
    quote: "Ensuring installation of the safeguard will not result in an automatic re-start of operation."
    flag: one company's internal programme
  - work: supply-of-machinery-safety-regulations-2008
    page: Annex I, 1.2.2 Control devices
    quote: "From each control position, the operator must be able to ensure that no-one is in the danger zones, or the control system must be designed and constructed in such a way that starting is prevented while someone is in the danger zone."
    flag: where neither is possible, 1.2.2 requires a warning signal before starting, with time to leave or to prevent the start
  - work: supply-of-machinery-safety-regulations-2008
    page: Annex I, 1.2.3 Starting
    quote: "It must be possible to start machinery only by voluntary actuation of a control device provided for the purpose."
    flag: 1.2.3 applies this to restarts too, but allows an automatic restart in automatic mode where that creates no hazard
  - work: supply-of-machinery-safety-regulations-2008
    page: Annex I, 1.5.14
    quote: "Machinery must be designed, constructed or fitted with a means of preventing a person from being enclosed within it or, if that is impossible, with a means of summoning help."
unverified: No safety distance, stopping time or performance level is given here. Each depends on the cell's risk assessment and the standards that apply to it.
deeper: The next level would hold fixed guards, safety distance, muting, enabling devices, manual reset, escape release and validation of each interlock.
---
