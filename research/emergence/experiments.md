# Experiments with local rules

[Notebook](README.md) | [Discussion record](discussion.md)

Status: proposed tests. This page contains no new experimental results.

## Test 1: Match tile edges

Question: Do edge constraints determine a pattern?

1. Define polygon vertices with equal edge lengths.
2. Set the position of one tile.
3. Rotate and move a second tile to match one edge.
4. Reject overlaps.
5. Count permitted arrangements for each tile type.

Compare the results with a baseline that permits any placement. Record the tolerance, rotations and random seed. A case with multiple valid arrangements disproves uniqueness for those rules.

## Test 2: Make a movable structure

Question: Does the joint change the response if the parts stay the same?

1. Define a set of rigid bars with fixed lengths.
2. Test four joint rules: locked, single pivot, limited rotation and stress-responsive.
3. Apply the same boundary displacement to each variant.
4. Record the allowed motion and reaction force.

Use a stated stiffness model to calculate the force. Without a stiffness model, record only geometry and motion. Compare the maximum extension with the total bar length. The result does not establish an infinite stretch.

## Test 3: Change one condition

Question: Can the order of events change an outcome?

1. Define a toy state machine with two inputs, A and B.
2. Run the input sequence A then B.
3. Run B then A from the same initial state.
4. Compare the final states.

Repeat with a fixed random seed if the rules use randomness. A difference shows dependence on order in this model. It does not establish a universal property of materials.

## Test 4: Replay a state

Question: Which information does a system need to reproduce a state?

1. Create synthetic records with stable IDs.
2. Define allowed transitions and dependency rules.
3. Record the initial state and rule version.
4. Submit an accepted event and a duplicate event.
5. Submit an event with a stale version.
6. Simulate an interrupted transaction.
7. Replay the accepted events in a new process.
8. Compare the resulting records.

Record rejected events and the reason for each rejection. Compare canonical state, not memory addresses. Repeat after a rule change to discover which data the replay lacks.

## Test 5: Organize agents

Question: Can local rules produce cooperation toward a shared goal?

1. Define a small grid and a set of agents.
2. Assign agents different resources.
3. Define a common objective and resource costs.
4. Permit only local communication.
5. Run several trials with different random seeds.
6. Repeat with a central coordinator.

Measure completion rate, steps and resource waste. Record failures, including deadlock and unequal access to resources. The results apply only to the selected rules and incentives.

## Open-source simulation tools

| Tool | Purpose |
|---|---|
| `HOOMD-blue` | Patchy-particle self-assembly with directional bonding |
| `Meep` | Electromagnetic simulation for structural color |
| `FEniCSx` | Finite-element stress, strain and elasticity models |
| `LAMMPS` | Atomic and molecular dynamics simulation |
| `Golly` | Cellular automata from simple local rules |
| `NetworkX` | Graph representation of connectivity |
| `Blender` | Procedural 3D geometry and visual checks |
| `e3nn` | Equivariant neural networks for 3D geometry |

## Record a result

For each experiment, store:

- The question and expected result.
- The rule version and input data.
- The code version, runtime and seed.
- The measurement, units and tolerances.
- The actual result and any error.
- The difference from the expected result.
- The next test.

Publish results separately from proposals. Preserve failed tests as well as successful tests.
