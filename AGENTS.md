# Repository Guidelines

## Project Structure & Module Organization

This repository is currently empty. Keep the root directory limited to project metadata and entry-point documentation. As the project grows, place implementation code in `src/`, automated tests in `tests/`, and static resources in `assets/`. Mirror source paths in the test tree where practical; for example, test `src/parser/reader.*` in `tests/parser/reader_test.*`. Document any new top-level directory in the main `README.md`.

## Build, Test, and Development Commands

No build system, package manager, or test runner has been configured yet. When introducing one, provide a small, stable command set and document it in `README.md`. Prefer conventional commands that work from the repository root, such as:

- `make build` — produce distributable artifacts.
- `make test` — run the complete automated test suite.
- `make lint` — check formatting and static-analysis rules.
- `make dev` — start the local development workflow.

Do not commit generated output, dependency caches, or local environment files. Add them to `.gitignore` when the relevant tooling is introduced.

## Coding Style & Naming Conventions

Adopt the standard formatter and linter for the selected language, commit their configuration, and run them before review. Use spaces unless the language's canonical formatter requires otherwise. Prefer descriptive names: `snake_case` for files where ecosystem conventions allow, `PascalCase` for types, and verb-led names such as `loadConfig` for functions. Keep modules focused and avoid unrelated changes in the same patch.

## Testing Guidelines

Add tests with every behavior change and regression fix. Keep unit tests deterministic and independent of network services. Name tests according to the chosen framework and mirror the module under test. Once tooling exists, ensure the documented test command passes locally; establish coverage thresholds only after a baseline is measured.

## Commit & Pull Request Guidelines

There is no Git history from which to infer an existing convention. Use short, imperative commit subjects, for example `Add configuration loader`, and keep each commit logically scoped. Pull requests should explain the problem and solution, list validation performed, and link related issues. Include screenshots or terminal output for visible UI or CLI changes, and call out breaking changes or new configuration requirements explicitly.
