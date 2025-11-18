# Documentation: stderr_callback_example.py

## File Metadata
- **Path:** `examples/stderr_callback_example.py`
- **Extension:** `.py`
- **Size:** 1,304 bytes
- **Lines:** 44
- **Words:** 128

## Overview

Python source file for the claude-agent-sdk-python project.

**Module Description:**
Simple example demonstrating stderr callback for capturing CLI debug output.

**Functions/Methods:** main, stderr_callback

**Dependencies:**
- `import asyncio`
- `from claude_agent_sdk import ClaudeAgentOptions, query`

## Source Code

```py
"""Simple example demonstrating stderr callback for capturing CLI debug output."""

import asyncio

from claude_agent_sdk import ClaudeAgentOptions, query


async def main():
    """Capture stderr output from the CLI using a callback."""

    # Collect stderr messages
    stderr_messages = []

    def stderr_callback(message: str):
        """Callback that receives each line of stderr output."""
        stderr_messages.append(message)
        # Optionally print specific messages
        if "[ERROR]" in message:
            print(f"Error detected: {message}")

    # Create options with stderr callback and enable debug mode
    options = ClaudeAgentOptions(
        stderr=stderr_callback,
        extra_args={"debug-to-stderr": None}  # Enable debug output
    )

    # Run a query
    print("Running query with stderr capture...")
    async for message in query(
        prompt="What is 2+2?",
        options=options
    ):
        if hasattr(message, 'content'):
            if isinstance(message.content, str):
                print(f"Response: {message.content}")

    # Show what we captured
    print(f"\nCaptured {len(stderr_messages)} stderr lines")
    if stderr_messages:
        print("First stderr line:", stderr_messages[0][:100])


if __name__ == "__main__":
    asyncio.run(main())
```

## Related Files

- [agents.py](agents.py_docs.md)
- [hooks.py](hooks.py_docs.md)
- [include_partial_messages.py](include_partial_messages.py_docs.md)
- [max_budget_usd.py](max_budget_usd.py_docs.md)
- [mcp_calculator.py](mcp_calculator.py_docs.md)
- [plugin_example.py](plugin_example.py_docs.md)
- [quick_start.py](quick_start.py_docs.md)
- [setting_sources.py](setting_sources.py_docs.md)
- [streaming_mode.py](streaming_mode.py_docs.md)
- [streaming_mode_ipython.py](streaming_mode_ipython.py_docs.md)

