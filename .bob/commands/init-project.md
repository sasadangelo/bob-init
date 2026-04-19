# Command: init-project

Description: Initialize a new Python project following project standards

## Usage

```
/init-project <project_name>
```

Where `<project_name>` is the name of your project (use snake_case, e.g., `my_awesome_project`)

## Task

Initialize a new Python project in the current directory by following **ALL** requirements defined in:

1. **`.bob/rules/python-project-init.md`** - Complete project structure, files, and initialization steps
2. **`.bob/rules/coding-style.md`** - Coding standards to apply to all generated code

## Requirements

- Read and follow **every detail** from `.bob/rules/python-project-init.md`
- Apply **all coding standards** from `.bob/rules/coding-style.md` to generated code
- Use the provided `<project_name>` (in snake_case) throughout the project
- Create **complete, working files** (not placeholders or TODO comments)
- After creation, provide setup instructions and verification commands

## Important

All specifications are in the referenced rule files. Do not deviate from them.
