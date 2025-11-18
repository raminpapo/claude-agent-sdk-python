# Documentation: test_stderr_callback.py

## File Metadata
- **Path:** `e2e-tests/test_stderr_callback.py`
- **Extension:** `.py`
- **Size:** 1,531 bytes
- **Lines:** 49
- **Words:** 167

## Overview

Python source file for the claude-agent-sdk-python project.

**Module Description:**
End-to-end test for stderr callback functionality.

**Functions/Methods:** test_stderr_callback_captures_debug_output, capture_stderr, test_stderr_callback_without_debug, capture_stderr

**Dependencies:**
- `import pytest`
- `from claude_agent_sdk import ClaudeAgentOptions, query`

## Source Code

```py
"""End-to-end test for stderr callback functionality."""

import pytest

from claude_agent_sdk import ClaudeAgentOptions, query


@pytest.mark.e2e
@pytest.mark.asyncio
async def test_stderr_callback_captures_debug_output():
    """Test that stderr callback receives debug output when enabled."""
    stderr_lines = []

    def capture_stderr(line: str):
        stderr_lines.append(line)

    # Enable debug mode to generate stderr output
    options = ClaudeAgentOptions(
        stderr=capture_stderr,
        extra_args={"debug-to-stderr": None}
    )

    # Run a simple query
    async for _ in query(prompt="What is 1+1?", options=options):
        pass  # Just consume messages

    # Verify we captured debug output
    assert len(stderr_lines) > 0, "Should capture stderr output with debug enabled"
    assert any("[DEBUG]" in line for line in stderr_lines), "Should contain DEBUG messages"


@pytest.mark.e2e
@pytest.mark.asyncio
async def test_stderr_callback_without_debug():
    """Test that stderr callback works but receives no output without debug mode."""
    stderr_lines = []

    def capture_stderr(line: str):
        stderr_lines.append(line)

    # No debug mode enabled
    options = ClaudeAgentOptions(stderr=capture_stderr)

    # Run a simple query
    async for _ in query(prompt="What is 1+1?", options=options):
        pass  # Just consume messages

    # Should work but capture minimal/no output without debug
    assert len(stderr_lines) == 0, "Should not capture stderr output without debug mode"
```

## Related Files

- [README.md](README.md_docs.md)
- [conftest.py](conftest.py_docs.md)
- [test_agents_and_settings.py](test_agents_and_settings.py_docs.md)
- [test_dynamic_control.py](test_dynamic_control.py_docs.md)
- [test_hooks.py](test_hooks.py_docs.md)
- [test_include_partial_messages.py](test_include_partial_messages.py_docs.md)
- [test_sdk_mcp_tools.py](test_sdk_mcp_tools.py_docs.md)
- [test_structured_output.py](test_structured_output.py_docs.md)
- [test_tool_permissions.py](test_tool_permissions.py_docs.md)

