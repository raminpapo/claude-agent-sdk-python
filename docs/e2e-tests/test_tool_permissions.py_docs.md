# Documentation: test_tool_permissions.py

## File Metadata
- **Path:** `e2e-tests/test_tool_permissions.py`
- **Extension:** `.py`
- **Size:** 1,430 bytes
- **Lines:** 43
- **Words:** 116

## Overview

Python source file for the claude-agent-sdk-python project.

**Module Description:**
End-to-end tests for tool permission callbacks with real Claude API calls.

**Functions/Methods:** test_permission_callback_gets_called, permission_callback

**Dependencies:**
- `import pytest`
- `from claude_agent_sdk import (`

## Source Code

```py
"""End-to-end tests for tool permission callbacks with real Claude API calls."""

import pytest

from claude_agent_sdk import (
    ClaudeAgentOptions,
    ClaudeSDKClient,
    PermissionResultAllow,
    PermissionResultDeny,
    ToolPermissionContext,
)


@pytest.mark.e2e
@pytest.mark.asyncio
async def test_permission_callback_gets_called():
    """Test that can_use_tool callback gets invoked."""
    callback_invocations = []
    
    async def permission_callback(
        tool_name: str,
        input_data: dict,
        context: ToolPermissionContext
    ) -> PermissionResultAllow | PermissionResultDeny:
        """Track callback invocation."""
        print(f"Permission callback called for: {tool_name}, input: {input_data}")
        callback_invocations.append(tool_name)
        return PermissionResultAllow()
    
    options = ClaudeAgentOptions(
        can_use_tool=permission_callback,
    )
    
    async with ClaudeSDKClient(options=options) as client:
        await client.query("Write 'hello world' to /tmp/test.txt")
        
        async for message in client.receive_response():
            print(f"Got message: {message}")
            pass  # Just consume messages
    
    print(f'Callback invocations: {callback_invocations}')
    # Verify callback was invoked
    assert "Write" in callback_invocations, f"can_use_tool callback should have been invoked for Write tool, got: {callback_invocations}"
```

## Related Files

- [README.md](README.md_docs.md)
- [conftest.py](conftest.py_docs.md)
- [test_agents_and_settings.py](test_agents_and_settings.py_docs.md)
- [test_dynamic_control.py](test_dynamic_control.py_docs.md)
- [test_hooks.py](test_hooks.py_docs.md)
- [test_include_partial_messages.py](test_include_partial_messages.py_docs.md)
- [test_sdk_mcp_tools.py](test_sdk_mcp_tools.py_docs.md)
- [test_stderr_callback.py](test_stderr_callback.py_docs.md)
- [test_structured_output.py](test_structured_output.py_docs.md)

