# AGENTS.md

Agent guidelines for the `create_module` project - a Python utility for generating Lua module files for HPC clusters using Lmod.

## Project Overview

This is a single-file Python 3 script that generates Lua module files for manually installed applications on HPC clusters. It uses a template system and interactive or CLI-based input.

## Build/Lint/Test Commands

### Running the Script

```bash
# Interactive mode
python3 create_module.py

# CLI mode with all arguments
python3 create_module.py -n <name> -v <version> -d <description> -u <url>

# With optional flags
python3 create_module.py -n samtools -v 1.20 -d "Tools for manipulating SAM/BAM files" -u "https://www.htslib.org" --edit
```

### Linting and Type Checking

No project-specific linting tools are configured. Use standard Python tools:

```bash
# Check syntax and basic issues
python3 -m py_compile create_module.py

# Run flake8 (if installed)
python3 -m flake8 create_module.py --max-line-length=100

# Run pylint (if installed)
python3 -m pylint create_module.py

# Type checking with mypy (if installed)
python3 -m mypy create_module.py
```

### Testing

No test framework is currently configured. When adding tests:

```bash
# Run all tests with pytest
python3 -m pytest tests/ -v

# Run a single test file
python3 -m pytest tests/test_create_module.py -v

# Run a single test function
python3 -m pytest tests/test_create_module.py::test_function_name -v
```

## Code Style Guidelines

### Imports

- Use standard library imports only (no external dependencies required)
- Group imports in this order, separated by blank lines:
  1. Standard library imports (alphabetically)
  2. Third-party imports (if any)
  3. Local imports (if any)

```python
import argparse
import getpass
import json
import os
import pwd
import subprocess
import sys
import textwrap
from datetime import datetime
```

### Formatting

- **Indentation**: 4 spaces (no tabs)
- **Line length**: Max 100 characters for code; template text wrapped at 78 characters
- **Blank lines**: 
  - Two blank lines before class definitions
  - One blank line between methods
  - One blank line between logical sections within functions
- **Quotes**: Prefer double quotes for strings, single quotes for dict keys or when containing double quotes

### Naming Conventions

| Type | Convention | Example |
|------|------------|---------|
| Modules | snake_case | `create_module.py` |
| Classes | PascalCase | `ModuleInfo` |
| Functions | snake_case | `get_user_details()` |
| Variables | snake_case | `module_info`, `output_dir` |
| Constants | UPPER_SNAKE_CASE | Not currently used |
| CLI arguments | lowercase with hyphens | `--output-dir` |
| Template placeholders | lowercase in braces | `{{name}}`, `{{version}}` |

### Type Hints

This project does not currently use type hints. When adding them:

```python
from typing import Optional, Tuple, List

def get_user_details(
    username: Optional[str] = None,
    privileged_users: Optional[List[str]] = None
) -> Tuple[str, str]:
    ...
```

### Error Handling

- Print errors to stderr: `print("Error message", file=sys.stderr)`
- Exit with non-zero status: `sys.exit(1)`
- Use specific exception types when catching
- Provide helpful error messages with context

```python
try:
    user_info = pwd.getpwnam(asurite)
except KeyError:
    print(f"Error: User '{asurite}' not found.", file=sys.stderr)
    sys.exit(1)
```

### Function Documentation

Use docstrings for public functions:

```python
def get_user_details(username=None, privileged_users=None):
    """Gets username and full name, handling errors."""
    ...
```

### Classes

- Use simple data classes for structured data
- Initialize all attributes in `__init__`
- Keep classes focused on data storage

```python
class ModuleInfo:
    def __init__(self):
        self.name = ""
        self.version = ""
        self.desc = ""
        self.description = ""
        self.url = ""
        self.asurite = ""
        self.admin = ""
        self.date = datetime.today().strftime('%Y-%m-%d')
```

### String Formatting

- Use f-strings for string interpolation
- Use `str.format()` for template-style replacements
- Use `textwrap` for formatting long text blocks

### File Operations

- Always handle file I/O exceptions
- Use context managers (`with` statements) for file handling
- Check for file existence before operations when appropriate

```python
try:
    with open(file_path, "r") as template_file:
        template = template_file.read()
except FileNotFoundError:
    print(f"Error: Template file not found at '{file_path}'", file=sys.stderr)
    sys.exit(1)
```

### CLI Argument Handling

- Use `argparse` for command-line interfaces
- Provide help text for all arguments
- Support both CLI arguments and interactive input
- Set sensible defaults from config file

## Project Structure

```
create_module/
├── create_module.py    # Main script
├── config.json         # Configuration (output dir, domain, template path)
├── module.tmpl         # Lua module template file
├── LICENSE             # MIT License
└── README.md           # Project documentation
```

## Configuration

The `config.json` file contains:
- `output_dir`: Default directory for module files
- `domain`: Email domain for module creators
- `module_template`: Path to the Lua template file
- `editor`: Default editor for post-creation editing
- `privileged_users`: Users that should be prompted for personal username

## Output Files

Generated module files are Lua scripts for Lmod with:
- Header block with blame info, build date, and path
- Metadata definitions (name, version, description, URL)
- Environment variable settings
- Load-time user messages
