# Spec

One neural network with frozen connections switches between different
behaviours live, and an experiment measures how often that switching fails.

Source paper: Mason, Sennik, Clopath, Gruber and Nicola, "Rapidly
reconfigurable dynamic computing in neural networks with fixed synaptic
connectivity", Communications Biology, 2026.
https://doi.org/10.1038/s42003-026-10877-7

## Terms

- Bias: a constant push on one neuron that makes it more or less excitable.
- Bias set: the list of biases for the whole network. One is learned per task.
- Frozen network: connections are random and never trained.
- Switching: loading a different bias set while the network keeps running.
- Attractor: the shape the output settles onto.

## Tasks

One network learns all seven. All are from the paper's own list.

| System | Dimensions | Behaviour |
| --- | --- | --- |
| Lorenz | 3 | Chaotic |
| Rössler | 3 | Chaotic |
| Sprott | 3 | Chaotic |
| Chua | 3 | Chaotic |
| Van der Pol | 2 | Steady loop |
| Hopf normal form | 2 | Steady loop |
| Pitchfork | 1 | Settles to one of two resting points |

## Part 1: live task-switching visualiser

A page that shows the network changing behaviour the moment its bias set is
swapped.

On screen:

- Output shape: a 3D trail of the network's output, drawn as it runs.
- Task buttons: one per system. Pressing one loads that bias set.
- Neuron panel: firing rates of a handful of neurons.
- Bias panel: the current bias values, so the swap itself is visible.
- Target overlay: the true shape of the target system in a second colour.

Done when one network reproduces all seven shapes and switches between any
two of them from a button press.

## Part 2: switching failure map

Answers: when you switch from task A to task B, how often does the network end
up doing B correctly? The paper reports that switches sometimes land on the
wrong attractor and says this was not measured across task pairs, switch times
or starting points.

Experiment:

1. Pick an ordered pair of tasks, A then B.
2. Run the network on A and pause it at many different moments.
3. At each moment, load B's bias set and keep running.
4. Score success if the output settles onto B's true shape, failure otherwise.
5. Repeat for every ordered pair.

Scoring compares shapes with a Wasserstein distance (how far one cloud of
points must move to match another). A switch succeeds when the distance is
under a cut-off. The cut-off is an open question.

Outputs:

- Pair grid: A down the side, B across the top, each cell a failure rate.
- Danger zones: task A's shape coloured by where on it a switch fails.
- For the worst pairs, which wrong shape the network falls into.

Follow-up: test whether blending from one bias set to the next over a short
time fails less often than an instant swap.

Done when the pair grid exists for all 42 ordered pairs with a stated cut-off
and number of switch moments per pair.

## Joining the two parts

The visualiser colours each task button by its failure rate from the current
task and can replay a failing switch.

## Proposed stack (not decided)

| Piece | Proposed tool |
| --- | --- |
| Network and training | Python with PyTorch |
| Failure experiment | Same Python code, run in batches |
| Results storage | Plain files, one per task pair |
| Visualiser | Browser page with Three.js |
| Network inside the visualiser | JavaScript, loading saved bias sets |

## Out of scope

- The paper's feedforward tasks (image classification, arm control, Pong).
- Spiking neurons.
- Any commercial use. The authors have filed a provisional patent.
