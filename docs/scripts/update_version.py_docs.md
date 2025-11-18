# Documentation: update_version.py

## File Metadata
- **Path:** `scripts/update_version.py`
- **Extension:** `.py`
- **Size:** 1,263 bytes
- **Lines:** 49
- **Words:** 111

## Overview

Python source file for the claude-agent-sdk-python project.

**Module Description:**
Update version in pyproject.toml and __init__.py files.

**Functions/Methods:** update_version

**Dependencies:**
- `import sys`
- `import re`
- `from pathlib import Path`

## Source Code

```py
#!/usr/bin/env python3
"""Update version in pyproject.toml and __init__.py files."""

import sys
import re
from pathlib import Path


def update_version(new_version: str) -> None:
    """Update version in project files."""
    # Update pyproject.toml
    pyproject_path = Path("pyproject.toml")
    content = pyproject_path.read_text()

    # Only update the version field in [project] section
    content = re.sub(
        r'^version = "[^"]*"',
        f'version = "{new_version}"',
        content,
        count=1,
        flags=re.MULTILINE
    )

    pyproject_path.write_text(content)
    print(f"Updated pyproject.toml to version {new_version}")

    # Update _version.py
    version_path = Path("src/claude_agent_sdk/_version.py")
    content = version_path.read_text()

    # Only update __version__ assignment
    content = re.sub(
        r'^__version__ = "[^"]*"',
        f'__version__ = "{new_version}"',
        content,
        count=1,
        flags=re.MULTILINE
    )

    version_path.write_text(content)
    print(f"Updated _version.py to version {new_version}")


if __name__ == "__main__":
    if len(sys.argv) != 2:
        print("Usage: python scripts/update_version.py <version>")
        sys.exit(1)
    
    update_version(sys.argv[1])
```

## Related Files

- [generate_docs.py](generate_docs.py_docs.md)
- [initial-setup.sh](initial-setup.sh_docs.md)
- [pre-push](pre-push_docs.md)

