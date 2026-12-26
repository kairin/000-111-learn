# Geometry and representation

[Notebook](README.md) | [Discussion record](discussion.md)

## From tiles to patterns

A tile has a shape, an orientation and rules for its neighbors. A small set of tiles can create many patterns. A pattern needs more than a collection of polygons.

Historical mathematics also shows this link between shapes and rules. Muhammad ibn Musa al-Khwarizmi built systematic algebraic methods. Omar Khayyam solved cubic equations with intersecting curves. Nasir al-Din al-Tusi used the Tusi couple to turn two circular motions into linear oscillation.

Girih uses five tile types in the model in this notebook. Historical geometric design and modern mathematical analysis describe related patterns. Read [Lu and Steinhardt (2007)](https://doi.org/10.1126/science.1135491) for the historical comparison.

Algorithmic self-assembly uses local matching rules to build larger patterns. Patchy-particle simulations model parts with orientation-dependent contact rules.

A periodic pattern repeats under translation. An aperiodic pattern need not repeat in that way. A quasicrystal can have long-range order without ordinary translational periodicity.

A projection from a higher-dimensional lattice can produce a lower-dimensional pattern. See the [IUCr discussion](https://journals.iucr.org/b/issues/2015/03/00/dq5011/index.html). Extra coordinates describe mathematical relationships. They need not represent physical spatial directions.

| Physical structure | Higher-dimensional lattice |
|---|---|
| Fibonacci chain (1D) | 2D lattice |
| Penrose tiling (2D) | 4D lattice |
| Icosahedral quasicrystal (3D) | 6D lattice |

## What a transform changes

A rotation preserves distances and angles. A projection can discard information. A change of basis changes the coordinates that describe a vector. It does not necessarily change the object itself.

Consider two objects with matching shapes but different orientations. Rotating one can align their edges. A rule must still specify permitted contact, overlap and motion.

A state space can add non-spatial variables to position. For example, `(x, y, z, orientation, T, strain, E, bond)` stores location, angle, temperature, deformation, field and bond state together. Those extra axes are variables, not extra physical directions.

## Structural color

A feather can look blue because its microstructure interacts with light. Its color depends on scale, structure, refractive index and illumination. The chemical formula alone does not specify the observed color.

Read [a review of structural coloration](https://pmc.ncbi.nlm.nih.gov/articles/PMC8505553/). The [color-category study](https://pmc.ncbi.nlm.nih.gov/articles/PMC1876524/) addresses a different issue: language and color discrimination.

## Recovered prototype measurements

The recovered React Girih Tile Designer defines five polygons from a common nominal edge length of `50.00`. Its display code scales each polygon separately into an 80-pixel box. That breaks the shared edge length on screen.

| Tile shape | Nominal edge | Rendered pixel edge |
|---|---|---|
| Decagon | 50.00 | 24.69 |
| Elongated hexagon | 50.00 | 37.74 |
| Bow-tie | 50.00 | 37.74 |
| Rhombus | 50.00 | 60.61 |
| Pentagon | 50.00 | 49.38 |

## First test

Use equal edge lengths for a square, a rhombus and a five-sided tile. Rotate each tile about its center. Test if a selected pair of edges matches within a fixed tolerance. Reject overlapping interiors.

Compare the test with the recovered Girih drawing prototype. That prototype scales its polygons separately. It does not yet enforce edge matching or exclude overlap.

Study whether the constraints alone determine one arrangement or allow several. See [the experiment plan](experiments.md).
