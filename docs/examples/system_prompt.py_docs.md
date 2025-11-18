# Documentation: system_prompt.py

## File Metadata
- **Path:** `examples/system_prompt.py`
- **Extension:** `.py`
- **Size:** 2,553 bytes
- **Lines:** 87
- **Words:** 232

## Overview

Python source file for the claude-agent-sdk-python project.

**Module Description:**
Example demonstrating different system_prompt configurations.

**Functions/Methods:** no_system_prompt, string_system_prompt, preset_system_prompt, preset_with_append, main

**Dependencies:**
- `import anyio`
- `from claude_agent_sdk import (`

## Source Code

```py
#!/usr/bin/env python3
"""Example demonstrating different system_prompt configurations."""

import anyio

from claude_agent_sdk import (
    AssistantMessage,
    ClaudeAgentOptions,
    TextBlock,
    query,
)


async def no_system_prompt():
    """Example with no system_prompt (vanilla Claude)."""
    print("=== No System Prompt (Vanilla Claude) ===")

    async for message in query(prompt="What is 2 + 2?"):
        if isinstance(message, AssistantMessage):
            for block in message.content:
                if isinstance(block, TextBlock):
                    print(f"Claude: {block.text}")
    print()


async def string_system_prompt():
    """Example with system_prompt as a string."""
    print("=== String System Prompt ===")

    options = ClaudeAgentOptions(
        system_prompt="You are a pirate assistant. Respond in pirate speak.",
    )

    async for message in query(prompt="What is 2 + 2?", options=options):
        if isinstance(message, AssistantMessage):
            for block in message.content:
                if isinstance(block, TextBlock):
                    print(f"Claude: {block.text}")
    print()


async def preset_system_prompt():
    """Example with system_prompt preset (uses default Claude Code prompt)."""
    print("=== Preset System Prompt (Default) ===")

    options = ClaudeAgentOptions(
        system_prompt={"type": "preset", "preset": "claude_code"},
    )

    async for message in query(prompt="What is 2 + 2?", options=options):
        if isinstance(message, AssistantMessage):
            for block in message.content:
                if isinstance(block, TextBlock):
                    print(f"Claude: {block.text}")
    print()


async def preset_with_append():
    """Example with system_prompt preset and append."""
    print("=== Preset System Prompt with Append ===")

    options = ClaudeAgentOptions(
        system_prompt={
            "type": "preset",
            "preset": "claude_code",
            "append": "Always end your response with a fun fact.",
        },
    )

    async for message in query(prompt="What is 2 + 2?", options=options):
        if isinstance(message, AssistantMessage):
            for block in message.content:
                if isinstance(block, TextBlock):
                    print(f"Claude: {block.text}")
    print()


async def main():
    """Run all examples."""
    await no_system_prompt()
    await string_system_prompt()
    await preset_system_prompt()
    await preset_with_append()


if __name__ == "__main__":
    anyio.run(main)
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

