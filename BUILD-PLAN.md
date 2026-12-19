# cl-fermion build plan

This is the implementation plan from [PITCH.md](PITCH.md), laid out as a
hierarchy three levels deep:

1. **Milestones** (`M1`, `M2`, ...): each becomes a GitHub milestone.
2. **Features** (`F1.1`, `F1.2`, ...): each becomes an issue in its milestone.
3. **Tasks** (the bullets under a feature): each becomes a sub-issue of
   that feature's issue. A feature with only one task stays a single issue,
   with no sub-issue.

Each milestone starts only after Colin approves it, as the pitch says. The
novelty survey is done; see [SURVEY.md](SURVEY.md). This plan covers v0.1;
the pitch's "Roadmap after v0.1" lists what comes later.

Every feature's tests use cl-falsify and follow the same evidence standard as
Colin's other public libraries: every exported symbol tested, branch coverage
measured on SBCL with sb-cover, and each test shown able to fail.

## Open decisions

These are Colin's to make. None of them is decided by this plan. Each comes
from the pitch's "Assumptions" section, where the pitch states its lean.

- **D1, the name** (before M1): `cl-fermion` is a working name; the pitch
  also offers `cl-qchem` and `cl-second-quantization`.
- **D2, the default spin-orbital order** (before M5): the pitch leans to
  interleaved order (α, β, α, β, ...), believed to be OpenFermion's default
  (unchecked); the order is a keyword argument either way.
- **D3, FCIDUMP coverage** (before M5): the pitch assumes one reader serves
  the files PySCF, Psi4 and Molpro write; sample files from each are needed
  to confirm it.
- **D4, the eigensolver's reach** (before M6): the pitch leans to a pure-CL
  Jacobi solver up to about 10 qubits, for tests and examples only.
- **D5, Quil text output** (before M7): the pitch leans to writing Quil
  text with no quilc dependency, and checking the sign convention of
  quilc's `PAULI-SUM` gates in quilc's source first.

## M1. Skeleton

### F1.1 System, packages and conditions

- Add `cl-fermion.asd` with the `cl-fermion` and `cl-fermion/quil` systems,
  Claude as `:author`, Colin as `:maintainer`, the MIT licence and a SemVer
  version.
- Define the packages for Pauli strings and qubit operators, fermionic
  operators, mappings, Hamiltonians, diagonalization and output, and a
  top-level package.
- Define the library's condition hierarchy.

### F1.2 Test harness

- Set up the `cl-fermion-tests` system on cl-falsify and a test runner that
  exits non-zero on failure.
- Add the sb-cover branch-coverage script.

### F1.3 Continuous integration

- Add a GitHub Actions workflow on Linux for the seven Lisps Colin's other
  libraries use (SBCL, CCL, ECL, ABCL, Clasp, CLISP, CMUCL), with only SBCL
  required to pass and every result visible.
- List each implementation, version and result in the README.

## M2. Pauli strings and qubit operators

### F2.1 Pauli strings

- Represent a Pauli string as X bits, Z bits and a phase in {1, i, −1, −i},
  using integers of any length.
- Multiply Pauli strings with `logxor`, correcting the phase with
  `logcount`.
- Test the Pauli group's multiplication table and associativity as
  cl-falsify properties over random strings.

### F2.2 Qubit operators

- Represent a qubit operator as a hash table from Pauli strings to
  coefficients of any CL number type.
- Addition, multiplication and scaling (`op+`, `op*`).
- Simplification that drops terms below a tolerance.
- `commutes-p` and Hermitian conjugation, with the commutation rule as a
  property test.
- Printing in the usual `0.17 [Z0 Z1]` style.

## M3. Fermionic operators

### F3.1 Terms and arithmetic

- Represent terms as products of ladder operators on numbered
  spin-orbitals, in a hash table keyed by the term.
- Addition, multiplication and Hermitian conjugation, with
  (AB)† = B†A† as a property test.

### F3.2 Normal ordering

- Normal ordering with the anticommutation signs and the delta terms
  {aₚ, a†_q} = δₚ_q.
- Commutators and anticommutators.
- Property tests: the canonical anticommutation relations, and normal
  ordering idempotent and value-preserving.

### F3.3 Majorana form

- Rewrite every ladder operator as γ₂ₚ and γ₂ₚ₊₁, with
  aₚ = (γ₂ₚ + iγ₂ₚ₊₁)/2.

### F3.4 Built-in operators

- Number, Sᶻ and S² operators.
- Particle-number and spin sectors.

## M4. Mappings

### F4.1 Shared mapping function

- Define a mapping as a table of the Pauli string each Majorana operator
  maps to.
- Map any fermionic operator by multiplying out those images.
- Check every mapping the same way: images anticommute pairwise and square
  to the identity, and the map is a homomorphism, for every size up to 16
  modes.

### F4.2 Jordan–Wigner and parity

- The Jordan–Wigner table.
- The parity table.

### F4.3 Bravyi–Kitaev

- Check the Seeley, Richard and Love construction against the paper
  (arXiv:1208.5986) for numbers of modes that aren't powers of two.
- Compute the update, parity and remainder sets from a Fenwick-tree layout,
  for any number of modes.
- Test against Seeley, Richard and Love's 4-mode examples.

### F4.4 Hartree–Fock reference states

- The Hartree–Fock reference state (the first *N* spin-orbitals occupied) as
  a qubit bit-string under each mapping.

## M5. Hamiltonians

### F5.1 FCIDUMP reader

- Parse the namelist header (`NORB`, `NELEC`, `MS2`, `ORBSYM`, `ISYM`).
- Parse the integral lines with the format's index conventions for
  one-electron integrals and the core energy.
- Parse numbers directly, Fortran `D` exponents included, without calling
  `read`.
- Test on sample files from PySCF, Psi4 and Molpro (D3).

### F5.2 Integrals to Hamiltonian

- Build H = E_core + Σ hₚ_q a†ₚ a_q + ½ Σ ⟨pq|rs⟩ a†ₚ a†_q a_s a_r from
  real orbitals with the 8-fold permutational symmetry.
- Convert chemists' notation to physicists' notation and spatial orbitals
  to spin-orbitals in one documented function, with the spin-orbital order
  as a keyword argument (D2).
- Test H₂ in a minimal basis from Table III of Seeley, Richard and Love,
  compared term by term with their Bravyi–Kitaev and Jordan–Wigner
  Hamiltonians.

### F5.3 Model Hamiltonians

- The Fermi–Hubbard model on a chain or a rectangular grid, with or without
  periodic boundaries.
- Spinless fermions with nearest-neighbour hopping.

## M6. Exact diagonalization

### F6.1 Eigensolver

- A dense Hermitian eigensolver in pure CL (cyclic Jacobi), up to about 10
  qubits (D4), with its tolerance as an argument.
- Restriction to a particle-number sector.

### F6.2 Spectrum checks

- Test that all three mappings give the same spectrum for random small
  Hamiltonians and for H₂.
- Check H₂'s published ground-state energy against a source, then test
  against it.

## M7. Output

### F7.1 Quil Pauli sums

- Check the sign convention of quilc's `PAULI-SUM` gates in quilc's source
  (D5).
- Write a qubit operator as `DEFGATE NAME(%t) q0 q1 ... AS PAULI-SUM:` text
  in the `cl-fermion/quil` system.
- Test that the Quil text parses back into the same operator.

### F7.2 Trotter circuits

- Write a first-order Trotter circuit (basis changes, CNOT ladders and RZ
  rotations) as plain Quil.
- Test on small cases that the circuit's unitary matches exp(−iHt) to first
  order, using the M6 tools.

### F7.3 Optional protocol-phi system

- Check protocol-phi's gate set against what a Trotter step needs (rotations
  about Z in particular).
- If it fits, add a separate system that emits protocol-phi circuits.

## M8. Documentation and first release

### F8.1 Documentation

- README with an end-to-end H₂ example (FCIDUMP to Bravyi–Kitaev to Quil)
  and an "About this library" section crediting Claude as author and Colin
  as maintainer.
- API reference for every exported symbol.
- CHANGELOG.

### F8.2 Release readiness

- Confirm full branch coverage, or list each branch not reached with the
  reason.
- Set the release version to 0.1.0 by SemVer. Colin makes the tag.
