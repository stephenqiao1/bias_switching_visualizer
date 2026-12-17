# Paper notes

The equations and recipe needed to build the recurrent network, taken from the
paper's Results and Methods. Symbols follow the paper.

## The network

- N neurons, k output dimensions (k = 3 covers every task here).
- Firing rates r (length N). Biases b (length N).
- Encoders eta (N x k) and decoders phi (N x k). Both random, both frozen.
- Connections: W = eta * phi^T. This is rank k, never trained.

Rates:

    dr/dt = -r + tanh(W r + b)

Output:

    x_hat = phi^T r

Because W is low rank, the output follows its own small equation:

    dx_hat/dt = -x_hat + phi^T tanh(eta x_hat + b)

How eta and phi are drawn:

- Each entry of eta is one of {-M, 0, M}. The zeros matter: they let some
  neurons ignore some dimensions, which is what makes lower-dimensional tasks
  possible on the same network.
- Entries of phi scale as 1 / sqrt(N).

With b = 0 the network already produces a simple low-dimensional oscillation.

## Preparing a target system

Target: dx/dt = tau * G(x), where tau sets the speed.

1. Simulate the target for 1000 time units.
2. Rescale so the attractor fits in a unit box: x = D u + mu, where D is
   diagonal with D_ii = max |x_i| over the run, and mu is the time average.
3. Everything after this works in u, the rescaled coordinates.

## Training a bias set

1. Draw sample points u_i uniformly from the cube [-1, 1]^k.
2. For each, the target value is: tau * D^-1 * G(D u_i + mu) + u_i
3. The network's value is: phi^T tanh(eta u_i + b)
4. Loss: squared difference, summed over samples and dimensions.
5. Gradient for neuron j, with error e_i = network value - target value:

       dL/db_j = 2 * sum_i ( e_i . phi_j ) * (1 - tanh^2(eta_j . u_i + b_j))

6. Update with momentum:

       theta = momentum * theta - gradient
       b     = b + step * theta

Only b changes. The paper's Figure 2 shows 300,000 iterations per chaotic
system.

For a task with fewer than k dimensions: any neuron whose encoder is non-zero
in an unused dimension gets a strongly negative (silencing) bias, during both
training and running.

## Switching

- Load a different bias set while the network runs. The state carries over:
  the last output before the switch is the first output after it.
- The paper switches every 1000 time units.
- Known problem: after a switch the output sometimes settles on a wrong
  attractor (paper's Supplementary Fig. S1). The paper did not measure how
  often. Part 2 of this project does.

## Comparing shapes

The paper scores how well a chaotic shape is reproduced with a sliced
Wasserstein distance. Its recipe, used there for the feedforward networks:

1. Drop the first 10% of the path. Keep every 5th point, at most 1250 points.
2. For each pair of dimensions, project both point clouds onto 128 directions
   spread evenly over half a circle.
3. Per direction: sort both projections and take the mean squared difference.
4. Discard the lowest and highest 10% of those values, average the rest, take
   the square root.
5. Average over all pairs of dimensions.

## Not in the main text

Look these up, do not guess them:

- N, M, the step size, the momentum, tau, and each system's equations and
  starting points. The paper puts the systems in Supplementary Tables 1 to 5.
- The authors' MATLAB code: https://github.com/kaimason100/BANFF_ANN
  (archived at https://doi.org/10.5281/zenodo.21628508).
