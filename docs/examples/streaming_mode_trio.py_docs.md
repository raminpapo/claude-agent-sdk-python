# Documentation: streaming_mode_trio.py

## File Metadata
- **Path:** `examples/streaming_mode_trio.py`
- **Extension:** `.py`
- **Size:** 2,358 bytes
- **Lines:** 81
- **Words:** 227

## Overview

Python source file for the claude-agent-sdk-python project.

**Module Description:**
Example of multi-turn conversation using trio with the Claude SDK.

This demonstrates how to use the ClaudeSDKClient with trio for interactive,
stateful conversations where you can send follow-up messages based on
Claude's responses.

**Functions/Methods:** display_message, multi_turn_conversation

**Dependencies:**
- `import trio`
- `from claude_agent_sdk import (`

## Source Code

```py
#!/usr/bin/env python3
"""
Example of multi-turn conversation using trio with the Claude SDK.

This demonstrates how to use the ClaudeSDKClient with trio for interactive,
stateful conversations where you can send follow-up messages based on
Claude's responses.
"""

import trio

from claude_agent_sdk import (
    AssistantMessage,
    ClaudeAgentOptions,
    ClaudeSDKClient,
    ResultMessage,
    SystemMessage,
    TextBlock,
    UserMessage,
)


def display_message(msg):
    """Standardized message display function.

    - UserMessage: "User: <content>"
    - AssistantMessage: "Claude: <content>"
    - SystemMessage: ignored
    - ResultMessage: "Result ended" + cost if available
    """
    if isinstance(msg, UserMessage):
        for block in msg.content:
            if isinstance(block, TextBlock):
                print(f"User: {block.text}")
    elif isinstance(msg, AssistantMessage):
        for block in msg.content:
            if isinstance(block, TextBlock):
                print(f"Claude: {block.text}")
    elif isinstance(msg, SystemMessage):
        # Ignore system messages
        pass
    elif isinstance(msg, ResultMessage):
        print("Result ended")


async def multi_turn_conversation():
    """Example of a multi-turn conversation using trio."""
    async with ClaudeSDKClient(
        options=ClaudeAgentOptions(model="claude-sonnet-4-5")
    ) as client:
        print("=== Multi-turn Conversation with Trio ===\n")

        # First turn: Simple math question
        print("User: What's 15 + 27?")
        await client.query("What's 15 + 27?")

        async for message in client.receive_response():
            display_message(message)
        print()

        # Second turn: Follow-up calculation
        print("User: Now multiply that result by 2")
        await client.query("Now multiply that result by 2")

        async for message in client.receive_response():
            display_message(message)
        print()

        # Third turn: One more operation
        print("User: Divide that by 7 and round to 2 decimal places")
        await client.query("Divide that by 7 and round to 2 decimal places")

        async for message in client.receive_response():
            display_message(message)

        print("\nConversation complete!")


if __name__ == "__main__":
    trio.run(multi_turn_conversation)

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
- [stderr_callback_example.py](stderr_callback_example.py_docs.md)
- [streaming_mode.py](streaming_mode.py_docs.md)

