# Documentation: include_partial_messages.py

## File Metadata
- **Path:** `examples/include_partial_messages.py`
- **Extension:** `.py`
- **Size:** 1,669 bytes
- **Lines:** 63
- **Words:** 186

## Overview

Python source file for the claude-agent-sdk-python project.

**Module Description:**
Example of using the "include_partial_messages" option to stream partial messages
from Claude Code SDK.

This feature allows you to receive stream events that contain incremental
updates as Claude generates responses. This is useful for:
- Building real-time UIs that show text as it's being generated
- Monitoring tool use progress
- Getting early results before the full response is complete

Note: Partial message streaming requires the CLI to support it, and the
messages will include StreamEvent messages interspersed with regular messages.

**Functions/Methods:** main

**Dependencies:**
- `import asyncio`
- `from claude_agent_sdk import ClaudeSDKClient`
- `from claude_agent_sdk.types import (`

## Source Code

```py
#!/usr/bin/env python3
"""
Example of using the "include_partial_messages" option to stream partial messages
from Claude Code SDK.

This feature allows you to receive stream events that contain incremental
updates as Claude generates responses. This is useful for:
- Building real-time UIs that show text as it's being generated
- Monitoring tool use progress
- Getting early results before the full response is complete

Note: Partial message streaming requires the CLI to support it, and the
messages will include StreamEvent messages interspersed with regular messages.
"""

import asyncio
from claude_agent_sdk import ClaudeSDKClient
from claude_agent_sdk.types import (
    ClaudeAgentOptions,
    StreamEvent,
    AssistantMessage,
    UserMessage,
    SystemMessage,
    ResultMessage,
)


async def main():
    # Enable partial message streaming
    options = ClaudeAgentOptions(
        include_partial_messages=True,
        model="claude-sonnet-4-5",
        max_turns=2,
        env={
            "MAX_THINKING_TOKENS": "8000",
        },
    )

    client = ClaudeSDKClient(options)

    try:
        await client.connect()

        # Send a prompt that will generate a streaming response
        # prompt = "Run a bash command to sleep for 5 seconds"
        prompt = "Think of three jokes, then tell one"
        print(f"Prompt: {prompt}\n")
        print("=" * 50)

        await client.query(prompt)

        async for message in client.receive_response():
            print(message)

    finally:
        await client.disconnect()


if __name__ == "__main__":
    print("Partial Message Streaming Example")
    print("=" * 50)
    asyncio.run(main())

```

## Related Files

- [agents.py](agents.py_docs.md)
- [hooks.py](hooks.py_docs.md)
- [max_budget_usd.py](max_budget_usd.py_docs.md)
- [mcp_calculator.py](mcp_calculator.py_docs.md)
- [plugin_example.py](plugin_example.py_docs.md)
- [quick_start.py](quick_start.py_docs.md)
- [setting_sources.py](setting_sources.py_docs.md)
- [stderr_callback_example.py](stderr_callback_example.py_docs.md)
- [streaming_mode.py](streaming_mode.py_docs.md)
- [streaming_mode_ipython.py](streaming_mode_ipython.py_docs.md)

