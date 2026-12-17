# bias_switching_visualizer

One neural network with frozen connections that switches between behaviours
live, plus an experiment measuring how often that switching fails.

Based on Mason et al., "Rapidly reconfigurable dynamic computing in neural
networks with fixed synaptic connectivity", Communications Biology, 2026:
https://doi.org/10.1038/s42003-026-10877-7

## Where things are

- [docs/spec.md](docs/spec.md): what is being built.
- [docs/plans/active/build-plan.md](docs/plans/active/build-plan.md): the steps, in order.
- [docs/paper-notes.md](docs/paper-notes.md): the model's equations.
- [docs/decisions.md](docs/decisions.md): what is decided and what is open.
- [AGENTS.md](AGENTS.md): instructions for coding agents. `CLAUDE.md` imports it.

## Working with a coding agent

- `/next-step` builds the next unchecked step of the plan.
- `/spec-interview` settles open questions and updates the spec.
- Start a fresh session for each plan step.
