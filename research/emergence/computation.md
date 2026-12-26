# Computation and persistence

[Notebook](README.md) | [Discussion record](discussion.md)

## Representation and reconstruction

A coordinate is not a complete description of every possible object. A decoder needs additional information, such as an implicit function, a stored model or a set of rules.

An image model learns mathematical representations from examples. A latent variable can help generate an image. It does not guarantee a unique or accurate reconstruction of an unknown original.

Geometric deep learning studies models that respect relationships such as symmetry. Read [the geometric deep learning survey](https://arxiv.org/abs/2104.13478). [Latent diffusion](https://arxiv.org/abs/2112.10752) works in a learned representation.

## Attention and rotations

- [FlashAttention](https://arxiv.org/abs/2205.14135) reduces memory traffic in attention.
- [SageAttention](https://arxiv.org/abs/2410.02367) uses quantization to improve attention efficiency.
- [TurboQuant](https://arxiv.org/abs/2504.19874) uses transforms and quantization for vector compression.
- [Rotary position embedding](https://arxiv.org/abs/2104.09864) encodes position relationships with rotations.

These examples show benefits of choosing a representation for a specific computational problem. They do not prove that biological mechanisms use the same algorithms.

## Durable state

A persistent object needs a stable identity and a representation that a system can recover. An event log records changes. A snapshot records state at a point in time. Deterministic replay also needs the initial state, rules and ordered events.

A workflow can check each proposed state change before it commits the change. Dependencies can determine which other records need updates. A transaction can prevent partial updates within its boundary.

A record can still contain a false fact if its source was false. A checked state transition does not guarantee that its premises match the world.

## First test

Create synthetic data for an organization with three roles. Give each record a stable identity. Define allowed transitions and dependencies. Submit a valid reassignment, duplicate event, stale update and interrupted transaction.

Replay the accepted events in a new process. Compare the final logical state with the original. Repeat with a changed rule version and record the difference.

This model draws on the owner's discussion about a software factory and business continuity management. It contains no real staff data.

A second model can test a society of agents that must reach a shared goal with limited local information. See [the experiment plan](experiments.md).
