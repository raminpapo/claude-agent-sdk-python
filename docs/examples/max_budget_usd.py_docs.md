# Documentation: max_budget_usd.py

## File Metadata
- **Path:** `examples/max_budget_usd.py`
- **Extension:** `.py`
- **Size:** 3,068 bytes
- **Lines:** 96
- **Words:** 275

## Overview

Python source file for the claude-agent-sdk-python project.

**Module Description:**
Example demonstrating max_budget_usd option for cost control.

**Functions/Methods:** without_budget, with_reasonable_budget, with_tight_budget, main

**Dependencies:**
- `import anyio`
- `from claude_agent_sdk import (`

## Source Code

```py
#!/usr/bin/env python3
"""Example demonstrating max_budget_usd option for cost control."""

import anyio

from claude_agent_sdk import (
    AssistantMessage,
    ClaudeAgentOptions,
    ResultMessage,
    TextBlock,
    query,
)


async def without_budget():
    """Example without budget limit."""
    print("=== Without Budget Limit ===")

    async for message in query(prompt="What is 2 + 2?"):
        if isinstance(message, AssistantMessage):
            for block in message.content:
                if isinstance(block, TextBlock):
                    print(f"Claude: {block.text}")
        elif isinstance(message, ResultMessage):
            if message.total_cost_usd:
                print(f"Total cost: ${message.total_cost_usd:.4f}")
            print(f"Status: {message.subtype}")
    print()


async def with_reasonable_budget():
    """Example with budget that won't be exceeded."""
    print("=== With Reasonable Budget ($0.10) ===")

    options = ClaudeAgentOptions(
        max_budget_usd=0.10,  # 10 cents - plenty for a simple query
    )

    async for message in query(prompt="What is 2 + 2?", options=options):
        if isinstance(message, AssistantMessage):
            for block in message.content:
                if isinstance(block, TextBlock):
                    print(f"Claude: {block.text}")
        elif isinstance(message, ResultMessage):
            if message.total_cost_usd:
                print(f"Total cost: ${message.total_cost_usd:.4f}")
            print(f"Status: {message.subtype}")
    print()


async def with_tight_budget():
    """Example with very tight budget that will likely be exceeded."""
    print("=== With Tight Budget ($0.0001) ===")

    options = ClaudeAgentOptions(
        max_budget_usd=0.0001,  # Very small budget - will be exceeded quickly
    )

    async for message in query(
        prompt="Read the README.md file and summarize it", options=options
    ):
        if isinstance(message, AssistantMessage):
            for block in message.content:
                if isinstance(block, TextBlock):
                    print(f"Claude: {block.text}")
        elif isinstance(message, ResultMessage):
            if message.total_cost_usd:
                print(f"Total cost: ${message.total_cost_usd:.4f}")
            print(f"Status: {message.subtype}")

            # Check if budget was exceeded
            if message.subtype == "error_max_budget_usd":
                print("⚠️  Budget limit exceeded!")
                print(
                    "Note: The cost may exceed the budget by up to one API call's worth"
                )
    print()


async def main():
    """Run all examples."""
    print("This example demonstrates using max_budget_usd to control API costs.\n")

    await without_budget()
    await with_reasonable_budget()
    await with_tight_budget()

    print(
        "\nNote: Budget checking happens after each API call completes,\n"
        "so the final cost may slightly exceed the specified budget.\n"
    )


if __name__ == "__main__":
    anyio.run(main)

```

## Related Files

- [agents.py](agents.py_docs.md)
- [hooks.py](hooks.py_docs.md)
- [include_partial_messages.py](include_partial_messages.py_docs.md)
- [mcp_calculator.py](mcp_calculator.py_docs.md)
- [plugin_example.py](plugin_example.py_docs.md)
- [quick_start.py](quick_start.py_docs.md)
- [setting_sources.py](setting_sources.py_docs.md)
- [stderr_callback_example.py](stderr_callback_example.py_docs.md)
- [streaming_mode.py](streaming_mode.py_docs.md)
- [streaming_mode_ipython.py](streaming_mode_ipython.py_docs.md)

