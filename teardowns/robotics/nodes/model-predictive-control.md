---
term: Model predictive control
aka: [MPC, receding horizon control]
kind: process
plain: At each update, model predictive control optimizes a future command sequence, applies the first command, then repeats with a fresh state estimate.
does: It plans ahead while enforcing model, input and contact constraints.
ask: Can the optimization finish before the next control update?
range: One four-legged controller, on the MIT Mini-Cheetah, updates its model predictive control at 40 Hz and leaves faster corrections to a separate whole-body controller.
at: [-0.1094, 0, 0.02]
links:
  - {to: robot-dynamics, rel: made from}
pattern: pattern-predict-correct
sources:
  - work: donghyun-kim-et-al-highly-dynamic-quadruped
    page: Abstract
    quote: "In our framework, MPC finds an optimal reaction force profile over a longer time horizon with a simple model, and WBC computes joint torque, position, and velocity commands based on the reaction forces computed from MPC."
  - work: donghyun-kim-et-al-highly-dynamic-quadruped
    page: p. 1
    quote: "using MPC with a simple model has a fundamental limitation in position control because of its low update frequency (40 Hz in our implementations) and model simplifications."
  - work: russ-tedrake-underactuated-robotics
    url: https://underactuated.mit.edu/trajopt.html#section5
    page: Ch. 10, Receding-horizon MPC
    quote: "(1) measure the current state, (2) optimize a trajectory from the current state, (3) execute the first action from the optimized trajectory, (4) let the dynamics evolve for one step and repeat. This recipe is known as model-predictive control (MPC)."
    flag: open online notes
deeper: The next level would hold the prediction model, cost weights, horizon, state and input constraints, solver and warm-start strategy.
---
