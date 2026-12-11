# Ore algebra implementation architecture

Source revision: [`a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0`](https://github.com/dzackgarza/ore_algebra/tree/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0) · inspected 2026-12-11. This describes the implemented source at that revision.

[Browse diagrams](docs/architecture/README.md) · [Machine-readable model](docs/architecture/model.json) · [Source ownership census](docs/architecture/source-files.csv)

## Implemented boundary

`ore_algebra` is an importable Sage library. Its public root exports `OreAlgebra`, `DifferentialOperators`, guessing functions and D-finite parent/element constructors. Symbolic operator objects call the analytic subpackage for numerical solutions, transition matrices and symbolic-numeric factorization. Mathematical objects and native arithmetic come from the installed Sage environment; this checkout contains the operator algorithms, analytic orchestration and Cython kernels, including inherited upstream implementation. [Public exports](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/__init__.py), [numerical delegation](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/differential_operator_1_1.py#L1457), [extension build](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/setup.py).

## Fork provenance and code ownership

GitHub identifies `dzackgarza/ore_algebra` as a fork of [`mkauers/ore_algebra`](https://github.com/mkauers/ore_algebra). The inspected source retains the original project authorship: `setup.py` names Manuel Kauers, Maximilian Jaroschek and Fredrik Johansson; `ore_algebra.py` carries their copyright and GPL v2-or-later notice. The analytic-continuation source credits Marc Mezzarobba and the listed research institutions under the same license terms. [Repository metadata](https://api.github.com/repos/dzackgarza/ore_algebra), [package authors](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/setup.py#L67), [symbolic source attribution](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/ore_algebra.py#L28), [analytic source attribution](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/analytic/analytic_continuation.py#L6).

The symbolic and analytic hierarchy is therefore tagged `upstream` in the native model. A census owner means the subsystem responsible for that file in this snapshot; it is not an authorship claim. Packaging, recipes and examples are mapped where they execute in this checkout. This map does not assign an unverified upstream base revision or claim that a particular algorithm was introduced by this fork; no fork-specific algorithm delta was inferred from directory placement or author names.

## Symbolic layer

| Model owner under `project.symbolic` | Implemented responsibility | Source evidence |
|---|---|---|
| `api` | Public import surface selecting parent constructors, guessing functions and D-finite classes. | [`__init__`](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/__init__.py) |
| `algebra` | Sage parent/functor, generator sigma/delta actions, product-rule and solver tables, coercion/base changes, and operator-class dispatch. The constructor chooses multivariate, differential/Euler, recurrence/difference, q-shift/q-differential or generic classes from generator/base-ring properties. | [`OreAlgebra`](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/ore_algebra.py#L979) |
| `operators` | Generic and univariate operator storage/arithmetic, left/right division, reductions, GCRD/LCLM/resultants, closure operations, rational/polynomial solutions, integral-basis and local operator functionality shared by specializations. | [generic operators](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/ore_operator.py), [univariate-ring layer](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/ore_operator_1_1.py) |
| `differential` | Differential and Euler operator conversion, series/local solutions, integration/composition operations and public numerical/factorization entrypoints. | [differential operators](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/differential_operator_1_1.py) |
| `recurrence` | Shift/forward-difference operator conversion, term generation, recurrence matrices, sums/interlacing/composition and discrete generalized-series routes. | [recurrence operators](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/recurrence_operator_1_1.py) |
| `qoperators` | q-shift and Jackson-derivative specializations with conversion, summation/integration, composition and series operations. | [q operators](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/q_operator_1_1.py) |
| `ideals` | Multivariate operator representation/reduction; left ideals, Gröbner/FGLM operations, quotient-basis/multiplication matrices, elimination/creative-telescoping and coupled-system uncoupling/solving. | [multivariate operators](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/ore_operator_mult.py), [ideal/system routines](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/ideal.py) |
| `dfinite` | Sage rings and elements represented by annihilating operators plus initial values. Sequence/function classes implement coercion, arithmetic, expansion and evaluation; `dfinite_symbolic` supplies the symbolic-expression conversion table. | [D-finite elements](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/dfinite_function.py), [symbolic conversion](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/dfinite_symbolic.py) |
| `guessing` | Infers candidate recurrence/differential/q/multivariate operators from supplied terms; implements direct, homomorphic-image and GCRD-based routes plus reconstruction. | [guessing](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/guessing.py) |
| `solvers` | Configurable nullspace/linear-system routines: native Sage, Gaussian/Hermite, interpolation, modular/CRT, Kronecker, Newton and Wiedemann-based methods, plus composition and checking helpers. | [solver implementations](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/nullspace.py) |
| `series` | Parent and element representations for continuous/discrete generalized series, exponential/logarithmic/tail parts, shifts, substitutions, differentiation and ramification. | [series types](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/generalized_series.py) |
| `support` | Denominator clearing, shifts, root-distance/series/recurrence utilities and the separately retained FLINT Taylor-shift `.spyx` implementation. | [Python utilities](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/tools.py), [native shift source](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/shift.spyx) |

## Analytic layer

| Model owner under `project.analytic` | Implemented responsibility | Source evidence |
|---|---|---|
| `facade` | Analytic differential-operator wrappers, shifted forms, numerical D-finite callable objects, multi-evaluation UI and package exports. This `analytic.function.DFiniteFunction` is distinct from the symbolic ring element class. | [operator wrapper](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/analytic/differential_operator.py), [callable facade](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/analytic/function.py), [UI](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/analytic/ui.py) |
| `continuation` | Normalizes paths/initial data/post-transforms, computes per-step matrices, selects summation algorithms, subdivides failed steps, applies branch changes and composes continuation results. | [continuation dispatcher](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/analytic/analytic_continuation.py) |
| `paths` | Point/step/path/evaluation-point objects, singularity and branch-cut geometry, path deformation and polynomial-root representations/refinement. | [paths](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/analytic/path.py), [deformation](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/analytic/deform.py), [roots](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/analytic/polynomial_root.py) |
| `local` | Recurrence coefficients, logarithmic initial values, fundamental/local basis mappers, exponent shifts, critical monomials and local logarithmic expansions; shiftless decomposition supports local recurrence preparation. | [local solution machinery](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/analytic/local_solutions.py), [shiftless decomposition](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/analytic/shiftless.py) |
| `summation` | Naive coefficient/partial-sum recurrence unrolling, binary splitting matrices and divide-and-conquer local-series evaluation; retains rectangular-splitting source as an additional numerical surface. | [naive](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/analytic/naive_sum.py), [binary](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/analytic/binary_splitting.py), [divide-and-conquer](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/analytic/dac_sum.py) |
| `bounds` | Majorant/tail-bound computations, precision/stopping callbacks, comparison guards, configurable algorithm/precision context, ball-field and number-field conversions, matrix inversion and statistics utilities. | [bounds](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/analytic/bounds.py), [accuracy](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/analytic/accuracy.py), [context](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/analytic/context.py), [utilities](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/analytic/utilities.py) |
| `native` | Cython implementations of Arb/FLINT binary-splitting matrices, direct and divide-and-conquer summation/unrolling, polynomial evaluation at integers and compatibility wrappers. | [binary kernel](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/analytic/binary_splitting_arb.pyx), [DAC kernel](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/analytic/dac_sum_c.pyx), [polynomial evaluation](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/analytic/eval_poly_at_int.pyx) |
| `monodromy` | Formal monodromy and continuation around singularity loops; builds path/spanning-tree organization and returns monodromy matrices. | [monodromy](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/analytic/monodromy.py) |
| `factorization` | Symbolic-numeric right-factor/irreducibility/minimal-annihilator routines using monodromy, invariant-subspace/eigenvalue linear algebra and optimistic complex-ball arithmetic. | [factorization](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/analytic/factorization.py), [linear algebra](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/analytic/linear_algebra.py), [optimistic field](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/analytic/complex_optimistic_field.py) |
| `approximation` | Polynomial approximation on disks/intervals with Taylor/Chebyshev economization; separate singularity-analysis code constructs asymptotic expressions and coefficient bounds. | [polynomial approximation](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/analytic/polynomial_approximation.py), [singularity analysis](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/analytic/singularity_analysis.py) |
| `irregular` | Borel/Laplace initial-value transforms and integrands, irregular fundamental matrices, singular-direction handling and Stokes-matrix construction. | [Borel/Laplace](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/analytic/borel_laplace.py), [Stokes](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/analytic/stokes.py) |

These entries describe implemented source responsibilities and delegation, not independently established mathematical correctness claims.

## Main execution flows

**Operator construction and algebraic work.** `OreAlgebra` normalizes generators and sigma/delta/product rules, selects the operator element class, constructs `OreAlgebra_generic`, and selects linear solvers. Operator and ideal methods reuse Sage matrices/polynomials plus the local nullspace and guessing routines; D-finite values retain an annihilator and initial values and compose these operator operations for arithmetic. [Class dispatch](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/ore_algebra.py#L979), [solver dispatch](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/ore_algebra.py#L1713), [D-finite state](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/dfinite_function.py#L814).

**Numerical evaluation.** `numerical_solution` wraps the operator as an analytic `DifferentialOperator`, builds a post-transform matrix and context, and calls `analytic_continuation`. `numerical_transition_matrix` uses the same continuation engine without initial-value multiplication. The engine prepares `Path`/`Step` objects and local solution structures, chooses binary splitting or direct/DAC summation according to the context and precision heuristic, and subdivides/retries when precision or bound calculations fail. Cython kernels accelerate the summation routes; supported Python paths remain explicit in import/fallback code. [Public numerical calls](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/differential_operator_1_1.py#L1457), [selection/subdivision](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/analytic/analytic_continuation.py#L36).

**Higher analytic operations.** Monodromy uses continuation around singularities. Factorization combines monodromy with invariant-subspace linear algebra and symbolic reconstruction. Approximation uses continuation/local sums plus economization; singularity analysis combines local expansions, continuation and tail bounds. Borel/Laplace and Stokes modules own their separate transform and directional orchestration. [Monodromy](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/analytic/monodromy.py), [factorization imports and routes](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/analytic/factorization.py), [approximation dispatcher](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/analytic/polynomial_approximation.py).

## Runtime state, tests and build

Sage parent/element data, annihilators, initial-value caches, local series/transition matrices, path options, precision contexts and memoized mathematical data live in process memory. No application database or network service is implemented. Native arithmetic crosses compiled-library boundaries into the installed Sage/FLINT/Arb environment. Python/Sage doctests embedded throughout implementation modules and executable examples are the principal validation surface; the census retains each source file under its semantic owner rather than duplicating it as a test row. `project.examples` also owns example modules and the Passagemath doctest environment. [State types](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/analytic/local_solutions.py), [context](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/src/ore_algebra/analytic/context.py), [test command](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/Makefile), [Passagemath test environment](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/tox.ini).

`setup.py` uses Sage's Cython aliases and compiles `analytic/*.pyx`; for Sage versions before 10.2 it disables extensions with a warning. Pyproject declares build requirements, while the optional Passagemath extras specify runtime components. The distribution workflow builds source/wheel artifacts with external Passagemath dependency provisioning and publishes on its configured release route. Documentation Sphinx configuration and paper Makefiles/style files belong to `project.tooling`; mathematical reference prose is excluded from the source census. [Build implementation](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/setup.py), [metadata](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/pyproject.toml), [distribution workflow](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/.github/workflows/dist.yml), [documentation build](https://github.com/dzackgarza/ore_algebra/blob/a35bc709c76e57fe9ea56f0b6d517908a4bf9fc0/doc/conf.py).

## Source-tree coverage

The pinned Git tree contains **94 tracked entries**. The [source census](docs/architecture/source-files.csv) assigns **81 implementation, configuration, build, and test files** to model elements; **13 entries** are classified below. Git blob IDs and byte counts identify the inspected snapshot. File classification checks ownership coverage; it does not assert that every line of every file was semantically read.

| Source role | Files |
|---|---:|
| build | 13 |
| implementation | 48 |
| test | 20 |

| Owning model element | Census files |
|---|---:|
| `project.analytic.approximation` | 2 |
| `project.analytic.bounds` | 5 |
| `project.analytic.continuation` | 1 |
| `project.analytic.facade` | 4 |
| `project.analytic.factorization` | 3 |
| `project.analytic.irregular` | 2 |
| `project.analytic.local` | 2 |
| `project.analytic.monodromy` | 1 |
| `project.analytic.native` | 4 |
| `project.analytic.paths` | 4 |
| `project.analytic.summation` | 4 |
| `project.examples` | 20 |
| `project.symbolic.algebra` | 1 |
| `project.symbolic.api` | 1 |
| `project.symbolic.dfinite` | 2 |
| `project.symbolic.differential` | 1 |
| `project.symbolic.guessing` | 1 |
| `project.symbolic.ideals` | 2 |
| `project.symbolic.operators` | 2 |
| `project.symbolic.qoperators` | 1 |
| `project.symbolic.recurrence` | 1 |
| `project.symbolic.series` | 1 |
| `project.symbolic.solvers` | 1 |
| `project.symbolic.support` | 2 |
| `project.tooling` | 13 |

The following counts concern excluded entries within the named prefixes or exact root paths. Implementation files under the same prefix remain in the census. These exclusions do not omit implementation based on a generic filename filter.

| Prefix or exact path | Excluded entries | Classification |
|---|---:|---|
| `AGENTS.md` | 1 | Repository instructions or narrative documentation |
| `COPYING` | 1 | Non-code assets or stored data; not implementation |
| `README` | 1 | Repository instructions or narrative documentation |
| `README.md` | 1 | Repository instructions or narrative documentation |
| `doc/` | 4 | Narrative/reference text or stored data; implementation/configuration files are retained separately |
| `papers/` | 5 | Narrative/reference text or stored data; implementation/configuration files are retained separately |

## Regenerating the standard model exports

The canonical model is [model.c4](docs/architecture/model.c4). [Rendered views](docs/architecture/README.md) and [native model JSON](docs/architecture/model.json) are generated by LikeC4 1.61.1. From the repository root, with Node >=22.23.3:

```sh
npx --yes likec4@1.61.1 validate --max-warnings 0 docs/architecture
npx --yes likec4@1.61.1 export markdown docs/architecture
npx --yes likec4@1.61.1 export json --pretty --skip-layout -o docs/architecture/model.json docs/architecture
```

The model was validated and both exports were regenerated. This documentation change does not execute mathematical workloads or claim runtime test results.
