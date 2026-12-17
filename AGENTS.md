# Commands

No tooling exists yet. The plan step that adds it also writes the exact
commands here (install, run one test file, lint), in the same commit.

# Rules the code will not tell you

- Only bias vectors are trained. Connections (encoders, decoders, weights) are
  random, seeded and frozen. If training will not converge, do not make any
  connection trainable. Report it instead.
- One network serves every task. A task is one saved bias vector, not a
  separate network.
- Record the random seed of every run next to its output.
- Judge a chaotic system by its overall shape, never by matching a reference
  path point for point. Two correct runs of a chaotic system drift apart.
- The paper's MATLAB code is a reference to check numbers against. Check its
  licence before copying any of it.
- The stack in docs/spec.md is proposed, not decided. Ask before adding a
  framework or a large dependency.

# Where to look

- docs/spec.md: what is being built and when it counts as done.
- docs/plans/active/: the current plan. Do one unchecked step at a time.
- docs/paper-notes.md: the model's equations and training recipe. Read this
  before writing network or training code.
- docs/decisions.md: what is decided and what is still open. For an open
  question, ask. Do not pick an answer silently.

# Working habits

- One plan step per session. When its check passes, tick it and commit.
- If two fixes for the same problem have failed, stop and say what you tried.
