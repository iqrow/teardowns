---
term: Motor heat and continuous torque
aka: [overheating, continuous torque, thermal limit, duty cycle, cooling, heat dissipation]
kind: measure
plain: Continuous torque is what a motor can hold without its winding getting too hot. More torque is allowed for a short time, while the winding warms up.
does: It sets how long a joint can push, hold or shake before it has to rest or shuts down.
ask: How hot does each winding get over the whole task, including the time spent holding still?
cues:
  - Winding or housing temperature climbing
  - Drive cutting its current
  - Joint shutting down after a long hold
range: maxon puts the time a winding can take an overload at several seconds for its smallest motors and about one minute for its largest. The exact time depends heavily on the current and on how warm the motor already is.
trouble: A joint shuts itself down in the middle of a task. Forearm motors on the Atlas robot did this at the DARPA Robotics Challenge.
at: [-0.72, 0, 0]
links:
  - {to: electric-motor, rel: see also}
  - {to: motor-driver, rel: see also}
  - {to: gear-ratio, rel: see also}
  - {to: joint-torque-budget, rel: see also}
  - {to: fault-recovery, rel: see also}
sources:
  - work: maxon-key-information
    page: p. 38, Operating range diagram
    quote: "The motor may only be loaded with the maximum continuous current for thermal reasons. However, temporary higher currents (torques) are allowed. As long as the winding temperature is below the critical value, the winding will not be damaged."
    flag: 2009 edition, hosted by a university
  - work: maxon-key-information
    page: p. 38, Operating range diagram
    quote: "The magnitude of the times with overload ranges from several seconds for the smallest motors (6 mm to 13 mm diameter) up to roughly one minute for the largest (60 mm to 90 mm diameter)."
    flag: 2009 edition, hosted by a university
  - work: maxon-key-information
    page: p. 38, Operating range diagram
    quote: "The calculation of the exact overload time is heavily dependent on the motor current and the rotor’s starting temperature."
    flag: 2009 edition, hosted by a university
  - work: maxon-key-information
    page: p. 38, Operating range diagram
    quote: "The motor may be overloaded by the relationship I ON / I N at X % of the total cycle time."
    flag: 2009 edition; the chart here is computed for equal average heating, with each on-time shorter than the winding's time constant
  - work: c-g-atkeson-et-al-what-happened-at-the-darpa
    page: p. 4
    quote: "One failure mode was that Atlas forearm motors overheated and were automatically shut down. We now believe we could have avoided these failures by paying attention to and planning about thermal behavior in addition to mechanical behavior."
  - work: c-g-atkeson-et-al-what-happened-at-the-darpa
    page: p. 4
    quote: "The winning DRC Finals (KAIST) and Trials (Schaft) teams put a lot of emphasis on heat dissipation and thermal management in their robot and control system designs."
  - work: kevin-m-lynch-and-frank-c-park-modern-robotics
    url: https://hades.mech.northwestern.edu/images/7/7f/MR.pdf
    page: Ch. 8 §8.9.1
    quote: "extended operation outside the continuous operating region raises the possibility that the motor will overheat."
    flag: author preprint
deeper: The next level would hold winding and housing time constants, average heating over a duty cycle, mounting and airflow, temperature sensing and current limits.
---
