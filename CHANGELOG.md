# QmeQ Changelog

## [Unreleased]

- Conda releases target Linux x86-64 and aarch64. On Apple Silicon, install
  the compiled wheel from GitHub Releases or build from source for OpenMP.

## [1.2.0rc1]

### Upgrading from 1.1

- QmeQ requires Python 3.12 or newer. GitHub Releases provides wheels and a
  source distribution. Compiled Conda packages use the `andmai/science`
  channel. See the [installation guide](INSTALL.md).
- Lindblad calculations, including electron–phonon models, require an explicit
  `principal_part`. To reproduce the 1.1 choice of kernel, keep the same
  `itype` and set `principal_part='omit'`. Use `'digamma'` or `'quad'` to
  include the lead-induced Lamb shift. Set this option again when switching
  from another approach to Lindblad. The [transport options](docs/docs/theory/transport-options.md)
  describe how `bandwidth`, `principal_part` and the existing `itype` interact.
- Invalid approach names, indexing, symmetry and integration options raise
  errors, as do nonpositive or missing lead temperatures in a supplied
  temperature list and matrix-free RTD. Solver and validity messages use
  Python warnings that can be filtered with `qmeq.QmeqWarning`.
- Code inspecting RTD internals should use `Lnn_inv` and
  `add_element_Lnn_inv` for the inverse bare coherence splitting.

### Transport calculations

- The Lindblad approach includes a lead-resolved Lamb-shift Hamiltonian,
  including its off-diagonal matrix elements. See the
  [Lamb-shift derivation](docs/docs/theory/lambshift.md).
- Simon Wozny’s zero-frequency particle-current counting statistics are
  available for Pauli, Lindblad, Redfield, 1vN and RTD. Select leads with
  `countingleads` and read their mean current and noise from `current_noise`
  or their covariance from `current_noise_matrix`. `RTDnoise` also provides
  order-resolved results. The [counting guide](docs/docs/theory/counting-statistics.md)
  gives the conventions and validation limits.
- On RTD and RTDnoise, setting `system.appr.rtd_order = 1` selects sequential
  tunnelling. The default order 2 includes cotunnelling. Diagnostics identify unphysical
  stationary states, unresolved same-charge coherences, insufficient
  bandwidth and couplings incompatible with the selected spin symmetry.
  See the [validity and convergence guide](docs/docs/guide/approaches.md).

### Corrections that can change results

- **2vN.** Correct conjugation of same-charge coherences restores invariance
  under rephasing the many-body eigenvectors. Even real model parameters can
  produce complex coherences under bias. The 1.1 reference double-dot current
  changes by about 2.5%.
- **RTD.** Corrected integrals for complex tunnel amplitudes and the choice of
  bandwidth for lead-dependent bands affect currents. The compiled many-body
  builder also sizes its kernel for the supplied states.
- **Electron–phonon transport.** The compiled Lindblad kernel preserves the
  trace and agrees with the Python implementation. `BuilderManyBodyElPh`
  constructs the phonon indexing from the supplied states. Bose factors are
  more accurate near zero energy.
- **Parameter sweeps and state selection.** Reassigning lead or bath arrays
  updates subsequent compiled solves. Many-body builders use the supplied
  state labels in density-matrix accessors and state selection. Invalid
  spin-changing dot terms and undefined band-edge principal values report the
  offending input.

### Backends and examples

- `QMEQ_BACKEND=auto|python|cython` selects the backend.
  `qmeq.get_backend_status()` reports which implementation is active.
  Source builds support optional OpenMP. Apple Silicon wheels use serial
  compiled kernels.
- The Python RTD backend caches more special-function evaluations, and 2vN
  batches Hilbert transforms to reduce runtime.
- Seven [tutorial notebooks](examples/README.md) cover sequential transport
  through current noise. The test suite checks both backends against QmeQ 1.1
  reference data, analytic limits and exact non-interacting transport.

## [1.1] - 2021-06-04

### Added

- First-order approaches to describe electron-phonon coupling inside a quantum dot
  * Pauli (classical)
  * Lindblad
  * Redfield
  * First order von Neumann (1vN)

- Approaches to describe tunneling from metallic leads
  * Second order Real Time Diagramatic (RTD) approach

- Added BuilderManyBody class for dealing with many-body state input
- Support for Fock state removal when calculating quantum dot eigenstates

### Changed

- Refactored Approach classes:
  * Introduced separate Cython class
  * Introduced KernelHandler class for more convenient dealing with master equation matrix elements

### Fixed

- Add to a coulomb matrix element correctly when before it was not defined/used

### Removed

- Python 2.7 support

## [1.0] - 2017-07-13

### Added

- Quantum dot eigenstate calculations

- Approaches to describe tunneling from metallic leads
  * Pauli (classical)
  * Lindblad
  * Redfield
  * First order von Neumann (1vN)
  * Second order von Neumann (2vN)

[unreleased]: https://github.com/qmeq/qmeq/compare/v1.2.0rc1...HEAD
[1.2.0rc1]: https://github.com/qmeq/qmeq/compare/1.1...v1.2.0rc1
[1.1]: https://github.com/gedaskir/qmeq/releases/tag/1.1
[1.0]: https://github.com/gedaskir/qmeq/releases/tag/1.0
