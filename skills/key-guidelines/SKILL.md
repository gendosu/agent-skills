---
name: key-guidelines
description: |
  Core development principles and standards for consistent, high-quality code.
  Automatically applies DRY, KISS, YAGNI, SOLID, TDD, and micro-commit methodologies.
---
## Key Guidelines (coding & documentation tasks)

- Follow **DRY / KISS / YAGNI / SOLID / SoC**
  - YAGNI note: Extract methods/functions only when there's a concrete need for reuse, not in anticipation of it
- **TDD Approach**: Use TDD methodology (Kent Beck style) to break down tasks during execution
- **Micro-commits**: One change per commit, strictly follow test-driven change cycles (Lucas Rocha's micro-commit methodology)
- **Code Quality**: Run linters and type checkers before committing
- Keep code comments to a minimum
  - When you do write one, include only information that cannot be recovered from the code
  - When changing code, remove existing comments related to the changed area that are clearly unnecessary
- What goes where:
  - Code: How
  - Test code: What
  - Commit log: Why
  - Code comments: Why not
- **Security**: Always follow security guidelines and scan for vulnerabilities
  - **Secure by Design**: build with security countermeasures in mind from the design stage, not bolted on afterward
  - Avoid **TOCTOU**: don't separate check from use; make them one atomic step (O_EXCL / fd-based ops / conditional UPDATE / unique constraint / row lock such as SELECT ... FOR UPDATE / compare-and-swap) instead of check-then-act. A transaction alone does not prevent it at the default isolation level
- **Documentation**: Keep technical documentation in `docs/` directory
- **Version Control**: Follow conventional commit messages and branching strategy

