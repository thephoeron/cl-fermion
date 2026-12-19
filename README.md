# cl-fermion

A planned portable library of fermion-to-qubit mappings and second-quantized
Hamiltonians for Common Lisp. It builds fermionic operators (creation and
annihilation operators, normal ordering, Majorana form), maps them to
weighted sums of Pauli strings with the Jordan–Wigner, parity and
Bravyi–Kitaev mappings, reads molecular integrals from FCIDUMP files and
builds Fermi–Hubbard models, checks small systems by exact diagonalization,
and writes the result as Quil `PAULI-SUM` gates and Trotter circuits. It is
pure ANSI Common Lisp with no dependencies, so quilc, qvm, open-blackfire
and other quantum computing code in Lisp can get a molecule's qubit
Hamiltonian without a Python step.

**Status: pitch only. No code yet.** The pitch is the starting point for
building the library later with Claude Code.

- [PITCH.md](PITCH.md): the approved pitch, with the design, scope,
  portability approach and assumptions.
- [BUILD-PLAN.md](BUILD-PLAN.md): the implementation plan as milestones,
  features and tasks.
- [SURVEY.md](SURVEY.md): the novelty survey (metadata only) of prior art
  in Common Lisp and other languages.

## About this library

The pitch, survey and build plan were written by Claude (Anthropic).
"the Phoeron" Colin J.E. Lupton <thephoeron@protonmail.com> approved the
idea and maintains the project.

## License

MIT. See [LICENSE](LICENSE).
