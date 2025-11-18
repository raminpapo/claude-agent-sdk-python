# Documentation: conftest.py

## File Metadata
- **Path:** `e2e-tests/conftest.py`
- **Extension:** `.py`
- **Size:** 775 bytes
- **Lines:** 30
- **Words:** 76

## Overview

Python source file for the claude-agent-sdk-python project.

**Module Description:**
Pytest configuration for e2e tests.

**Functions/Methods:** api_key, event_loop_policy, pytest_configure

**Dependencies:**
- `import os`
- `import pytest`

## Source Code

```py
"""Pytest configuration for e2e tests."""

import os

import pytest


@pytest.fixture(scope="session")
def api_key():
    """Ensure ANTHROPIC_API_KEY is set for e2e tests."""
    key = os.environ.get("ANTHROPIC_API_KEY")
    if not key:
        pytest.fail(
            "ANTHROPIC_API_KEY environment variable is required for e2e tests. "
            "Set it before running: export ANTHROPIC_API_KEY=your-key-here"
        )
    return key


@pytest.fixture(scope="session")
def event_loop_policy():
    """Use the default event loop policy for all async tests."""
    import asyncio

    return asyncio.get_event_loop_policy()


def pytest_configure(config):
    """Add e2e marker."""
    config.addinivalue_line("markers", "e2e: marks tests as e2e tests requiring API key")
```

## Related Files

- [README.md](README.md_docs.md)
- [test_agents_and_settings.py](test_agents_and_settings.py_docs.md)
- [test_dynamic_control.py](test_dynamic_control.py_docs.md)
- [test_hooks.py](test_hooks.py_docs.md)
- [test_include_partial_messages.py](test_include_partial_messages.py_docs.md)
- [test_sdk_mcp_tools.py](test_sdk_mcp_tools.py_docs.md)
- [test_stderr_callback.py](test_stderr_callback.py_docs.md)
- [test_structured_output.py](test_structured_output.py_docs.md)
- [test_tool_permissions.py](test_tool_permissions.py_docs.md)

