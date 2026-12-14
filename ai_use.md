Name: Brett Whitney

# AI Use

## What I asked for and what I got

I used AI to help check my Part 1 hand calculations for the Q-learning update rule, add why-focused code comments matching the Assignment 5 standard, verify the one-line Python update rule in Part 2, build and run the three Part 3 parameter experiments (`EPSILON = 0`, `GAMMA = 0`, `EPSILON = 1.0`) in a single runnable notebook, and review my written explanations for why exploration and discounting matter.

## One suggestion I did not take, and why

I chose not to refactor Part 2 and Part 3 into a single reusable `train(alpha, gamma, epsilon)` helper function, and instead kept each experiment in its own explicit cell matching the starter loop—so every run stays easy to read standalone and guarantees the `random.seed(7)` stream behaves identically to the prompt.

## One thing in this assignment I still cannot fully explain

I still cannot fully explain the mathematical proof behind why off-policy Q-learning with `EPSILON = 1.0` is guaranteed to converge to the exact same optimal Q-table despite acting purely randomly—or how quickly that guarantee breaks down when a corridor grows to thousands of states where random moves rarely stumble onto the goal.
