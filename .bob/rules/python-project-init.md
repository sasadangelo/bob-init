# Python Project Initialization Rules

This document defines the structure and requirements for initializing a new Python project.

## Project Requirements

### Python Version

- **Minimum Python version: 3.12**
- Create `.python-version` file with the exact version
- Use the latest 3.12 patch version of Python available.

### Package Manager

- **Use `uv` as the package manager**
- All dependencies managed through `pyproject.toml`

## Project Structure

```
project-name/
├── .python-version          # Python version specification
├── .secrets.baseline        # Detect-secrets baseline file
├── LICENSE                  # Project license
├── README.md               # Project documentation
├── pyproject.toml          # Project configuration and dependencies
├── .pre-commit-config.yaml # Pre-commit hooks configuration
├── src/
│   └── project_name/       # Main package (use snake_case)
│       ├── __init__.py
│       └── hello.py        # Example: Hello World implementation
└── tests/
    ├── __init__.py
    └── test_hello.py       # Example: pytest test for hello.py
```

## Required Files

### .python-version

Contains the Python version:

```
3.12.0
```

### LICENSE

Include an appropriate license file (e.g., MIT, Apache 2.0, etc.)

### README.md

Must follow this exact structure:

1. **Title and one-line introduction** - Project name as H1 with brief tagline
2. **Description** - Detailed project description and features
3. **Requirements** - Python version and package manager requirements
4. **Installation** - Step-by-step installation instructions including:
   - Cloning the repository
   - Installing dependencies with uv
   - Installing pre-commit hooks
5. **Usage** - Command examples only (no explanations in this section)
6. **Development** - Development workflow with subsections:
   - **Running Tests** - Test execution commands
   - **Code Quality** - Linting, type checking, and security scanning commands
   - **Pre-commit Hooks** - How to run pre-commit manually
7. **Project Structure** - Directory tree showing project layout
8. **License** - License information with link to LICENSE file

### pyproject.toml

Must include:

- Project metadata (name, version, description, authors)
- Python version requirement (>=3.12)
- Production dependencies (in `[project.dependencies]`)
- Development dependencies (in `[dependency-groups]` block)
- Tool configurations (ruff, mypy, pytest, etc.)

**Important**: Development dependencies must be defined in a `[dependency-groups]` block to be installable with `uv sync --dev`:

```toml
[dependency-groups]
dev = [
    "pytest>=8.0.0",
    "pytest-cov>=4.1.0",
    "ruff>=0.3.0",
    "mypy>=1.8.0",
    "bandit>=1.7.0",
    "detect-secrets>=1.5.0",
    "pre-commit>=3.6.0",
]
```

## Pre-commit Hooks

The project must use the following pre-commit hooks:

### Code Quality & Formatting

- **ruff** - Replaces flake8, black, and isort for linting and formatting

### Security & Type Checking

- **bandit** - Security vulnerability scanner
- **mypy** - Static type checker
- **detect-secrets** - Prevents committing secrets

### File Validation

- **pre-commit-hooks** (from pre-commit/pre-commit-hooks):
  - check-yaml
  - check-toml
  - check-json
  - check-ast
  - check-added-large-files
  - check-case-conflict
  - check-merge-conflict
  - end-of-file-fixer
  - trailing-whitespace

### Python Upgrades

- **pyupgrade** - Automatically upgrade Python syntax

### Formatting

- **prettier** - Format JSON, Markdown, and YAML files

### Text Cleanup

- **pre-commit-hooks** (from Lucas-C/pre-commit-hooks):
  - remove-tabs
  - forbid-crlf

## Example Implementation

### src/project_name/hello.py

```python
"""Simple Hello World module."""


def hello(name: str = "World") -> str:
    """
    Return a greeting message.

    Args:
        name: Name to greet (default: "World")

    Returns:
        Greeting message
    """
    return f"Hello, {name}!"


def main() -> None:
    """Main entry point."""
    print(hello())


if __name__ == "__main__":
    main()
```

### tests/test_hello.py

```python
"""Tests for hello module."""

import pytest
from project_name.hello import hello


def test_hello_default() -> None:
    """Test hello with default parameter."""
    assert hello() == "Hello, World!"


def test_hello_with_name() -> None:
    """Test hello with custom name."""
    assert hello("Alice") == "Hello, Alice!"


@pytest.mark.parametrize(
    "name,expected",
    [
        ("Bob", "Hello, Bob!"),
        ("Charlie", "Hello, Charlie!"),
        ("", "Hello, !"),
    ],
)
def test_hello_parametrized(name: str, expected: str) -> None:
    """Test hello with multiple inputs."""
    assert hello(name) == expected
```

## Dependencies

### Production Dependencies

Minimal set required for the application to run.

### Development Dependencies

Must include:

- **pytest** - Testing framework
- **pytest-cov** - Code coverage
- **ruff** - Linting and formatting
- **mypy** - Type checking
- **bandit** - Security scanning
- **detect-secrets** - Secret detection
- **pre-commit** - Git hooks framework

## Tool Configuration

### Ruff Configuration

Configure in `pyproject.toml`:

- Line length: 120
- Target Python version: py312
- Enable modern type hints
- Configure import sorting (replaces isort)

### Mypy Configuration

Configure in `pyproject.toml`:

- Strict mode enabled
- Disallow untyped definitions
- Check untyped definitions

### Pytest Configuration

Configure in `pyproject.toml`:

- Test path: `tests/`
- Coverage reporting
- Verbose output

## Initialization Steps

1. Create project directory structure
2. Initialize with `uv init`
3. Create `.python-version` file
4. Create `pyproject.toml` with all configurations
5. Create `LICENSE` file
6. Create `README.md`
7. Create `src/project_name/` directory with `__init__.py` and `hello.py`
8. Create `tests/` directory with `__init__.py` and `test_hello.py`
9. Set up `.pre-commit-config.yaml`
10. Sync dependencies: `uv sync --dev`
11. Generate secrets baseline: `uv run detect-secrets scan > .secrets.baseline`
12. Install pre-commit hooks: `uv run pre-commit install`
13. Run initial checks: `uv run pre-commit run --all-files`

## Verification

After initialization, verify:

- `uv run python --version` shows Python 3.12+
- `uv run pytest` runs tests successfully
- `uv run ruff check .` passes linting
- `uv run mypy src/` passes type checking
- `pre-commit run --all-files` passes all hooks
