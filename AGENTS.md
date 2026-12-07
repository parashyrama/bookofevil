# Repository Guidelines

## Project Structure

This repository currently has no tracked project files or established source layout. As the project grows, keep application code, tests, and static assets in clearly named directories such as `src/`, `tests/`, and `assets/`. Keep configuration and documentation at the repository root or in a dedicated `docs/` directory. Update this guide when the actual layout is established.

## Build, Test, and Development

No build system, runtime, or test framework is configured yet, so there are no repository-specific commands to run. When adding one, document the canonical setup, local run, and test commands here and in the project README. Prefer reproducible, non-interactive commands that work from the repository root.

## Coding Style and Naming

Follow the conventions of the language and framework introduced by the project. Use consistent indentation and descriptive names. Use `PascalCase` for types, `camelCase` for variables and functions, and `kebab-case` for standalone asset and documentation filenames unless the chosen ecosystem specifies otherwise. Add a formatter or linter only when it fits the project stack, and make its invocation explicit in the documentation.

## Testing Guidelines

No tests or testing tools are present. Add tests alongside the project’s chosen test framework, using names that describe the behavior under test (for example, `*.test.js` or `test_<feature>.py`). Run the relevant test command before submitting changes and include new coverage for behavior changes and bug fixes.

## Commits and Pull Requests

Git history is unavailable in this directory, so no existing commit-message convention can be inferred. Write concise commit subjects in the imperative (for example, `Add input validation`). Pull requests should explain the change and its motivation, identify tests run, link related work when applicable, and include screenshots for visible UI changes.

## Configuration and Secrets

Do not commit credentials, private keys, or local environment files. Provide safe example configuration with placeholder values and document required settings when the application configuration is introduced.
