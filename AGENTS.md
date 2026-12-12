# Project instructions

Before starting work in this repository, you must load and review `~/git/repository-agent-instructions/AGENTS.md` in full and follow its instructions.

For any request that creates, inspects, or modifies a home design, read and follow `skills/home-design/SKILL.md` before acting. Use the guarded transaction script for existing designs and treat generated IFC, GLB, resolved JSON, manifests, diagnostics, and build metadata as disposable outputs.

## Design validation and test scope

Maintain design-specific repository regression tests only for public reference JSON models in `examples/`. Validate custom designs through the supported validation, guarded-transaction, build, inspection, and diagnostic workflows; leave repository tests, fixtures, and snapshots unchanged.

When separately authorized to develop engine features or fix engine defects, add general regression coverage using public examples or minimal synthetic fixtures. Keep private design files, their generated outputs, and project-specific requirements outside the repository test suite. If custom design work reveals an engine limitation that requires implementation changes, explain the limitation and obtain authorization for that development work before changing code or tests.

## Documentation rules

- Collect proposed features and future development work in the root `TODO.md` file.
- Use public, repository-contained or generic examples and references suitable for distribution with the project. Keep private design context confined to its private project materials.

## Special handling of the `design` directory

The `design` directory in the repository root is ignored by .gitignore

Reserve `design/` for custom model builds by end users. Place new custom builds here unless the user specifies otherwise. If the user maintains this directory as a separate Git repository, apply the shared Git index and working tree rules to that repository independently.
