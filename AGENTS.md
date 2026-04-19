# AGENTS.md

This file provides guidance to agents when working with code in this repository.

## Project Status

This is a new/empty repository with no existing code or configuration files.

## Coding Standards

**CRITICAL**: This project follows strict Python coding standards defined in `.bob/rules/coding-style.md`:

- Line length: 120 characters (not PEP 8's 80)
- Modern type hints: Use `list[str]`, `dict[str, int]`, `X | None` (not `List`, `Dict`, `Optional`)
- Import organization: No blank lines between sections (managed by isort)
- Tools: ruff (replaces black/flake8/isort), mypy, bandit
- Python 3.12+ required with modern syntax

## Getting Started

When code is added to this repository, update this file with:

- Non-obvious build/test/lint commands (if they differ from standard practices)
- Project-specific code patterns discovered by reading the codebase
- Custom utilities or conventions that aren't evident from file structure
- Critical gotchas or hidden requirements

Remember: Only include information that would surprise an experienced developer or prevent mistakes.
