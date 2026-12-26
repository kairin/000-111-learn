# Materials and motion

[Notebook](README.md) | [Discussion record](discussion.md)

## Parts and connections

A rigid brick can contribute to a flexible structure if the connection permits rotation. A structure with the same number of bricks can behave differently if its joints change.

One simple physical model uses a single stud near the end of each brick as a pivot. A chain of these parts produces a movable linkage. This models rotating rigid units without custom hinges.

Some rotating rigid-unit geometries show auxetic behavior. When stretched along one axis, they expand sideways instead of narrowing. Similar geometry appears at architectural, material, MEMS (microelectromechanical systems) and DNA scales, though friction, gravity and thermal motion change with scale.

Read [research on rotating rigid units](https://pmc.ncbi.nlm.nih.gov/articles/PMC7308878/).

## Architecture and composition

A material can have properties that depend on its composition, bonds and architecture. Its structure can include layers, fibers, pores or joints. Microscopic structures can affect the response at a larger scale.

Carbon shows this principle clearly. Graphite forms stacked sheets that slide easily. Diamond forms a stiff three-dimensional network. Graphene is a single conductive sheet. All three contain only carbon atoms.

Interpenetrating polymer networks (IPNs) interlace two or more distinct polymer networks at the molecular scale. Read the [IUPAC Gold Book definition](https://goldbook.iupac.org/terms/view/I03117).

Natural examples show how structure and conditions shape behavior:

- Spider silk uses crystalline and less ordered protein regions. Drawing conditions align the chains, and water can trigger supercontraction.
- Nacre combines mineral plates with organic material to resist crack growth.
- Sea cucumber mutable collagenous tissue changes stiffness reversibly under neural control. Read [Candia Carnevali et al. (2024)](https://doi.org/10.3390/md22010037).
- Squid beaks and mussel byssal threads create smooth stiffness gradients from soft tissue to hard tips. Read [Miserez et al. (2008)](https://pubmed.ncbi.nlm.nih.gov/18369144/), [Tan et al. (2015)](https://pubmed.ncbi.nlm.nih.gov/26053298/) and [Harrington and Waite (2009)](https://pmc.ncbi.nlm.nih.gov/articles/PMC2692767/).
- Hagfish slime stores tightly coiled threads that expand rapidly in seawater.

Water can form ice, liquid and vapor. Many forms of ice also have different crystal structures. Temperature and pressure help determine the phase.

## Phase changes, stimuli and history

Solid-state phase transitions change properties without melting. Nitinol changes crystal structure under stress or heat, which enables shape memory. Vanadium dioxide shifts electrical and optical properties near 68 C in bulk form.

An effective stiffness can depend on more than one fixed constant: `E_effective = f(T, strain, strain_rate, H, E, B, t)`. Here `T` is temperature, `H` is humidity, `E` and `B` are electric and magnetic fields, and `t` is time and loading history.

Two metal parts with the same shape and formula can behave differently. Slow cooling and rapid quenching create different grain structures inside the metal.

A state-space model writes this dependence on history as `S(t+1) = F(S(t), E(t), dt)`. `S(t)` is the internal state, `E(t)` is the external input and `dt` is the elapsed time.

## Stretch and failure

Strain describes a change in length relative to an initial length. Stress describes force per unit area. A material model describes a relationship between stress and strain under stated conditions.

A virtual model can permit infinite extension. This is not a model of a realizable material. Real materials have limits. A material can change permanently or fail.

Hyperelastic models describe large elastic deformation:

| Model | Typical behavior |
|---|---|
| Hookean | Small, linear elastic deformation |
| Neo-Hookean | Large elastic deformation with no built-in stretch limit |
| Mooney-Rivlin | Nonlinear rubber-like deformation |
| Ogden | Flexible fit for nonlinear elasticity |
| Gent | Finite polymer-chain extensibility that approaches Neo-Hookean at high limits |
| Arruda-Boyce | Elasticity derived from a polymer-network model |

Inverse material characterization fits model parameters from measured deformation under known loads. A single photograph cannot uniquely identify an unknown material's full composition and behavior.

Some materials show hysteresis: their response depends on their history. A change in temperature, load or moisture can also change their behavior. Thus a description of shape alone cannot predict every response.

## First test

Compare a fixed frame with a hinged chain. Use identical simulated bars and change only the joints. Measure extension under a specified load with a stated joint model.

Record the initial geometry, boundaries, stiffness and limits. Do not interpret an ideal joint as evidence for a molecular mechanism. See [the experiment plan](experiments.md).
