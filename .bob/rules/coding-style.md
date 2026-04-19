# Python Coding Style Guide

This document outlines the coding standards and conventions used in the TLS Sales Leads Generation project.

## General Principles

- Follow PEP 8 conventions with project-specific modifications
- Write clean, readable, and maintainable code
- Use modern Python 3.12+ features and syntax
- Prioritize code clarity over cleverness

## Line Length

- **Maximum line length: 120 characters** (not the PEP 8 default of 80)
- This applies to all code, comments, and docstrings

## Type Hints

### Modern Type Syntax (Python 3.10+)

**Always use modern type hint syntax:**

✅ **DO:**

```python
def process_data(items: list[str]) -> dict[str, int]:
    pass

def get_user(user_id: int | None) -> tuple[str, int]:
    pass

def merge_configs(base: dict[str, Any], override: dict[str, Any]) -> dict[str, Any]:
    pass
```

❌ **DON'T:**

```python
from typing import List, Dict, Tuple, Union, Optional

def process_data(items: List[str]) -> Dict[str, int]:
    pass

def get_user(user_id: Optional[int]) -> Tuple[str, int]:
    pass

def merge_configs(base: Dict[str, Any], override: Dict[str, Any]) -> Dict[str, Any]:
    pass
```

### Type Hint Guidelines

- Use `list`, `dict`, `tuple`, `set` instead of `List`, `Dict`, `Tuple`, `Set`
- Use `|` for union types instead of `Union`
- Use `X | None` instead of `Optional[X]`
- Always include return type hints (use `-> None` for functions that don't return a value)
- Use `Any` from `typing` when type is truly dynamic
- Use `Sequence` for read-only sequences when appropriate

### Example from Project

```python
def _merge_lead_with_evaluation(
    self, lead_dto: CSPLead, evaluations_map: dict[tuple[int | None, str], CSPEvaluation]
) -> CSPLeadWithEvaluation:
    """Merge a CSP lead with its evaluation data."""
    pass

def _get_scan_type(self, scan_id: int | None) -> str:
    """Determine the scan type for the given scan ID."""
    pass
```

## Import Organization

### Import Order (managed by isort)

Imports are automatically organized by `isort` with the following sections:

1. **FUTURE** - Future imports
2. **STDLIB** - Standard library imports
3. **THIRDPARTY** - Third-party library imports
4. **FIRSTPARTY** - First-party (project) imports
5. **LOCALFOLDER** - Local folder imports

**No blank lines between sections** (`lines_between_sections = 0`)

### Import Style

```python
# Standard library
import os
from datetime import datetime
from typing import Any, Sequence

# Third-party
import pandas as pd
from sqlalchemy import text
from sqlalchemy.engine import Row

# Project imports
from core.libraries.log import setup_logger
from core.database.services.csp_db_service import CSPDBService
from slg_api.dtos import CSPLeadsResponse, CSPLeadWithEvaluation
```

## Code Formatting

### Automated Formatting Tools

The project uses the following tools for automatic code formatting:

- **black**: Primary code formatter (line length: 120)
- **isort**: Import sorting (compatible with black profile)
- **flake8**: Linting and style checking

### Pre-commit Hooks

All code must pass pre-commit checks before committing:

```yaml
- flake8 (with custom config)
- isort (black profile)
- detect-secrets (IBM security scanning)
```

### Flake8 Configuration

```ini
[flake8]
max-line-length = 120
exclude = .venv,venv
extend-ignore = E203, W503
```

**Ignored rules:**

- `E203`: Whitespace before ':' (conflicts with black)
- `W503`: Line break before binary operator (outdated PEP 8 rule)

## Docstrings

### Style

Use Google-style docstrings with clear descriptions:

```python
def process_report(self, df: pd.DataFrame, scan_job_id: int) -> pd.DataFrame:
    """
    Process and evaluate a report dataframe.

    Args:
        df: Input dataframe containing report data
        scan_job_id: ID of the scan job

    Returns:
        Processed dataframe with evaluation results
    """
    pass
```

### Module Docstrings

Every module should have a docstring:

```python
# *******************************************************************************
# IBM Confidential
# © Copyright IBM Corp. 2022,2026
# ******************************************************************************/
"""
Service for retrieving leads data from the database
"""
```

## Class and Function Conventions

### Class Structure

```python
class MyService:
    """Service description."""

    def __init__(self) -> None:
        self._logger = setup_logger(name=self.__class__.__name__)
        self._private_attribute = value

    def public_method(self, param: str) -> int:
        """Public method description."""
        pass

    def _private_method(self) -> None:
        """Private method description."""
        pass
```

### Naming Conventions

- **Classes**: `PascalCase` (e.g., `CSPLeadsService`, `DecisionFlowService`)
- **Functions/Methods**: `snake_case` (e.g., `process_report`, `get_scan_type`)
- **Private methods/attributes**: Prefix with `_` (e.g., `_logger`, `_private_method`)
- **Constants**: `UPPER_SNAKE_CASE` (e.g., `SLG_ENV_FILE`, `MAX_RETRIES`)
- **Variables**: `snake_case` (e.g., `scan_job_id`, `temp_dir`)

## File Organization

### Module Structure

```
module_name/
├── __init__.py          # Public API exports
├── dtos/                # Data Transfer Objects
│   ├── __init__.py
│   └── model.py
├── services/            # Business logic
│   ├── __init__.py
│   └── service.py
└── clients/             # External integrations
    ├── __init__.py
    └── client.py
```

### **init**.py Files

Always use explicit `__all__` exports:

```python
from .model import Model1, Model2
from .service import Service1

__all__ = [
    "Model1",
    "Model2",
    "Service1",
]
```

## Best Practices

### Type Safety

- Always use type hints for function parameters and return values
- Use `mypy` for static type checking
- Prefer explicit types over implicit `Any` when possible

### Error Handling

```python
try:
    result = risky_operation()
except SpecificException as e:
    self._logger.error(f"Operation failed: {e}")
    raise
```

### Logging

Use the project's logger setup:

```python
from core.libraries.log import setup_logger

class MyClass:
    def __init__(self) -> None:
        self._logger = setup_logger(self.__class__.__name__)

    def process(self) -> None:
        self._logger.info("Processing started")
        self._logger.error("An error occurred")
```

### F-strings

Prefer f-strings for string formatting:

```python
# Good
message = f"Processing {count} items for user {user_id}"

# Avoid
message = "Processing {} items for user {}".format(count, user_id)
message = "Processing %s items for user %s" % (count, user_id)
```

## Python Version

- **Minimum Python version: 3.12**
- Use modern Python features available in 3.12+
- Leverage pattern matching, structural pattern matching, and other recent features when appropriate

## Dependencies Management

- Use `uv` for dependency management
- Keep dependencies up to date
- Separate production and development dependencies in `pyproject.toml`
