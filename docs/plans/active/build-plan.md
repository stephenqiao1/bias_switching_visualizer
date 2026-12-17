# Build plan

One step at a time, in order. Steps 0 to 3 are the foundation for both parts.
After step 3, steps 4 and 5 can be done in either order.

- [ ] **0. Tooling.** Settle the stack (docs/decisions.md), set up the
  project, and add a test runner and linter.
  Done when: one trivial test passes and AGENTS.md lists the exact install,
  single-test and lint commands.

- [ ] **1. One task.** Build the frozen network and train a bias set for the
  Lorenz system.
  Done when: a test confirms no connection changed during training, and a
  saved plot shows the output tracing the Lorenz butterfly next to the true
  one.

- [ ] **2. Seven tasks.** Train a bias set for each remaining system on the
  same network. Save each bias set to disk.
  Done when: a saved plot per system shows the output next to the true shape,
  all from one network with one seed.

- [ ] **3. Switching.** Run the network while swapping bias sets and save the
  output paths.
  Done when: a saved run switches through at least three tasks, and a test
  confirms the state carries over across a switch.

- [ ] **4. Visualiser.** Build the page: output shape, task buttons, neuron
  panel, bias panel, target overlay.
  Done when: pressing a task button changes the shape live for all seven
  tasks.

- [ ] **5. Failure experiment.** Implement the shape distance, pick the
  cut-off, run the switch test for every ordered pair.
  Done when: the pair grid and the danger-zone plots are saved, with the
  cut-off and the number of switch moments written beside them.

- [ ] **6. Join and share.** Add failure rates and replays to the visualiser
  and write up the findings.
  Done when: each task button shows its failure rate from the current task,
  and the write-up is in docs/.
