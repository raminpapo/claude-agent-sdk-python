# Global Keyword Index

**Repository:** claude-agent-sdk-python
**Total Unique Keywords:** 915

## Keywords A-Z


## 


### 


## Types

See [src/claude_agent_sdk/types.py](src/claude_agent_sdk/types.py) for complete type definitions:
- 

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### 

# Codebase Structure

- 

**Found in 1 file(s):**
- [CLAUDE.md](./CLAUDE.md_docs.md)

### 

## Basic Usage: query()



**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### 

## ClaudeSDKClient



**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### 

## Cost Considerations

⚠️ **Important**: These tests make actual API calls to Claude, which incur costs based on your Anthropic pricing plan.

- Each test typically uses 1-3 API calls
- Tests use simple prompts to minimize token usage
- The complete test suite should cost less than $0.10 to run

## Test Coverage

### MCP Calculator Tests (

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### 

## Quick Start



**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### 

## Running the Tests

### Run all e2e tests:



**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### 

### Dependencies

Install the development dependencies:



**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### 

### Hooks

A **hook** is a Python function that the Claude Code *application* (*not* Claude) invokes at specific points of the Claude agent loop. Hooks can provide deterministic processing and automated feedback for Claude. Read more in [Claude Code Hooks Reference](https://docs.anthropic.com/en/docs/claude-code/hooks).

For more examples, see examples/hooks.py.

#### Example



**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### 

### Run a specific test:



**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### 

### Run with e2e marker only:



**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### 

### Using Tools



**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### 

### Working Directory



**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### 

#### Benefits Over External MCP Servers

- **No subprocess management** - Runs in the same process as your application
- **Better performance** - No IPC overhead for tool calls
- **Simpler deployment** - Single Python process instead of multiple
- **Easier debugging** - All code runs in the same process
- **Type safety** - Direct Python function calls with type hints

#### Migration from External Servers



**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### 

#### Mixed Server Support

You can use both SDK and external MCP servers together:



**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### 

#### Settings Isolation

- **No filesystem settings by default**: Settings files (

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### 

#### System Prompt Changes

- **Merged prompt options**: The 

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### 

**Prerequisites:**
- Python 3.10+
- Node.js
- Claude Code 2.0.0+: 

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### 

For full migration instructions, see our [migration guide](https://docs.claude.com/en/docs/claude-code/sdk/migration-guide).

### New Features

- **Programmatic subagents**: Subagents can now be defined inline in code using the 

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### 

See [src/claude_agent_sdk/_errors.py](src/claude_agent_sdk/_errors.py) for all error types.

## Available Tools

See the [Claude Code documentation](https://docs.anthropic.com/en/docs/claude-code/settings#tools-available-to-claude) for a complete list of available tools.

## Examples

See [examples/quick_start.py](examples/quick_start.py) for a complete working example.

See [examples/streaming_mode.py](examples/streaming_mode.py) for comprehensive examples involving 

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### 

This installs a pre-push hook that runs lint checks before pushing, matching the CI workflow. To skip the hook temporarily, use 

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### 
- Fix ClaudeCodeSDK hanging when MCP servers log to Claude Code stderr

## 0.0.18

- Add 

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### 
- The tests will not skip - they require the key to run

### Tests timing out
- Check your API key is valid and has quota available
- Ensure network connectivity to api.anthropic.com

### Permission denied errors
- Verify the 

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)


##  

###  - ClaudeSDKClient for interactive sessions
  - 

**Found in 1 file(s):**
- [CLAUDE.md](./CLAUDE.md_docs.md)

###  - CLI subprocess management
    - 

**Found in 1 file(s):**
- [CLAUDE.md](./CLAUDE.md_docs.md)

###  - Configuration options
- 

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

###  - Content blocks

## Error Handling



**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

###  - Internal implementation details
    - 

**Found in 1 file(s):**
- [CLAUDE.md](./CLAUDE.md_docs.md)

###  - Main package
  - 

**Found in 1 file(s):**
- [CLAUDE.md](./CLAUDE.md_docs.md)

###  - Message types
- 

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

###  - One-shot query function
  - 

**Found in 1 file(s):**
- [CLAUDE.md](./CLAUDE.md_docs.md)

###  - Type definitions
  - 

**Found in 1 file(s):**
- [CLAUDE.md](./CLAUDE.md_docs.md)

###  additionally enables **custom tools** and **hooks**, both of which can be defined as Python functions.

### Custom Tools (as In-Process SDK MCP Servers)

A **custom tool** is a Python function that you can offer to Claude, for Claude to invoke as needed.

Custom tools are implemented in-process MCP servers that run directly within your Python application, eliminating the need for separate processes that regular MCP servers require.

For an end-to-end example, see [MCP Calculator](examples/mcp_calculator.py).

#### Creating a Simple Tool



**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

###  and 

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

###  branch (via GitHub Actions)
- Manual workflow dispatch

The workflow uses 

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

###  can no longer be run in different async contexts.

## 0.0.19

- Add 

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

###  class to lower-level interface.
- 

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

###  decorator
2. Use the 

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

###  field for simpler configuration
- **No default system prompt**: The Claude Code system prompt is no longer included by default, giving you full control over agent behavior. To use the Claude Code system prompt, explicitly set:
  

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

###  field to specify which settings locations to load: 

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

###  fields have been merged into a single 

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

###  for 

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

###  from GitHub Secrets.

## Troubleshooting

### "ANTHROPIC_API_KEY environment variable is required" error
- Set your API key: 

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

###  is an async function for querying Claude Code. It returns an 

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

###  of response messages. See [src/claude_agent_sdk/query.py](src/claude_agent_sdk/query.py).



**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

###  option gives you fine-grained control over which filesystem settings to load, improving isolation for CI/CD, testing, and production deployments

### Documentation

- Comprehensive documentation now available in the [API Guide](https://docs.claude.com/en/api/agent-sdk/overview)
- New guides for [Custom Tools](https://docs.claude.com/en/api/agent-sdk/custom-tools), [Permissions](https://docs.claude.com/en/api/agent-sdk/permissions), [Session Management](https://docs.claude.com/en/api/agent-sdk/sessions), and more
- Complete [Python API reference](https://docs.claude.com/en/api/agent-sdk/python)

## 0.0.22

- Introduce custom tools, implemented as in-process MCP servers.
- Introduce hooks.
- Update internal 

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

###  option to branch conversations and explore different approaches from the same starting point. [Learn more](https://docs.claude.com/en/api/agent-sdk/sessions)
- **Granular settings control**: The 

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

###  option, enabling dynamic agent creation without filesystem dependencies. [Learn more](https://docs.claude.com/en/api/agent-sdk/subagents)
- **Session forking**: Resume sessions with the new 

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

###  parameter includes the necessary MCP tools
- Check that tool names match the expected format (e.g., 

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

###  rename
- Merged system prompt configuration
- Settings isolation and explicit control
- New programmatic subagents and session forking features

## Development

If you're contributing to this project, run the initial setup script to install git hooks:



**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

###  supports bidirectional, interactive conversations with Claude
Code. See [src/claude_agent_sdk/client.py](src/claude_agent_sdk/client.py).

Unlike 

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

###  → 

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)


## !

### !/bin/bash

**Found in 2 file(s):**
- [initial-setup.sh](scripts/initial-setup.sh_docs.md)
- [pre-push](scripts/pre-push_docs.md)


## "

### "ANTHROPIC_API_KEY

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### "approve"

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### "block"

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### "local"]`

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### "project",

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)


## (

### (`async_`,

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### (`async`,

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### (`PreToolUseHookInput`,

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### (`settings.json`,

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### (`test_mcp_calculator.py`)

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### (handled

**Found in 1 file(s):**
- [pyproject.toml](./pyproject.toml_docs.md)

### (in-process)

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### (matches

**Found in 1 file(s):**
- [pre-push](scripts/pre-push_docs.md)

### (Only

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### (only

**Found in 1 file(s):**
- [CLAUDE.md](./CLAUDE.md_docs.md)

### (REQUIRED)

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### (separate

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### (will

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)


## )

### )

## Adding New E2E Tests

When adding new e2e tests:

1. Mark tests with 

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### )

Tests the MCP (Model Context Protocol) integration with calculator tools:

- **test_basic_addition**: Verifies the add tool executes correctly
- **test_division**: Tests division with decimal results
- **test_square_root**: Validates square root calculations
- **test_power**: Tests exponentiation
- **test_multi_step_calculation**: Verifies multiple tools can be used in sequence
- **test_tool_permissions_enforced**: Ensures permission system works correctly

Each test validates:
1. Tools are actually called (ToolUseBlock present in response)
2. Correct tool inputs are provided
3. Expected results are returned
4. Permission system is enforced

## CI/CD Integration

These tests run automatically on:
- Pushes to 

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### ), slash commands, and subagents are no longer loaded automatically. This ensures SDK applications have predictable behavior independent of local filesystem configurations
- **Explicit settings control**: Use the new 

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)


## ,

### , 

**Found in 2 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)
- [README.md](./README.md_docs.md)


## .

### .

**Found in 2 file(s):**
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)
- [client.py](src/claude_agent_sdk/client.py_docs.md)

### . You can even run interactive examples in IPython from [examples/streaming_mode_ipython.py](examples/streaming_mode_ipython.py).

## Migrating from Claude Code SDK

If you're upgrading from the Claude Code SDK (versions < 0.1.0), please see the [CHANGELOG.md](CHANGELOG.md#010) for details on breaking changes and new features, including:

- 

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### ..._errors

**Found in 1 file(s):**
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)

### ..._version

**Found in 1 file(s):**
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)

### ...types

**Found in 1 file(s):**
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)

### .._errors

**Found in 1 file(s):**
- [message_parser.py](src/claude_agent_sdk/_internal/message_parser.py_docs.md)

### ..types

**Found in 3 file(s):**
- [client.py](src/claude_agent_sdk/_internal/client.py_docs.md)
- [message_parser.py](src/claude_agent_sdk/_internal/message_parser.py_docs.md)
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)

### ._errors

**Found in 2 file(s):**
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)
- [client.py](src/claude_agent_sdk/client.py_docs.md)

### ._internal.client

**Found in 1 file(s):**
- [query.py](src/claude_agent_sdk/query.py_docs.md)

### ._internal.message_parser

**Found in 1 file(s):**
- [client.py](src/claude_agent_sdk/client.py_docs.md)

### ._internal.query

**Found in 1 file(s):**
- [client.py](src/claude_agent_sdk/client.py_docs.md)

### ._internal.transport

**Found in 2 file(s):**
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)
- [query.py](src/claude_agent_sdk/query.py_docs.md)

### ._internal.transport.subprocess_cli

**Found in 1 file(s):**
- [client.py](src/claude_agent_sdk/client.py_docs.md)

### ._version

**Found in 1 file(s):**
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)

### .client

**Found in 1 file(s):**
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)

### .github/workflows/lint.yml)

**Found in 1 file(s):**
- [pre-push](scripts/pre-push_docs.md)

### .message_parser

**Found in 1 file(s):**
- [client.py](src/claude_agent_sdk/_internal/client.py_docs.md)

### .query

**Found in 2 file(s):**
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)
- [client.py](src/claude_agent_sdk/_internal/client.py_docs.md)

### .transport

**Found in 2 file(s):**
- [client.py](src/claude_agent_sdk/_internal/client.py_docs.md)
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)

### .transport.subprocess_cli

**Found in 1 file(s):**
- [client.py](src/claude_agent_sdk/_internal/client.py_docs.md)

### .types

**Found in 3 file(s):**
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)
- [client.py](src/claude_agent_sdk/client.py_docs.md)
- [query.py](src/claude_agent_sdk/query.py_docs.md)


## /

### /.DS_Store

**Found in 1 file(s):**
- [.gitignore](./.gitignore_docs.md)


## 0

### 0.0.13

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### 0.0.14

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### 0.0.16

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### 0.0.17

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### 0.0.18

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### 0.0.19

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### 0.0.22

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### 0.1.0

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### 0.1.1

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### 0.1.2

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### 0.1.3

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### 0.1.4

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### 0.1.5

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### 0.1.6

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### 0.1.7

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### 010)

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)


## 1

### 1

**Found in 3 file(s):**
- [test_dynamic_control.py](e2e-tests/test_dynamic_control.py_docs.md)
- [streaming_mode.py](examples/streaming_mode.py_docs.md)
- [streaming_mode_ipython.py](examples/streaming_mode_ipython.py_docs.md)


## 2

### 2.0.0

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### 2.0.0+

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### 290)

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### 293)

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### 298)

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)


## 3

### 3.10+

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### 302)

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### 317)

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### 340)

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)


## @

### @tool

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)


## _

### __aenter__

**Found in 1 file(s):**
- [client.py](src/claude_agent_sdk/client.py_docs.md)

### __aexit__

**Found in 1 file(s):**
- [client.py](src/claude_agent_sdk/client.py_docs.md)

### __aiter__

**Found in 2 file(s):**
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)
- [test_subprocess_buffering.py](tests/test_subprocess_buffering.py_docs.md)

### __anext__

**Found in 2 file(s):**
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)
- [test_subprocess_buffering.py](tests/test_subprocess_buffering.py_docs.md)

### __init__

**Found in 9 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)
- [_errors.py](src/claude_agent_sdk/_errors.py_docs.md)
- [client.py](src/claude_agent_sdk/_internal/client.py_docs.md)
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)
- [client.py](src/claude_agent_sdk/client.py_docs.md)
- [test_subprocess_buffering.py](tests/test_subprocess_buffering.py_docs.md)
- [test_tool_callbacks.py](tests/test_tool_callbacks.py_docs.md)

### __version__

**Found in 2 file(s):**
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)

### _analyze_json_file

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### _analyze_markdown_file

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### _analyze_python_file

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### _analyze_shell_file

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### _analyze_toml_file

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### _analyze_yaml_file

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### _build_command

**Found in 1 file(s):**
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)

### _check_claude_version

**Found in 1 file(s):**
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)

### _CMD_LENGTH_LIMIT

**Found in 1 file(s):**
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)

### _convert_hook_output_for_cli

**Found in 1 file(s):**
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)

### _convert_hooks_to_internal_format

**Found in 2 file(s):**
- [client.py](src/claude_agent_sdk/_internal/client.py_docs.md)
- [client.py](src/claude_agent_sdk/client.py_docs.md)

### _DEFAULT_MAX_BUFFER_SIZE

**Found in 2 file(s):**
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)
- [test_subprocess_buffering.py](tests/test_subprocess_buffering.py_docs.md)

### _empty_stream

**Found in 1 file(s):**
- [client.py](src/claude_agent_sdk/client.py_docs.md)

### _find_cli

**Found in 1 file(s):**
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)

### _generate_file_documentation

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### _generate_folder_documentation

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### _generate_folder_index

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### _generate_folder_keywords

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### _generate_folder_narrative

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### _generate_keyword_documentation

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### _handle_control_request

**Found in 1 file(s):**
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)

### _handle_sdk_mcp_request

**Found in 1 file(s):**
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)

### _handle_stderr

**Found in 1 file(s):**
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)

### _read

**Found in 1 file(s):**
- [test_tool_callbacks.py](tests/test_tool_callbacks.py_docs.md)

### _read_messages

**Found in 1 file(s):**
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)

### _read_messages_impl

**Found in 1 file(s):**
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)

### _send_control_request

**Found in 1 file(s):**
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)

### _test

**Found in 5 file(s):**
- [test_client.py](tests/test_client.py_docs.md)
- [test_integration.py](tests/test_integration.py_docs.md)
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)
- [test_subprocess_buffering.py](tests/test_subprocess_buffering.py_docs.md)
- [test_transport.py](tests/test_transport.py_docs.md)

### _write_doc

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)


## `

### `ANTHROPIC_API_KEY`

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)


## A

### a.

**Found in 1 file(s):**
- [mcp_calculator.py](examples/mcp_calculator.py_docs.md)

### ABC

**Found in 1 file(s):**
- [__init__.py](src/claude_agent_sdk/_internal/transport/__init__.py_docs.md)

### abc

**Found in 1 file(s):**
- [__init__.py](src/claude_agent_sdk/_internal/transport/__init__.py_docs.md)

### Actions

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### actual

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### Add

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### add

**Found in 1 file(s):**
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)

### add_custom_instructions

**Found in 1 file(s):**
- [hooks.py](examples/hooks.py_docs.md)

### add_item

**Found in 1 file(s):**
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)

### add_numbers

**Found in 3 file(s):**
- [mcp_calculator.py](examples/mcp_calculator.py_docs.md)
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)
- [test_sdk_mcp_integration.py](tests/test_sdk_mcp_integration.py_docs.md)

### Added

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### Adding

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### After

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### AFTER

**Found in 1 file(s):**
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)

### AFTER:

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### Agent

**Found in 2 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)
- [README.md](./README.md_docs.md)

### Agents

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### AI

**Found in 2 file(s):**
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)
- [client.py](src/claude_agent_sdk/client.py_docs.md)

### Alice

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### Aligned

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### All

**Found in 2 file(s):**
- [README.md](./README.md_docs.md)
- [pre-push](scripts/pre-push_docs.md)

### ALL

**Found in 1 file(s):**
- [streaming_mode_ipython.py](examples/streaming_mode_ipython.py_docs.md)

### ALL_CAPS

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### allow_callback

**Found in 1 file(s):**
- [test_tool_callbacks.py](tests/test_tool_callbacks.py_docs.md)

### Alpha

**Found in 1 file(s):**
- [pyproject.toml](./pyproject.toml_docs.md)

### another

**Found in 1 file(s):**
- [mcp_calculator.py](examples/mcp_calculator.py_docs.md)

### Anthropic

**Found in 3 file(s):**
- [LICENSE](./LICENSE_docs.md)
- [README.md](e2e-tests/README.md_docs.md)
- [pyproject.toml](./pyproject.toml_docs.md)

### ANTHROPIC_API_KEY

**Found in 2 file(s):**
- [README.md](e2e-tests/README.md_docs.md)
- [conftest.py](e2e-tests/conftest.py_docs.md)

### ANTHROPIC_MODEL

**Found in 1 file(s):**
- [streaming_mode.py](examples/streaming_mode.py_docs.md)

### Any

**Found in 13 file(s):**
- [test_sdk_mcp_tools.py](e2e-tests/test_sdk_mcp_tools.py_docs.md)
- [hooks.py](examples/hooks.py_docs.md)
- [mcp_calculator.py](examples/mcp_calculator.py_docs.md)
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)
- [_errors.py](src/claude_agent_sdk/_errors.py_docs.md)
- [client.py](src/claude_agent_sdk/_internal/client.py_docs.md)
- [message_parser.py](src/claude_agent_sdk/_internal/message_parser.py_docs.md)
- [__init__.py](src/claude_agent_sdk/_internal/transport/__init__.py_docs.md)
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)
- [client.py](src/claude_agent_sdk/client.py_docs.md)
- ... (13 total references)

### anyio

**Found in 12 file(s):**
- [agents.py](examples/agents.py_docs.md)
- [max_budget_usd.py](examples/max_budget_usd.py_docs.md)
- [plugin_example.py](examples/plugin_example.py_docs.md)
- [quick_start.py](examples/quick_start.py_docs.md)
- [system_prompt.py](examples/system_prompt.py_docs.md)
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)
- [test_client.py](tests/test_client.py_docs.md)
- [test_integration.py](tests/test_integration.py_docs.md)
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)
- ... (12 total references)

### anyio.abc

**Found in 1 file(s):**
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)

### anyio.streams.text

**Found in 1 file(s):**
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)

### API

**Found in 11 file(s):**
- [conftest.py](e2e-tests/conftest.py_docs.md)
- [test_agents_and_settings.py](e2e-tests/test_agents_and_settings.py_docs.md)
- [test_dynamic_control.py](e2e-tests/test_dynamic_control.py_docs.md)
- [test_hooks.py](e2e-tests/test_hooks.py_docs.md)
- [test_include_partial_messages.py](e2e-tests/test_include_partial_messages.py_docs.md)
- [test_sdk_mcp_tools.py](e2e-tests/test_sdk_mcp_tools.py_docs.md)
- [test_structured_output.py](e2e-tests/test_structured_output.py_docs.md)
- [test_tool_permissions.py](e2e-tests/test_tool_permissions.py_docs.md)
- [max_budget_usd.py](examples/max_budget_usd.py_docs.md)
- [__init__.py](src/claude_agent_sdk/_internal/transport/__init__.py_docs.md)
- ... (11 total references)

### api_key

**Found in 1 file(s):**
- [conftest.py](e2e-tests/conftest.py_docs.md)

### Approved

**Found in 1 file(s):**
- [pyproject.toml](./pyproject.toml_docs.md)

### asdict

**Found in 1 file(s):**
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)

### AssistantMessage

**Found in 3 file(s):**
- [README.md](./README.md_docs.md)
- [streaming_mode_ipython.py](examples/streaming_mode_ipython.py_docs.md)
- [test_client.py](tests/test_client.py_docs.md)

### ASYNC

**Found in 1 file(s):**
- [streaming_mode_ipython.py](examples/streaming_mode_ipython.py_docs.md)

### async_hook

**Found in 1 file(s):**
- [test_tool_callbacks.py](tests/test_tool_callbacks.py_docs.md)

### AsyncHookJSONOutput

**Found in 2 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### asyncio

**Found in 12 file(s):**
- [conftest.py](e2e-tests/conftest.py_docs.md)
- [test_agents_and_settings.py](e2e-tests/test_agents_and_settings.py_docs.md)
- [test_include_partial_messages.py](e2e-tests/test_include_partial_messages.py_docs.md)
- [hooks.py](examples/hooks.py_docs.md)
- [include_partial_messages.py](examples/include_partial_messages.py_docs.md)
- [mcp_calculator.py](examples/mcp_calculator.py_docs.md)
- [setting_sources.py](examples/setting_sources.py_docs.md)
- [stderr_callback_example.py](examples/stderr_callback_example.py_docs.md)
- [streaming_mode.py](examples/streaming_mode.py_docs.md)
- [streaming_mode_ipython.py](examples/streaming_mode_ipython.py_docs.md)
- ... (12 total references)

### AsyncIterable

**Found in 5 file(s):**
- [client.py](src/claude_agent_sdk/_internal/client.py_docs.md)
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)
- [client.py](src/claude_agent_sdk/client.py_docs.md)
- [query.py](src/claude_agent_sdk/query.py_docs.md)

### AsyncIterator

**Found in 3 file(s):**
- [README.md](./README.md_docs.md)
- [__init__.py](src/claude_agent_sdk/_internal/transport/__init__.py_docs.md)
- [test_subprocess_buffering.py](tests/test_subprocess_buffering.py_docs.md)

### AsyncMock

**Found in 5 file(s):**
- [test_client.py](tests/test_client.py_docs.md)
- [test_integration.py](tests/test_integration.py_docs.md)
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)
- [test_subprocess_buffering.py](tests/test_subprocess_buffering.py_docs.md)
- [test_transport.py](tests/test_transport.py_docs.md)

### Audience

**Found in 1 file(s):**
- [pyproject.toml](./pyproject.toml_docs.md)

### automatically

**Found in 1 file(s):**
- [CLAUDE.md](./CLAUDE.md_docs.md)

### Available

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### Awaitable

**Found in 2 file(s):**
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)
- [types.py](src/claude_agent_sdk/types.py_docs.md)


## B

### Base

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### base64

**Found in 1 file(s):**
- [test_sdk_mcp_integration.py](tests/test_sdk_mcp_integration.py_docs.md)

### based

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### BaseHookInput

**Found in 1 file(s):**
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### Bash

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### bash

**Found in 1 file(s):**
- [streaming_mode.py](examples/streaming_mode.py_docs.md)

### bash
# Lint and style
# Check for issues and fix automatically
python -m ruff check src/ tests/ --fix
python -m ruff format src/ tests/

# Typecheck (only done for src/)
python -m mypy src/

# Run all tests
python -m pytest tests/

# Run specific test file
python -m pytest tests/test_client.py


**Found in 1 file(s):**
- [CLAUDE.md](./CLAUDE.md_docs.md)

### bash
export ANTHROPIC_API_KEY="your-api-key-here"


**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### bash
pip install -e ".[dev]"


**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### bash
python -m pytest e2e-tests/ -v


**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### bash
python -m pytest e2e-tests/ -v -m e2e


**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### bash
python -m pytest e2e-tests/test_mcp_calculator.py::test_basic_addition -v


**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### Basic

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### BASIC

**Found in 1 file(s):**
- [streaming_mode_ipython.py](examples/streaming_mode_ipython.py_docs.md)

### basic_example

**Found in 1 file(s):**
- [quick_start.py](examples/quick_start.py_docs.md)

### Before

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### before

**Found in 1 file(s):**
- [test_transport.py](tests/test_transport.py_docs.md)

### BEFORE:

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### being

**Found in 1 file(s):**
- [hooks.py](examples/hooks.py_docs.md)

### Benefits

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### Better

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### binary

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### Breaking

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### Bug

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### build_comprehensive_book

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### build_global_index

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### build_global_keywords

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### builds

**Found in 1 file(s):**
- [__init__.py](src/claude_agent_sdk/_internal/transport/__init__.py_docs.md)


## C

### calculations

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### Calculator

**Found in 2 file(s):**
- [README.md](./README.md_docs.md)
- [README.md](e2e-tests/README.md_docs.md)

### call_tool

**Found in 1 file(s):**
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)

### calls

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### CallToolRequest

**Found in 1 file(s):**
- [test_sdk_mcp_integration.py](tests/test_sdk_mcp_integration.py_docs.md)

### CallToolRequestParams

**Found in 1 file(s):**
- [test_sdk_mcp_integration.py](tests/test_sdk_mcp_integration.py_docs.md)

### CAPABILITY

**Found in 1 file(s):**
- [streaming_mode_ipython.py](examples/streaming_mode_ipython.py_docs.md)

### capture_stderr

**Found in 1 file(s):**
- [test_stderr_callback.py](e2e-tests/test_stderr_callback.py_docs.md)

### CD

**Found in 1 file(s):**
- [query.py](src/claude_agent_sdk/query.py_docs.md)

### Changelog

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### CHANGELOG

**Found in 1 file(s):**
- [test_changelog.py](tests/test_changelog.py_docs.md)

### Changes

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### Check

**Found in 2 file(s):**
- [CLAUDE.md](./CLAUDE.md_docs.md)
- [README.md](e2e-tests/README.md_docs.md)

### check

**Found in 1 file(s):**
- [pre-push](scripts/pre-push_docs.md)

### check_bash_command

**Found in 1 file(s):**
- [hooks.py](examples/hooks.py_docs.md)

### checking

**Found in 1 file(s):**
- [.gitignore](./.gitignore_docs.md)

### checks

**Found in 1 file(s):**
- [pre-push](scripts/pre-push_docs.md)

### CI

**Found in 1 file(s):**
- [query.py](src/claude_agent_sdk/query.py_docs.md)

### CI/CD

**Found in 2 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)
- [README.md](e2e-tests/README.md_docs.md)

### CI/CD,

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### class

**Found in 2 file(s):**
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### Claude

**Found in 7 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)
- [README.md](./README.md_docs.md)
- [README.md](e2e-tests/README.md_docs.md)
- [include_partial_messages.py](examples/include_partial_messages.py_docs.md)
- [greet.md](examples/plugins/demo-plugin/commands/greet.md_docs.md)
- [pyproject.toml](./pyproject.toml_docs.md)
- [client.py](src/claude_agent_sdk/client.py_docs.md)

### Claude's

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### Claude,

**Found in 2 file(s):**
- [README.md](./README.md_docs.md)
- [README.md](e2e-tests/README.md_docs.md)

### Claude.

**Found in 1 file(s):**
- [client.py](src/claude_agent_sdk/client.py_docs.md)

### claude_agent_sdk

**Found in 30 file(s):**
- [test_agents_and_settings.py](e2e-tests/test_agents_and_settings.py_docs.md)
- [test_dynamic_control.py](e2e-tests/test_dynamic_control.py_docs.md)
- [test_hooks.py](e2e-tests/test_hooks.py_docs.md)
- [test_include_partial_messages.py](e2e-tests/test_include_partial_messages.py_docs.md)
- [test_sdk_mcp_tools.py](e2e-tests/test_sdk_mcp_tools.py_docs.md)
- [test_stderr_callback.py](e2e-tests/test_stderr_callback.py_docs.md)
- [test_structured_output.py](e2e-tests/test_structured_output.py_docs.md)
- [test_tool_permissions.py](e2e-tests/test_tool_permissions.py_docs.md)
- [agents.py](examples/agents.py_docs.md)
- [hooks.py](examples/hooks.py_docs.md)
- ... (30 total references)

### claude_agent_sdk._errors

**Found in 3 file(s):**
- [test_message_parser.py](tests/test_message_parser.py_docs.md)
- [test_subprocess_buffering.py](tests/test_subprocess_buffering.py_docs.md)
- [test_transport.py](tests/test_transport.py_docs.md)

### claude_agent_sdk._internal.message_parser

**Found in 1 file(s):**
- [test_message_parser.py](tests/test_message_parser.py_docs.md)

### claude_agent_sdk._internal.query

**Found in 1 file(s):**
- [test_tool_callbacks.py](tests/test_tool_callbacks.py_docs.md)

### claude_agent_sdk._internal.transport

**Found in 1 file(s):**
- [test_tool_callbacks.py](tests/test_tool_callbacks.py_docs.md)

### claude_agent_sdk._internal.transport.subprocess_cli

**Found in 3 file(s):**
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)
- [test_subprocess_buffering.py](tests/test_subprocess_buffering.py_docs.md)
- [test_transport.py](tests/test_transport.py_docs.md)

### claude_agent_sdk.types

**Found in 9 file(s):**
- [test_include_partial_messages.py](e2e-tests/test_include_partial_messages.py_docs.md)
- [hooks.py](examples/hooks.py_docs.md)
- [include_partial_messages.py](examples/include_partial_messages.py_docs.md)
- [test_client.py](tests/test_client.py_docs.md)
- [test_integration.py](tests/test_integration.py_docs.md)
- [test_message_parser.py](tests/test_message_parser.py_docs.md)
- [test_subprocess_buffering.py](tests/test_subprocess_buffering.py_docs.md)
- [test_transport.py](tests/test_transport.py_docs.md)
- [test_types.py](tests/test_types.py_docs.md)

### CLAUDE_AGENT_SDK_SKIP_VERSION_CHECK

**Found in 2 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)

### CLAUDE_AGENT_SDK_VERSION

**Found in 1 file(s):**
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)

### CLAUDE_CODE_ENTRYPOINT

**Found in 4 file(s):**
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)
- [client.py](src/claude_agent_sdk/client.py_docs.md)
- [query.py](src/claude_agent_sdk/query.py_docs.md)
- [test_transport.py](tests/test_transport.py_docs.md)

### ClaudeAgentOptions

**Found in 10 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)
- [README.md](./README.md_docs.md)
- [test_stderr_callback.py](e2e-tests/test_stderr_callback.py_docs.md)
- [hooks.py](examples/hooks.py_docs.md)
- [stderr_callback_example.py](examples/stderr_callback_example.py_docs.md)
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)
- [client.py](src/claude_agent_sdk/client.py_docs.md)
- [query.py](src/claude_agent_sdk/query.py_docs.md)
- [test_subprocess_buffering.py](tests/test_subprocess_buffering.py_docs.md)
- [test_transport.py](tests/test_transport.py_docs.md)

### ClaudeCodeOptions

**Found in 2 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)
- [README.md](./README.md_docs.md)

### ClaudeSDKClient

**Found in 7 file(s):**
- [README.md](./README.md_docs.md)
- [test_include_partial_messages.py](e2e-tests/test_include_partial_messages.py_docs.md)
- [include_partial_messages.py](examples/include_partial_messages.py_docs.md)
- [mcp_calculator.py](examples/mcp_calculator.py_docs.md)
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)
- [client.py](src/claude_agent_sdk/client.py_docs.md)
- [query.py](src/claude_agent_sdk/query.py_docs.md)

### ClaudeSDKError

**Found in 1 file(s):**
- [_errors.py](src/claude_agent_sdk/_errors.py_docs.md)

### CLI

**Found in 16 file(s):**
- [include_partial_messages.py](examples/include_partial_messages.py_docs.md)
- [plugin_example.py](examples/plugin_example.py_docs.md)
- [stderr_callback_example.py](examples/stderr_callback_example.py_docs.md)
- [_errors.py](src/claude_agent_sdk/_errors.py_docs.md)
- [client.py](src/claude_agent_sdk/_internal/client.py_docs.md)
- [message_parser.py](src/claude_agent_sdk/_internal/message_parser.py_docs.md)
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)
- [client.py](src/claude_agent_sdk/client.py_docs.md)
- [query.py](src/claude_agent_sdk/query.py_docs.md)
- ... (16 total references)

### CLI.

**Found in 1 file(s):**
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)

### CLIConnectionError

**Found in 4 file(s):**
- [_errors.py](src/claude_agent_sdk/_errors.py_docs.md)
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)
- [client.py](src/claude_agent_sdk/client.py_docs.md)
- [test_transport.py](tests/test_transport.py_docs.md)

### CLIENT

**Found in 1 file(s):**
- [streaming_mode_ipython.py](examples/streaming_mode_ipython.py_docs.md)

### CLIJSONDecodeError

**Found in 3 file(s):**
- [_errors.py](src/claude_agent_sdk/_errors.py_docs.md)
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)
- [test_subprocess_buffering.py](tests/test_subprocess_buffering.py_docs.md)

### CLINotFoundError

**Found in 2 file(s):**
- [_errors.py](src/claude_agent_sdk/_errors.py_docs.md)
- [test_transport.py](tests/test_transport.py_docs.md)

### close

**Found in 4 file(s):**
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)
- [__init__.py](src/claude_agent_sdk/_internal/transport/__init__.py_docs.md)
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)
- [test_tool_callbacks.py](tests/test_tool_callbacks.py_docs.md)

### Code

**Found in 5 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)
- [README.md](./README.md_docs.md)
- [README.md](e2e-tests/README.md_docs.md)
- [greet.md](examples/plugins/demo-plugin/commands/greet.md_docs.md)
- [pyproject.toml](./pyproject.toml_docs.md)

### Code.

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### code_reviewer_example

**Found in 1 file(s):**
- [agents.py](examples/agents.py_docs.md)

### Codebase

**Found in 1 file(s):**
- [CLAUDE.md](./CLAUDE.md_docs.md)

### COLLECTING

**Found in 1 file(s):**
- [streaming_mode_ipython.py](examples/streaming_mode_ipython.py_docs.md)

### collections

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### collections.abc

**Found in 9 file(s):**
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)
- [client.py](src/claude_agent_sdk/_internal/client.py_docs.md)
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)
- [__init__.py](src/claude_agent_sdk/_internal/transport/__init__.py_docs.md)
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)
- [client.py](src/claude_agent_sdk/client.py_docs.md)
- [query.py](src/claude_agent_sdk/query.py_docs.md)
- [types.py](src/claude_agent_sdk/types.py_docs.md)
- [test_subprocess_buffering.py](tests/test_subprocess_buffering.py_docs.md)

### Command

**Found in 2 file(s):**
- [README.md](./README.md_docs.md)
- [greet.md](examples/plugins/demo-plugin/commands/greet.md_docs.md)

### Complete

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### COMPLETE

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### Comprehensive

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### comprehensive_hook

**Found in 1 file(s):**
- [test_tool_callbacks.py](tests/test_tool_callbacks.py_docs.md)

### Configuration

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### configured

**Found in 1 file(s):**
- [client.py](src/claude_agent_sdk/_internal/client.py_docs.md)

### connect

**Found in 4 file(s):**
- [__init__.py](src/claude_agent_sdk/_internal/transport/__init__.py_docs.md)
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)
- [client.py](src/claude_agent_sdk/client.py_docs.md)
- [test_tool_callbacks.py](tests/test_tool_callbacks.py_docs.md)

### Connection

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### Considerations

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### consume

**Found in 1 file(s):**
- [streaming_mode.py](examples/streaming_mode.py_docs.md)

### consume_messages

**Found in 2 file(s):**
- [streaming_mode.py](examples/streaming_mode.py_docs.md)
- [streaming_mode_ipython.py](examples/streaming_mode_ipython.py_docs.md)

### Content

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### Context

**Found in 2 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)
- [README.md](e2e-tests/README.md_docs.md)

### context_hook

**Found in 1 file(s):**
- [test_hooks.py](e2e-tests/test_hooks.py_docs.md)

### contextlib

**Found in 3 file(s):**
- [streaming_mode.py](examples/streaming_mode.py_docs.md)
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)

### control_protocol_generator

**Found in 1 file(s):**
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)

### ControlErrorResponse

**Found in 1 file(s):**
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### ControlResponse

**Found in 1 file(s):**
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### conversion_test_hook

**Found in 1 file(s):**
- [test_tool_callbacks.py](tests/test_tool_callbacks.py_docs.md)

### Copyright

**Found in 1 file(s):**
- [LICENSE](./LICENSE_docs.md)

### Correct

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### correctly

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### Cost

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### costs

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### Coverage

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### Create

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### create_message_stream

**Found in 1 file(s):**
- [streaming_mode.py](examples/streaming_mode.py_docs.md)

### create_mock_transport

**Found in 1 file(s):**
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)

### create_sdk_mcp_server

**Found in 1 file(s):**
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)

### Creating

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### CRITICAL

**Found in 1 file(s):**
- [hooks.py](examples/hooks.py_docs.md)

### Custom

**Found in 2 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)
- [README.md](./README.md_docs.md)


## D

### dataclass

**Found in 2 file(s):**
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### dataclasses

**Found in 5 file(s):**
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)
- [client.py](src/claude_agent_sdk/_internal/client.py_docs.md)
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)
- [client.py](src/claude_agent_sdk/client.py_docs.md)
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### DataStore

**Found in 1 file(s):**
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)

### datetime

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### DEBUG

**Found in 1 file(s):**
- [test_stderr_callback.py](e2e-tests/test_stderr_callback.py_docs.md)

### decimal

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### decorator

**Found in 1 file(s):**
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)

### DEFAULT_CLI_PATH

**Found in 2 file(s):**
- [test_subprocess_buffering.py](tests/test_subprocess_buffering.py_docs.md)
- [test_transport.py](tests/test_transport.py_docs.md)

### defaultdict

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### Define

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### denied

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### deny_callback

**Found in 1 file(s):**
- [test_tool_callbacks.py](tests/test_tool_callbacks.py_docs.md)

### Dependencies

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### Developers

**Found in 1 file(s):**
- [pyproject.toml](./pyproject.toml_docs.md)

### Development

**Found in 2 file(s):**
- [README.md](./README.md_docs.md)
- [pyproject.toml](./pyproject.toml_docs.md)

### Direct

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### Directory

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### disconnect

**Found in 1 file(s):**
- [client.py](src/claude_agent_sdk/client.py_docs.md)

### DISPLAY

**Found in 1 file(s):**
- [streaming_mode_ipython.py](examples/streaming_mode_ipython.py_docs.md)

### display_message

**Found in 4 file(s):**
- [hooks.py](examples/hooks.py_docs.md)
- [mcp_calculator.py](examples/mcp_calculator.py_docs.md)
- [streaming_mode.py](examples/streaming_mode.py_docs.md)
- [streaming_mode_trio.py](examples/streaming_mode_trio.py_docs.md)

### divide

**Found in 1 file(s):**
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)

### divide_numbers

**Found in 1 file(s):**
- [mcp_calculator.py](examples/mcp_calculator.py_docs.md)

### division

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### docstring

**Found in 1 file(s):**
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)

### Document

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### Documentation

**Found in 2 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)
- [pyproject.toml](./pyproject.toml_docs.md)

### DOCUMENTATION

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### documentation_writer_example

**Found in 1 file(s):**
- [agents.py](examples/agents.py_docs.md)

### done

**Found in 1 file(s):**
- [CLAUDE.md](./CLAUDE.md_docs.md)

### DOTALL

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)


## E

### e

**Found in 3 file(s):**
- [message_parser.py](src/claude_agent_sdk/_internal/message_parser.py_docs.md)
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)

### Each

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### Easier

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### echo_tool

**Found in 2 file(s):**
- [test_sdk_mcp_tools.py](e2e-tests/test_sdk_mcp_tools.py_docs.md)
- [test_sdk_mcp_integration.py](tests/test_sdk_mcp_integration.py_docs.md)

### End

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### End-to-End

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### end_input

**Found in 3 file(s):**
- [__init__.py](src/claude_agent_sdk/_internal/transport/__init__.py_docs.md)
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)
- [test_tool_callbacks.py](tests/test_tool_callbacks.py_docs.md)

### Ensure

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### Ensures

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### environment

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### environments

**Found in 1 file(s):**
- [.gitignore](./.gitignore_docs.md)

### Error

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### ERROR

**Found in 4 file(s):**
- [hooks.py](examples/hooks.py_docs.md)
- [stderr_callback_example.py](examples/stderr_callback_example.py_docs.md)
- [streaming_mode_ipython.py](examples/streaming_mode_ipython.py_docs.md)
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### error

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### error_callback

**Found in 1 file(s):**
- [test_tool_callbacks.py](tests/test_tool_callbacks.py_docs.md)

### errors

**Found in 2 file(s):**
- [README.md](e2e-tests/README.md_docs.md)
- [pyproject.toml](./pyproject.toml_docs.md)

### event_loop_policy

**Found in 1 file(s):**
- [conftest.py](e2e-tests/conftest.py_docs.md)

### Example

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### example_async_iterable_prompt

**Found in 1 file(s):**
- [streaming_mode.py](examples/streaming_mode.py_docs.md)

### example_bash_command

**Found in 1 file(s):**
- [streaming_mode.py](examples/streaming_mode.py_docs.md)

### example_basic_streaming

**Found in 1 file(s):**
- [streaming_mode.py](examples/streaming_mode.py_docs.md)

### example_concurrent_responses

**Found in 1 file(s):**
- [streaming_mode.py](examples/streaming_mode.py_docs.md)

### example_continue_control

**Found in 1 file(s):**
- [hooks.py](examples/hooks.py_docs.md)

### example_control_protocol

**Found in 1 file(s):**
- [streaming_mode.py](examples/streaming_mode.py_docs.md)

### example_decision_fields

**Found in 1 file(s):**
- [hooks.py](examples/hooks.py_docs.md)

### example_default

**Found in 1 file(s):**
- [setting_sources.py](examples/setting_sources.py_docs.md)

### example_error_handling

**Found in 1 file(s):**
- [streaming_mode.py](examples/streaming_mode.py_docs.md)

### example_manual_message_handling

**Found in 1 file(s):**
- [streaming_mode.py](examples/streaming_mode.py_docs.md)

### example_multi_turn_conversation

**Found in 1 file(s):**
- [streaming_mode.py](examples/streaming_mode.py_docs.md)

### example_posttooluse

**Found in 1 file(s):**
- [hooks.py](examples/hooks.py_docs.md)

### example_pretooluse

**Found in 1 file(s):**
- [hooks.py](examples/hooks.py_docs.md)

### example_project_and_user

**Found in 1 file(s):**
- [setting_sources.py](examples/setting_sources.py_docs.md)

### example_user_only

**Found in 1 file(s):**
- [setting_sources.py](examples/setting_sources.py_docs.md)

### example_userpromptsubmit

**Found in 1 file(s):**
- [hooks.py](examples/hooks.py_docs.md)

### example_with_interrupt

**Found in 1 file(s):**
- [streaming_mode.py](examples/streaming_mode.py_docs.md)

### example_with_options

**Found in 1 file(s):**
- [streaming_mode.py](examples/streaming_mode.py_docs.md)

### Examples

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### executes

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### Expected

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### Explicit

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### exponentiation

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### Extended

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### External

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### Extract

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### extract_keywords_from_python

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### extract_keywords_generic

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### extract_slash_commands

**Found in 1 file(s):**
- [setting_sources.py](examples/setting_sources.py_docs.md)


## F

### fail

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### fail_tool

**Found in 1 file(s):**
- [test_sdk_mcp_integration.py](tests/test_sdk_mcp_integration.py_docs.md)

### Failed

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### Fallback

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### Features

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### file

**Found in 1 file(s):**
- [CLAUDE.md](./CLAUDE.md_docs.md)

### files

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### Fix

**Found in 2 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)
- [pre-push](scripts/pre-push_docs.md)

### Fixed

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### Fixes

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### flake8-bugbear

**Found in 1 file(s):**
- [pyproject.toml](./pyproject.toml_docs.md)

### flake8-comprehensions

**Found in 1 file(s):**
- [pyproject.toml](./pyproject.toml_docs.md)

### flake8-simplify

**Found in 1 file(s):**
- [pyproject.toml](./pyproject.toml_docs.md)

### flake8-use-pathlib

**Found in 1 file(s):**
- [pyproject.toml](./pyproject.toml_docs.md)

### For

**Found in 2 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)
- [README.md](./README.md_docs.md)

### FOR

**Found in 1 file(s):**
- [streaming_mode_ipython.py](examples/streaming_mode_ipython.py_docs.md)

### for

**Found in 2 file(s):**
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)

### format

**Found in 1 file(s):**
- [pre-push](scripts/pre-push_docs.md)

### formatter)

**Found in 1 file(s):**
- [pyproject.toml](./pyproject.toml_docs.md)

### from

**Found in 1 file(s):**
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)


## G

### generate_all

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### generate_chart

**Found in 1 file(s):**
- [test_sdk_mcp_integration.py](tests/test_sdk_mcp_integration.py_docs.md)

### generate_file_docs

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### generate_folder_docs

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### generate_readme

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### generate_verification_report

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### GENERATION

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### generic

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### get_git_sha

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### get_next_message

**Found in 1 file(s):**
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)

### get_response

**Found in 1 file(s):**
- [streaming_mode_ipython.py](examples/streaming_mode_ipython.py_docs.md)

### get_server_info

**Found in 1 file(s):**
- [client.py](src/claude_agent_sdk/client.py_docs.md)

### GitHub

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### Granular

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### Greet

**Found in 2 file(s):**
- [README.md](./README.md_docs.md)
- [greet.md](examples/plugins/demo-plugin/commands/greet.md_docs.md)

### greet

**Found in 1 file(s):**
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)

### greet_tool

**Found in 1 file(s):**
- [test_sdk_mcp_tools.py](e2e-tests/test_sdk_mcp_tools.py_docs.md)

### greet_user

**Found in 1 file(s):**
- [test_sdk_mcp_integration.py](tests/test_sdk_mcp_integration.py_docs.md)

### Guide

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)


## H

### Handling

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### HANDLING

**Found in 1 file(s):**
- [streaming_mode_ipython.py](examples/streaming_mode_ipython.py_docs.md)

### hashlib

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### HEAD

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### headings

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### Hello

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### HOME

**Found in 1 file(s):**
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)

### Homepage

**Found in 1 file(s):**
- [pyproject.toml](./pyproject.toml_docs.md)

### Hook

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### hook

**Found in 2 file(s):**
- [initial-setup.sh](scripts/initial-setup.sh_docs.md)
- [pre-push](scripts/pre-push_docs.md)

### HookContext

**Found in 1 file(s):**
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### HookMatcher

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### Hooks

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### hooks

**Found in 2 file(s):**
- [hooks.py](examples/hooks.py_docs.md)
- [initial-setup.sh](scripts/initial-setup.sh_docs.md)

### HTTP

**Found in 1 file(s):**
- [types.py](src/claude_agent_sdk/types.py_docs.md)


## I

### ID

**Found in 3 file(s):**
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)
- [types.py](src/claude_agent_sdk/types.py_docs.md)
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)

### IDEs

**Found in 1 file(s):**
- [.gitignore](./.gitignore_docs.md)

### If

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### ImageContent

**Found in 1 file(s):**
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)

### IMPORTANT

**Found in 5 file(s):**
- [setting_sources.py](examples/setting_sources.py_docs.md)
- [streaming_mode.py](examples/streaming_mode.py_docs.md)
- [streaming_mode_ipython.py](examples/streaming_mode_ipython.py_docs.md)
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### Important

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### Improve

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### Improvements

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### In

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### in

**Found in 3 file(s):**
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)
- [__init__.py](src/claude_agent_sdk/_internal/transport/__init__.py_docs.md)
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)

### In-Process

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### In-process

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### incur

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### INFO

**Found in 1 file(s):**
- [hooks.py](examples/hooks.py_docs.md)

### Initial

**Found in 1 file(s):**
- [initial-setup.sh](scripts/initial-setup.sh_docs.md)

### initialize

**Found in 1 file(s):**
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)

### Install

**Found in 2 file(s):**
- [README.md](e2e-tests/README.md_docs.md)
- [initial-setup.sh](scripts/initial-setup.sh_docs.md)

### Installation

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### Installing

**Found in 1 file(s):**
- [initial-setup.sh](scripts/initial-setup.sh_docs.md)

### installing

**Found in 1 file(s):**
- [initial-setup.sh](scripts/initial-setup.sh_docs.md)

### Integration

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### Intended

**Found in 1 file(s):**
- [pyproject.toml](./pyproject.toml_docs.md)

### Internal

**Found in 2 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)
- [CLAUDE.md](./CLAUDE.md_docs.md)

### Internal/Other

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### InternalClient

**Found in 2 file(s):**
- [client.py](src/claude_agent_sdk/_internal/client.py_docs.md)
- [query.py](src/claude_agent_sdk/query.py_docs.md)

### INTERRUPT

**Found in 1 file(s):**
- [streaming_mode_ipython.py](examples/streaming_mode_ipython.py_docs.md)

### interrupt

**Found in 2 file(s):**
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)
- [client.py](src/claude_agent_sdk/client.py_docs.md)

### INTO

**Found in 1 file(s):**
- [streaming_mode_ipython.py](examples/streaming_mode_ipython.py_docs.md)

### Introduce

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### Introducing

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### IPC

**Found in 1 file(s):**
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)

### is_ready

**Found in 3 file(s):**
- [__init__.py](src/claude_agent_sdk/_internal/transport/__init__.py_docs.md)
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)
- [test_tool_callbacks.py](tests/test_tool_callbacks.py_docs.md)

### is_text_file

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### Isolation

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### isort

**Found in 1 file(s):**
- [pyproject.toml](./pyproject.toml_docs.md)

### Issues

**Found in 1 file(s):**
- [pyproject.toml](./pyproject.toml_docs.md)

### issues

**Found in 1 file(s):**
- [CLAUDE.md](./CLAUDE.md_docs.md)

### It

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### ITERABLE

**Found in 1 file(s):**
- [streaming_mode_ipython.py](examples/streaming_mode_ipython.py_docs.md)


## J

### JSON

**Found in 12 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)
- [README.md](./README.md_docs.md)
- [test_structured_output.py](e2e-tests/test_structured_output.py_docs.md)
- [generate_docs.py](scripts/generate_docs.py_docs.md)
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)
- [_errors.py](src/claude_agent_sdk/_errors.py_docs.md)
- [__init__.py](src/claude_agent_sdk/_internal/transport/__init__.py_docs.md)
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)
- [test_errors.py](tests/test_errors.py_docs.md)
- [test_subprocess_buffering.py](tests/test_subprocess_buffering.py_docs.md)
- ... (12 total references)

### json

**Found in 10 file(s):**
- [tool_permission_callback.py](examples/tool_permission_callback.py_docs.md)
- [generate_docs.py](scripts/generate_docs.py_docs.md)
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)
- [client.py](src/claude_agent_sdk/client.py_docs.md)
- [test_errors.py](tests/test_errors.py_docs.md)
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)
- [test_subprocess_buffering.py](tests/test_subprocess_buffering.py_docs.md)
- [test_tool_callbacks.py](tests/test_tool_callbacks.py_docs.md)
- [test_transport.py](tests/test_transport.py_docs.md)

### JSONRPC

**Found in 1 file(s):**
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)


## K

### Keep

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### Key

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)


## L

### Language

**Found in 1 file(s):**
- [pyproject.toml](./pyproject.toml_docs.md)

### Learn

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### License

**Found in 3 file(s):**
- [LICENSE](./LICENSE_docs.md)
- [README.md](./README.md_docs.md)
- [pyproject.toml](./pyproject.toml_docs.md)

### line

**Found in 1 file(s):**
- [pyproject.toml](./pyproject.toml_docs.md)

### Lint

**Found in 1 file(s):**
- [CLAUDE.md](./CLAUDE.md_docs.md)

### lint

**Found in 1 file(s):**
- [pre-push](scripts/pre-push_docs.md)

### LIST

**Found in 1 file(s):**
- [streaming_mode_ipython.py](examples/streaming_mode_ipython.py_docs.md)

### List

**Found in 1 file(s):**
- [test_include_partial_messages.py](e2e-tests/test_include_partial_messages.py_docs.md)

### list_tools

**Found in 1 file(s):**
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)

### ListToolsRequest

**Found in 1 file(s):**
- [test_sdk_mcp_integration.py](tests/test_sdk_mcp_integration.py_docs.md)

### Local

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### local

**Found in 1 file(s):**
- [test_agents_and_settings.py](e2e-tests/test_agents_and_settings.py_docs.md)

### logging

**Found in 4 file(s):**
- [hooks.py](examples/hooks.py_docs.md)
- [message_parser.py](src/claude_agent_sdk/_internal/message_parser.py_docs.md)
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)

### long

**Found in 1 file(s):**
- [pyproject.toml](./pyproject.toml_docs.md)


## M

### Main

**Found in 1 file(s):**
- [CLAUDE.md](./CLAUDE.md_docs.md)

### main

**Found in 12 file(s):**
- [agents.py](examples/agents.py_docs.md)
- [hooks.py](examples/hooks.py_docs.md)
- [include_partial_messages.py](examples/include_partial_messages.py_docs.md)
- [max_budget_usd.py](examples/max_budget_usd.py_docs.md)
- [mcp_calculator.py](examples/mcp_calculator.py_docs.md)
- [plugin_example.py](examples/plugin_example.py_docs.md)
- [quick_start.py](examples/quick_start.py_docs.md)
- [setting_sources.py](examples/setting_sources.py_docs.md)
- [stderr_callback_example.py](examples/stderr_callback_example.py_docs.md)
- [streaming_mode.py](examples/streaming_mode.py_docs.md)
- ... (12 total references)

### make

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### make_options

**Found in 2 file(s):**
- [test_subprocess_buffering.py](tests/test_subprocess_buffering.py_docs.md)
- [test_transport.py](tests/test_transport.py_docs.md)

### Management

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### manages

**Found in 1 file(s):**
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)

### Manual

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### Mark

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### marker

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### math

**Found in 1 file(s):**
- [mcp_calculator.py](examples/mcp_calculator.py_docs.md)

### Max

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### MAX_THINKING_TOKENS

**Found in 2 file(s):**
- [test_include_partial_messages.py](e2e-tests/test_include_partial_messages.py_docs.md)
- [include_partial_messages.py](examples/include_partial_messages.py_docs.md)

### MCP

**Found in 8 file(s):**
- [test_sdk_mcp_tools.py](e2e-tests/test_sdk_mcp_tools.py_docs.md)
- [mcp_calculator.py](examples/mcp_calculator.py_docs.md)
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)
- [client.py](src/claude_agent_sdk/_internal/client.py_docs.md)
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)
- [client.py](src/claude_agent_sdk/client.py_docs.md)
- [types.py](src/claude_agent_sdk/types.py_docs.md)
- [test_sdk_mcp_integration.py](tests/test_sdk_mcp_integration.py_docs.md)

### mcp.server

**Found in 3 file(s):**
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### mcp.types

**Found in 3 file(s):**
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)
- [test_sdk_mcp_integration.py](tests/test_sdk_mcp_integration.py_docs.md)

### McpHttpServerConfig

**Found in 1 file(s):**
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### McpSdkServerConfig

**Found in 1 file(s):**
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### McpSSEServerConfig

**Found in 1 file(s):**
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### McpStdioServerConfig

**Found in 1 file(s):**
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### Merged

**Found in 2 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)
- [README.md](./README.md_docs.md)

### Message

**Found in 3 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)
- [CLAUDE.md](./CLAUDE.md_docs.md)
- [README.md](./README.md_docs.md)

### message_generator

**Found in 1 file(s):**
- [streaming_mode_ipython.py](examples/streaming_mode_ipython.py_docs.md)

### message_stream

**Found in 1 file(s):**
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)

### MessageParseError

**Found in 3 file(s):**
- [_errors.py](src/claude_agent_sdk/_errors.py_docs.md)
- [message_parser.py](src/claude_agent_sdk/_internal/message_parser.py_docs.md)
- [test_message_parser.py](tests/test_message_parser.py_docs.md)

### MESSAGES

**Found in 1 file(s):**
- [streaming_mode_ipython.py](examples/streaming_mode_ipython.py_docs.md)

### Migrating

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### Migration

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### mimetypes

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### Minimum

**Found in 1 file(s):**
- [CHANGELOG.md](./CHANGELOG.md_docs.md)

### MINIMUM_CLAUDE_CODE_VERSION

**Found in 1 file(s):**
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)

### Mixed

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### mock_build_command

**Found in 1 file(s):**
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)

### mock_generator

**Found in 1 file(s):**
- [test_client.py](tests/test_client.py_docs.md)

### mock_receive

**Found in 3 file(s):**
- [test_client.py](tests/test_client.py_docs.md)
- [test_integration.py](tests/test_integration.py_docs.md)
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)

### mock_write

**Found in 1 file(s):**
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)

### MockTextReceiveStream

**Found in 1 file(s):**
- [test_subprocess_buffering.py](tests/test_subprocess_buffering.py_docs.md)

### MockTransport

**Found in 1 file(s):**
- [test_tool_callbacks.py](tests/test_tool_callbacks.py_docs.md)

### Model

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### modify_callback

**Found in 1 file(s):**
- [test_tool_callbacks.py](tests/test_tool_callbacks.py_docs.md)

### multi_turn_conversation

**Found in 1 file(s):**
- [streaming_mode_trio.py](examples/streaming_mode_trio.py_docs.md)

### MULTILINE

**Found in 2 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)
- [update_version.py](scripts/update_version.py_docs.md)

### MULTIPLE

**Found in 1 file(s):**
- [streaming_mode_ipython.py](examples/streaming_mode_ipython.py_docs.md)

### multiple

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### multiple_agents_example

**Found in 1 file(s):**
- [agents.py](examples/agents.py_docs.md)

### multiply

**Found in 1 file(s):**
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)

### multiply_numbers

**Found in 1 file(s):**
- [mcp_calculator.py](examples/mcp_calculator.py_docs.md)

### my_callback

**Found in 1 file(s):**
- [test_tool_callbacks.py](tests/test_tool_callbacks.py_docs.md)

### my_hook

**Found in 1 file(s):**
- [test_tool_callbacks.py](tests/test_tool_callbacks.py_docs.md)

### my_permission_callback

**Found in 1 file(s):**
- [tool_permission_callback.py](examples/tool_permission_callback.py_docs.md)

### MY_TEST_VAR

**Found in 1 file(s):**
- [test_transport.py](tests/test_transport.py_docs.md)

### MyCustomTransport

**Found in 1 file(s):**
- [query.py](src/claude_agent_sdk/query.py_docs.md)


## N

### names

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### New

**Found in 2 file(s):**
- [README.md](./README.md_docs.md)
- [README.md](e2e-tests/README.md_docs.md)

### No

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### NO

**Found in 1 file(s):**
- [setting_sources.py](examples/setting_sources.py_docs.md)

### no_system_prompt

**Found in 1 file(s):**
- [system_prompt.py](examples/system_prompt.py_docs.md)

### Node

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### NotRequired

**Found in 1 file(s):**
- [types.py](src/claude_agent_sdk/types.py_docs.md)


## O

### OF

**Found in 1 file(s):**
- [streaming_mode_ipython.py](examples/streaming_mode_ipython.py_docs.md)

### One

**Found in 1 file(s):**
- [CLAUDE.md](./CLAUDE.md_docs.md)

### only:

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### options

**Found in 1 file(s):**
- [client.py](src/claude_agent_sdk/client.py_docs.md)

### os

**Found in 7 file(s):**
- [conftest.py](e2e-tests/conftest.py_docs.md)
- [generate_docs.py](scripts/generate_docs.py_docs.md)
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)
- [client.py](src/claude_agent_sdk/client.py_docs.md)
- [query.py](src/claude_agent_sdk/query.py_docs.md)
- [test_transport.py](tests/test_transport.py_docs.md)

### output_format

**Found in 1 file(s):**
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)

### Over

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)


## P

### parse_message

**Found in 4 file(s):**
- [client.py](src/claude_agent_sdk/_internal/client.py_docs.md)
- [message_parser.py](src/claude_agent_sdk/_internal/message_parser.py_docs.md)
- [client.py](src/claude_agent_sdk/client.py_docs.md)
- [test_message_parser.py](tests/test_message_parser.py_docs.md)

### Path

**Found in 11 file(s):**
- [README.md](./README.md_docs.md)
- [test_agents_and_settings.py](e2e-tests/test_agents_and_settings.py_docs.md)
- [plugin_example.py](examples/plugin_example.py_docs.md)
- [setting_sources.py](examples/setting_sources.py_docs.md)
- [generate_docs.py](scripts/generate_docs.py_docs.md)
- [update_version.py](scripts/update_version.py_docs.md)
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)
- [types.py](src/claude_agent_sdk/types.py_docs.md)
- [test_changelog.py](tests/test_changelog.py_docs.md)
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)
- ... (11 total references)

### PATH

**Found in 2 file(s):**
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)
- [test_transport.py](tests/test_transport.py_docs.md)

### Path("/path/to/project")

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### pathlib

**Found in 10 file(s):**
- [test_agents_and_settings.py](e2e-tests/test_agents_and_settings.py_docs.md)
- [plugin_example.py](examples/plugin_example.py_docs.md)
- [setting_sources.py](examples/setting_sources.py_docs.md)
- [generate_docs.py](scripts/generate_docs.py_docs.md)
- [update_version.py](scripts/update_version.py_docs.md)
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)
- [types.py](src/claude_agent_sdk/types.py_docs.md)
- [test_changelog.py](tests/test_changelog.py_docs.md)
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)
- [test_transport.py](tests/test_transport.py_docs.md)

### PATTERN

**Found in 1 file(s):**
- [streaming_mode_ipython.py](examples/streaming_mode_ipython.py_docs.md)

### pep8-naming

**Found in 1 file(s):**
- [pyproject.toml](./pyproject.toml_docs.md)

### Permission

**Found in 2 file(s):**
- [LICENSE](./LICENSE_docs.md)
- [README.md](e2e-tests/README.md_docs.md)

### permission

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### permission_callback

**Found in 1 file(s):**
- [test_tool_permissions.py](e2e-tests/test_tool_permissions.py_docs.md)

### PERSISTENT

**Found in 1 file(s):**
- [streaming_mode_ipython.py](examples/streaming_mode_ipython.py_docs.md)

### PIPE

**Found in 1 file(s):**
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)

### plan.

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### platform

**Found in 1 file(s):**
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)

### Please

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### plugin_example

**Found in 1 file(s):**
- [plugin_example.py](examples/plugin_example.py_docs.md)

### PNG

**Found in 1 file(s):**
- [test_sdk_mcp_integration.py](tests/test_sdk_mcp_integration.py_docs.md)

### post_tool_hook

**Found in 1 file(s):**
- [test_hooks.py](e2e-tests/test_hooks.py_docs.md)

### PostToolUseHookInput

**Found in 1 file(s):**
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### PostToolUseHookSpecificOutput

**Found in 1 file(s):**
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### power

**Found in 1 file(s):**
- [mcp_calculator.py](examples/mcp_calculator.py_docs.md)

### Pre

**Found in 1 file(s):**
- [pre-push](scripts/pre-push_docs.md)

### pre-push

**Found in 1 file(s):**
- [initial-setup.sh](scripts/initial-setup.sh_docs.md)

### Pre-push

**Found in 1 file(s):**
- [pre-push](scripts/pre-push_docs.md)

### PreCompactHookInput

**Found in 1 file(s):**
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### Prerequisites

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### Prerequisites:

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### preset_system_prompt

**Found in 1 file(s):**
- [system_prompt.py](examples/system_prompt.py_docs.md)

### preset_with_append

**Found in 1 file(s):**
- [system_prompt.py](examples/system_prompt.py_docs.md)

### PreToolUse

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)

### PreToolUseHookInput

**Found in 1 file(s):**
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### PreToolUseHookSpecificOutput

**Found in 1 file(s):**
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### previous

**Found in 1 file(s):**
- [test_integration.py](tests/test_integration.py_docs.md)

### pricing

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### Process

**Found in 2 file(s):**
- [README.md](./README.md_docs.md)
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)

### process_query

**Found in 1 file(s):**
- [client.py](src/claude_agent_sdk/_internal/client.py_docs.md)

### ProcessError

**Found in 2 file(s):**
- [README.md](./README.md_docs.md)
- [_errors.py](src/claude_agent_sdk/_errors.py_docs.md)

### Programming

**Found in 1 file(s):**
- [pyproject.toml](./pyproject.toml_docs.md)

### prompts

**Found in 1 file(s):**
- [query.py](src/claude_agent_sdk/query.py_docs.md)

### Protocol

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### Pushes

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### PWD

**Found in 1 file(s):**
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)

### pycodestyle

**Found in 1 file(s):**
- [pyproject.toml](./pyproject.toml_docs.md)

### pyflakes

**Found in 1 file(s):**
- [pyproject.toml](./pyproject.toml_docs.md)

### pytest

**Found in 16 file(s):**
- [conftest.py](e2e-tests/conftest.py_docs.md)
- [test_agents_and_settings.py](e2e-tests/test_agents_and_settings.py_docs.md)
- [test_dynamic_control.py](e2e-tests/test_dynamic_control.py_docs.md)
- [test_hooks.py](e2e-tests/test_hooks.py_docs.md)
- [test_include_partial_messages.py](e2e-tests/test_include_partial_messages.py_docs.md)
- [test_sdk_mcp_tools.py](e2e-tests/test_sdk_mcp_tools.py_docs.md)
- [test_stderr_callback.py](e2e-tests/test_stderr_callback.py_docs.md)
- [test_structured_output.py](e2e-tests/test_structured_output.py_docs.md)
- [test_tool_permissions.py](e2e-tests/test_tool_permissions.py_docs.md)
- [test_integration.py](tests/test_integration.py_docs.md)
- ... (16 total references)

### pytest_configure

**Found in 1 file(s):**
- [conftest.py](e2e-tests/conftest.py_docs.md)

### Python

**Found in 5 file(s):**
- [.gitignore](./.gitignore_docs.md)
- [README.md](./README.md_docs.md)
- [greet.md](examples/plugins/demo-plugin/commands/greet.md_docs.md)
- [pyproject.toml](./pyproject.toml_docs.md)
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### pyupgrade

**Found in 1 file(s):**
- [pyproject.toml](./pyproject.toml_docs.md)


## Q

### Query

**Found in 4 file(s):**
- [client.py](src/claude_agent_sdk/_internal/client.py_docs.md)
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)
- [client.py](src/claude_agent_sdk/client.py_docs.md)
- [test_tool_callbacks.py](tests/test_tool_callbacks.py_docs.md)

### query

**Found in 3 file(s):**
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)
- [client.py](src/claude_agent_sdk/client.py_docs.md)
- [query.py](src/claude_agent_sdk/query.py_docs.md)

### QUESTIONS

**Found in 1 file(s):**
- [streaming_mode_ipython.py](examples/streaming_mode_ipython.py_docs.md)

### Quick

**Found in 1 file(s):**
- [README.md](./README.md_docs.md)


## R

### re

**Found in 4 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)
- [update_version.py](scripts/update_version.py_docs.md)
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)
- [test_changelog.py](tests/test_changelog.py_docs.md)

### read_messages

**Found in 3 file(s):**
- [__init__.py](src/claude_agent_sdk/_internal/transport/__init__.py_docs.md)
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)
- [test_tool_callbacks.py](tests/test_tool_callbacks.py_docs.md)

### README

**Found in 3 file(s):**
- [test_structured_output.py](e2e-tests/test_structured_output.py_docs.md)
- [max_budget_usd.py](examples/max_budget_usd.py_docs.md)
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### REAL

**Found in 1 file(s):**
- [streaming_mode_ipython.py](examples/streaming_mode_ipython.py_docs.md)

### receive_messages

**Found in 3 file(s):**
- [streaming_mode.py](examples/streaming_mode.py_docs.md)
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)
- [client.py](src/claude_agent_sdk/client.py_docs.md)

### receive_response

**Found in 1 file(s):**
- [client.py](src/claude_agent_sdk/client.py_docs.md)

### REPL

**Found in 1 file(s):**
- [query.py](src/claude_agent_sdk/query.py_docs.md)

### replace

**Found in 2 file(s):**
- [client.py](src/claude_agent_sdk/_internal/client.py_docs.md)
- [client.py](src/claude_agent_sdk/client.py_docs.md)

### RepoDocGenerator

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### required"

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### Requirements

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### results

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### review_tool_output

**Found in 1 file(s):**
- [hooks.py](examples/hooks.py_docs.md)

### ruff

**Found in 1 file(s):**
- [pre-push](scripts/pre-push_docs.md)

### Run

**Found in 3 file(s):**
- [CLAUDE.md](./CLAUDE.md_docs.md)
- [README.md](e2e-tests/README.md_docs.md)
- [pre-push](scripts/pre-push_docs.md)

### Running

**Found in 2 file(s):**
- [README.md](e2e-tests/README.md_docs.md)
- [pre-push](scripts/pre-push_docs.md)


## S

### save_manifest

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### scan_repository

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### script

**Found in 1 file(s):**
- [initial-setup.sh](scripts/initial-setup.sh_docs.md)

### SDK

**Found in 28 file(s):**
- [test_include_partial_messages.py](e2e-tests/test_include_partial_messages.py_docs.md)
- [test_sdk_mcp_tools.py](e2e-tests/test_sdk_mcp_tools.py_docs.md)
- [agents.py](examples/agents.py_docs.md)
- [hooks.py](examples/hooks.py_docs.md)
- [include_partial_messages.py](examples/include_partial_messages.py_docs.md)
- [mcp_calculator.py](examples/mcp_calculator.py_docs.md)
- [plugin_example.py](examples/plugin_example.py_docs.md)
- [quick_start.py](examples/quick_start.py_docs.md)
- [setting_sources.py](examples/setting_sources.py_docs.md)
- [streaming_mode.py](examples/streaming_mode.py_docs.md)
- ... (28 total references)

### sdk_tool

**Found in 1 file(s):**
- [test_sdk_mcp_integration.py](tests/test_sdk_mcp_integration.py_docs.md)

### SDKControlInitializeRequest

**Found in 1 file(s):**
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### SDKControlInterruptRequest

**Found in 1 file(s):**
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### SDKControlMcpMessageRequest

**Found in 1 file(s):**
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### SDKControlPermissionRequest

**Found in 1 file(s):**
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### SDKControlRequest

**Found in 1 file(s):**
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### SDKControlResponse

**Found in 1 file(s):**
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### SDKControlSetPermissionModeRequest

**Found in 1 file(s):**
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### SDKHookCallbackRequest

**Found in 1 file(s):**
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### SdkPluginConfig

**Found in 1 file(s):**
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### Secrets

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### self._exit_error

**Found in 1 file(s):**
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)

### send_and_receive

**Found in 1 file(s):**
- [streaming_mode_ipython.py](examples/streaming_mode_ipython.py_docs.md)

### SENDING

**Found in 1 file(s):**
- [streaming_mode_ipython.py](examples/streaming_mode_ipython.py_docs.md)

### Server

**Found in 3 file(s):**
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### SessionStartHookSpecificOutput

**Found in 1 file(s):**
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### Set

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### set_model

**Found in 2 file(s):**
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)
- [client.py](src/claude_agent_sdk/client.py_docs.md)

### set_permission_mode

**Found in 2 file(s):**
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)
- [client.py](src/claude_agent_sdk/client.py_docs.md)

### Setting

**Found in 1 file(s):**
- [initial-setup.sh](scripts/initial-setup.sh_docs.md)

### Setup

**Found in 1 file(s):**
- [initial-setup.sh](scripts/initial-setup.sh_docs.md)

### setup

**Found in 1 file(s):**
- [initial-setup.sh](scripts/initial-setup.sh_docs.md)

### setup_method

**Found in 1 file(s):**
- [test_changelog.py](tests/test_changelog.py_docs.md)

### SHA

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### shutil

**Found in 1 file(s):**
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)

### Software

**Found in 1 file(s):**
- [LICENSE](./LICENSE_docs.md)

### specific

**Found in 1 file(s):**
- [CLAUDE.md](./CLAUDE.md_docs.md)

### square_root

**Found in 1 file(s):**
- [mcp_calculator.py](examples/mcp_calculator.py_docs.md)

### src/)

**Found in 1 file(s):**
- [CLAUDE.md](./CLAUDE.md_docs.md)

### SSE

**Found in 1 file(s):**
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### start

**Found in 1 file(s):**
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)

### Status

**Found in 1 file(s):**
- [pyproject.toml](./pyproject.toml_docs.md)

### stderr_callback

**Found in 1 file(s):**
- [stderr_callback_example.py](examples/stderr_callback_example.py_docs.md)

### stop_on_error_hook

**Found in 1 file(s):**
- [hooks.py](examples/hooks.py_docs.md)

### StopHookInput

**Found in 1 file(s):**
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### stream_input

**Found in 1 file(s):**
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)

### STREAMING

**Found in 1 file(s):**
- [streaming_mode_ipython.py](examples/streaming_mode_ipython.py_docs.md)

### strict_approval_hook

**Found in 1 file(s):**
- [hooks.py](examples/hooks.py_docs.md)

### string_system_prompt

**Found in 1 file(s):**
- [system_prompt.py](examples/system_prompt.py_docs.md)

### Structure

**Found in 1 file(s):**
- [CLAUDE.md](./CLAUDE.md_docs.md)

### style

**Found in 1 file(s):**
- [CLAUDE.md](./CLAUDE.md_docs.md)

### SubagentStopHookInput

**Found in 1 file(s):**
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### subprocess

**Found in 2 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)

### SubprocessCLITransport

**Found in 5 file(s):**
- [client.py](src/claude_agent_sdk/_internal/client.py_docs.md)
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)
- [client.py](src/claude_agent_sdk/client.py_docs.md)
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)
- [test_transport.py](tests/test_transport.py_docs.md)

### subtract_numbers

**Found in 1 file(s):**
- [mcp_calculator.py](examples/mcp_calculator.py_docs.md)

### suppress

**Found in 2 file(s):**
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)

### SyncHookJSONOutput

**Found in 1 file(s):**
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### sys

**Found in 9 file(s):**
- [test_agents_and_settings.py](e2e-tests/test_agents_and_settings.py_docs.md)
- [hooks.py](examples/hooks.py_docs.md)
- [setting_sources.py](examples/setting_sources.py_docs.md)
- [streaming_mode.py](examples/streaming_mode.py_docs.md)
- [generate_docs.py](scripts/generate_docs.py_docs.md)
- [update_version.py](scripts/update_version.py_docs.md)
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)
- [types.py](src/claude_agent_sdk/types.py_docs.md)
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)

### system

**Found in 1 file(s):**
- [setting_sources.py](examples/setting_sources.py_docs.md)

### SystemPromptPreset

**Found in 1 file(s):**
- [types.py](src/claude_agent_sdk/types.py_docs.md)


## T

### Tell

**Found in 1 file(s):**
- [greet.md](examples/plugins/demo-plugin/commands/greet.md_docs.md)

### tempfile

**Found in 4 file(s):**
- [test_agents_and_settings.py](e2e-tests/test_agents_and_settings.py_docs.md)
- [test_structured_output.py](e2e-tests/test_structured_output.py_docs.md)
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)

### test

**Found in 1 file(s):**
- [CLAUDE.md](./CLAUDE.md_docs.md)

### Test

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### test_agent_definition

**Found in 1 file(s):**
- [test_agents_and_settings.py](e2e-tests/test_agents_and_settings.py_docs.md)

### test_assistant_message_with_text

**Found in 1 file(s):**
- [test_types.py](tests/test_types.py_docs.md)

### test_assistant_message_with_thinking

**Found in 1 file(s):**
- [test_types.py](tests/test_types.py_docs.md)

### test_async_hook_output

**Found in 1 file(s):**
- [test_tool_callbacks.py](tests/test_tool_callbacks.py_docs.md)

### test_auto_connect_with_context_manager

**Found in 1 file(s):**
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)

### test_base_error

**Found in 1 file(s):**
- [test_errors.py](tests/test_errors.py_docs.md)

### test_buffer_size_exceeded

**Found in 1 file(s):**
- [test_subprocess_buffering.py](tests/test_subprocess_buffering.py_docs.md)

### test_buffer_size_option

**Found in 1 file(s):**
- [test_subprocess_buffering.py](tests/test_subprocess_buffering.py_docs.md)

### test_build_command_basic

**Found in 1 file(s):**
- [test_transport.py](tests/test_transport.py_docs.md)

### test_build_command_with_add_dirs

**Found in 1 file(s):**
- [test_transport.py](tests/test_transport.py_docs.md)

### test_build_command_with_extra_args

**Found in 1 file(s):**
- [test_transport.py](tests/test_transport.py_docs.md)

### test_build_command_with_fallback_model

**Found in 1 file(s):**
- [test_transport.py](tests/test_transport.py_docs.md)

### test_build_command_with_max_thinking_tokens

**Found in 1 file(s):**
- [test_transport.py](tests/test_transport.py_docs.md)

### test_build_command_with_mcp_servers

**Found in 1 file(s):**
- [test_transport.py](tests/test_transport.py_docs.md)

### test_build_command_with_mcp_servers_as_file_path

**Found in 1 file(s):**
- [test_transport.py](tests/test_transport.py_docs.md)

### test_build_command_with_mcp_servers_as_json_string

**Found in 1 file(s):**
- [test_transport.py](tests/test_transport.py_docs.md)

### test_build_command_with_options

**Found in 1 file(s):**
- [test_transport.py](tests/test_transport.py_docs.md)

### test_build_command_with_settings_file

**Found in 1 file(s):**
- [test_transport.py](tests/test_transport.py_docs.md)

### test_build_command_with_settings_json

**Found in 1 file(s):**
- [test_transport.py](tests/test_transport.py_docs.md)

### test_build_command_with_system_prompt_preset

**Found in 1 file(s):**
- [test_transport.py](tests/test_transport.py_docs.md)

### test_build_command_with_system_prompt_preset_and_append

**Found in 1 file(s):**
- [test_transport.py](tests/test_transport.py_docs.md)

### test_build_command_with_system_prompt_string

**Found in 1 file(s):**
- [test_transport.py](tests/test_transport.py_docs.md)

### test_callback_exception_handling

**Found in 1 file(s):**
- [test_tool_callbacks.py](tests/test_tool_callbacks.py_docs.md)

### test_changelog_exists

**Found in 1 file(s):**
- [test_changelog.py](tests/test_changelog.py_docs.md)

### test_changelog_has_bullet_points

**Found in 1 file(s):**
- [test_changelog.py](tests/test_changelog.py_docs.md)

### test_changelog_has_valid_version_format

**Found in 1 file(s):**
- [test_changelog.py](tests/test_changelog.py_docs.md)

### test_changelog_no_empty_bullet_points

**Found in 1 file(s):**
- [test_changelog.py](tests/test_changelog.py_docs.md)

### test_changelog_starts_with_header

**Found in 1 file(s):**
- [test_changelog.py](tests/test_changelog.py_docs.md)

### test_changelog_versions_in_descending_order

**Found in 1 file(s):**
- [test_changelog.py](tests/test_changelog.py_docs.md)

### test_claude_code_options_with_model_specification

**Found in 1 file(s):**
- [test_types.py](tests/test_types.py_docs.md)

### test_claude_code_options_with_permission_mode

**Found in 1 file(s):**
- [test_types.py](tests/test_types.py_docs.md)

### test_claude_code_options_with_session_continuation

**Found in 1 file(s):**
- [test_types.py](tests/test_types.py_docs.md)

### test_claude_code_options_with_system_prompt_preset

**Found in 1 file(s):**
- [test_types.py](tests/test_types.py_docs.md)

### test_claude_code_options_with_system_prompt_preset_and_append

**Found in 1 file(s):**
- [test_types.py](tests/test_types.py_docs.md)

### test_claude_code_options_with_system_prompt_string

**Found in 1 file(s):**
- [test_types.py](tests/test_types.py_docs.md)

### test_claude_code_options_with_tools

**Found in 1 file(s):**
- [test_types.py](tests/test_types.py_docs.md)

### test_cli_not_found

**Found in 1 file(s):**
- [test_integration.py](tests/test_integration.py_docs.md)

### test_cli_not_found_error

**Found in 1 file(s):**
- [test_errors.py](tests/test_errors.py_docs.md)

### test_cli_path_accepts_pathlib_path

**Found in 1 file(s):**
- [test_transport.py](tests/test_transport.py_docs.md)

### test_client_with_options

**Found in 1 file(s):**
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)

### test_concurrent_send_receive

**Found in 1 file(s):**
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)

### test_connect_as_different_user

**Found in 1 file(s):**
- [test_transport.py](tests/test_transport.py_docs.md)

### test_connect_close

**Found in 1 file(s):**
- [test_transport.py](tests/test_transport.py_docs.md)

### test_connect_with_async_iterable

**Found in 1 file(s):**
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)

### test_connect_with_nonexistent_cwd

**Found in 1 file(s):**
- [test_transport.py](tests/test_transport.py_docs.md)

### test_connect_with_string_prompt

**Found in 1 file(s):**
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)

### test_connection_error

**Found in 1 file(s):**
- [test_errors.py](tests/test_errors.py_docs.md)

### test_context_manager_with_exception

**Found in 1 file(s):**
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)

### test_continuation_option

**Found in 1 file(s):**
- [test_integration.py](tests/test_integration.py_docs.md)

### test_default_options

**Found in 1 file(s):**
- [test_types.py](tests/test_types.py_docs.md)

### test_disconnect_without_connect

**Found in 1 file(s):**
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)

### test_double_connect

**Found in 1 file(s):**
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)

### test_env_vars_passed_to_subprocess

**Found in 1 file(s):**
- [test_transport.py](tests/test_transport.py_docs.md)

### test_error_handling

**Found in 1 file(s):**
- [test_sdk_mcp_integration.py](tests/test_sdk_mcp_integration.py_docs.md)

### test_field_name_conversion

**Found in 1 file(s):**
- [test_tool_callbacks.py](tests/test_tool_callbacks.py_docs.md)

### test_find_cli_not_found

**Found in 1 file(s):**
- [test_transport.py](tests/test_transport.py_docs.md)

### test_hook

**Found in 2 file(s):**
- [test_hooks.py](e2e-tests/test_hooks.py_docs.md)
- [test_tool_callbacks.py](tests/test_tool_callbacks.py_docs.md)

### test_hook_execution

**Found in 1 file(s):**
- [test_tool_callbacks.py](tests/test_tool_callbacks.py_docs.md)

### test_hook_output_fields

**Found in 1 file(s):**
- [test_tool_callbacks.py](tests/test_tool_callbacks.py_docs.md)

### test_hook_with_additional_context

**Found in 1 file(s):**
- [test_hooks.py](e2e-tests/test_hooks.py_docs.md)

### test_hook_with_continue_and_stop_reason

**Found in 1 file(s):**
- [test_hooks.py](e2e-tests/test_hooks.py_docs.md)

### test_hook_with_permission_decision_and_reason

**Found in 1 file(s):**
- [test_hooks.py](e2e-tests/test_hooks.py_docs.md)

### test_image_content_support

**Found in 1 file(s):**
- [test_sdk_mcp_integration.py](tests/test_sdk_mcp_integration.py_docs.md)

### test_include_partial_messages_stream_events

**Found in 1 file(s):**
- [test_include_partial_messages.py](e2e-tests/test_include_partial_messages.py_docs.md)

### test_include_partial_messages_thinking_deltas

**Found in 1 file(s):**
- [test_include_partial_messages.py](e2e-tests/test_include_partial_messages.py_docs.md)

### test_interrupt

**Found in 2 file(s):**
- [test_dynamic_control.py](e2e-tests/test_dynamic_control.py_docs.md)
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)

### test_interrupt_not_connected

**Found in 1 file(s):**
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)

### test_json_decode_error

**Found in 1 file(s):**
- [test_errors.py](tests/test_errors.py_docs.md)

### test_json_with_embedded_newlines

**Found in 1 file(s):**
- [test_subprocess_buffering.py](tests/test_subprocess_buffering.py_docs.md)

### test_large_minified_json

**Found in 1 file(s):**
- [test_subprocess_buffering.py](tests/test_subprocess_buffering.py_docs.md)

### test_manual_connect_disconnect

**Found in 1 file(s):**
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)

### test_max_budget_usd_option

**Found in 1 file(s):**
- [test_integration.py](tests/test_integration.py_docs.md)

### test_message_parse_error_contains_data

**Found in 1 file(s):**
- [test_message_parser.py](tests/test_message_parser.py_docs.md)

### test_mixed_complete_and_split_json

**Found in 1 file(s):**
- [test_subprocess_buffering.py](tests/test_subprocess_buffering.py_docs.md)

### test_mixed_servers

**Found in 1 file(s):**
- [test_sdk_mcp_integration.py](tests/test_sdk_mcp_integration.py_docs.md)

### test_multiple_json_objects_on_single_line

**Found in 1 file(s):**
- [test_subprocess_buffering.py](tests/test_subprocess_buffering.py_docs.md)

### test_multiple_newlines_between_objects

**Found in 1 file(s):**
- [test_subprocess_buffering.py](tests/test_subprocess_buffering.py_docs.md)

### test_nested_structured_output

**Found in 1 file(s):**
- [test_structured_output.py](e2e-tests/test_structured_output.py_docs.md)

### test_options_with_callbacks

**Found in 1 file(s):**
- [test_tool_callbacks.py](tests/test_tool_callbacks.py_docs.md)

### test_parse_assistant_message_inside_subagent

**Found in 1 file(s):**
- [test_message_parser.py](tests/test_message_parser.py_docs.md)

### test_parse_assistant_message_missing_fields

**Found in 1 file(s):**
- [test_message_parser.py](tests/test_message_parser.py_docs.md)

### test_parse_assistant_message_with_thinking

**Found in 1 file(s):**
- [test_message_parser.py](tests/test_message_parser.py_docs.md)

### test_parse_invalid_data_type

**Found in 1 file(s):**
- [test_message_parser.py](tests/test_message_parser.py_docs.md)

### test_parse_missing_type_field

**Found in 1 file(s):**
- [test_message_parser.py](tests/test_message_parser.py_docs.md)

### test_parse_result_message_missing_fields

**Found in 1 file(s):**
- [test_message_parser.py](tests/test_message_parser.py_docs.md)

### test_parse_system_message_missing_fields

**Found in 1 file(s):**
- [test_message_parser.py](tests/test_message_parser.py_docs.md)

### test_parse_unknown_message_type

**Found in 1 file(s):**
- [test_message_parser.py](tests/test_message_parser.py_docs.md)

### test_parse_user_message_inside_subagent

**Found in 1 file(s):**
- [test_message_parser.py](tests/test_message_parser.py_docs.md)

### test_parse_user_message_missing_fields

**Found in 1 file(s):**
- [test_message_parser.py](tests/test_message_parser.py_docs.md)

### test_parse_user_message_with_mixed_content

**Found in 1 file(s):**
- [test_message_parser.py](tests/test_message_parser.py_docs.md)

### test_parse_user_message_with_tool_result

**Found in 1 file(s):**
- [test_message_parser.py](tests/test_message_parser.py_docs.md)

### test_parse_user_message_with_tool_result_error

**Found in 1 file(s):**
- [test_message_parser.py](tests/test_message_parser.py_docs.md)

### test_parse_user_message_with_tool_use

**Found in 1 file(s):**
- [test_message_parser.py](tests/test_message_parser.py_docs.md)

### test_parse_valid_assistant_message

**Found in 1 file(s):**
- [test_message_parser.py](tests/test_message_parser.py_docs.md)

### test_parse_valid_result_message

**Found in 1 file(s):**
- [test_message_parser.py](tests/test_message_parser.py_docs.md)

### test_parse_valid_system_message

**Found in 1 file(s):**
- [test_message_parser.py](tests/test_message_parser.py_docs.md)

### test_parse_valid_user_message

**Found in 1 file(s):**
- [test_message_parser.py](tests/test_message_parser.py_docs.md)

### test_partial_messages_disabled_by_default

**Found in 1 file(s):**
- [test_include_partial_messages.py](e2e-tests/test_include_partial_messages.py_docs.md)

### test_permission_callback_allow

**Found in 1 file(s):**
- [test_tool_callbacks.py](tests/test_tool_callbacks.py_docs.md)

### test_permission_callback_deny

**Found in 1 file(s):**
- [test_tool_callbacks.py](tests/test_tool_callbacks.py_docs.md)

### test_permission_callback_gets_called

**Found in 1 file(s):**
- [test_tool_permissions.py](e2e-tests/test_tool_permissions.py_docs.md)

### test_permission_callback_input_modification

**Found in 1 file(s):**
- [test_tool_callbacks.py](tests/test_tool_callbacks.py_docs.md)

### test_process_error

**Found in 1 file(s):**
- [test_errors.py](tests/test_errors.py_docs.md)

### test_query

**Found in 1 file(s):**
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)

### test_query_single_prompt

**Found in 1 file(s):**
- [test_client.py](tests/test_client.py_docs.md)

### test_query_with_async_iterable

**Found in 1 file(s):**
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)

### test_query_with_cwd

**Found in 1 file(s):**
- [test_client.py](tests/test_client.py_docs.md)

### test_query_with_options

**Found in 1 file(s):**
- [test_client.py](tests/test_client.py_docs.md)

### test_query_with_tool_use

**Found in 1 file(s):**
- [test_integration.py](tests/test_integration.py_docs.md)

### test_read_messages

**Found in 1 file(s):**
- [test_transport.py](tests/test_transport.py_docs.md)

### test_receive_messages

**Found in 1 file(s):**
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)

### test_receive_messages_not_connected

**Found in 1 file(s):**
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)

### test_receive_response

**Found in 1 file(s):**
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)

### test_receive_response_list_comprehension

**Found in 1 file(s):**
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)

### test_receive_response_not_connected

**Found in 1 file(s):**
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)

### test_result_message

**Found in 1 file(s):**
- [test_types.py](tests/test_types.py_docs.md)

### test_sdk_mcp_multiple_tools

**Found in 1 file(s):**
- [test_sdk_mcp_tools.py](e2e-tests/test_sdk_mcp_tools.py_docs.md)

### test_sdk_mcp_permission_enforcement

**Found in 1 file(s):**
- [test_sdk_mcp_tools.py](e2e-tests/test_sdk_mcp_tools.py_docs.md)

### test_sdk_mcp_server_handlers

**Found in 1 file(s):**
- [test_sdk_mcp_integration.py](tests/test_sdk_mcp_integration.py_docs.md)

### test_sdk_mcp_tool_execution

**Found in 1 file(s):**
- [test_sdk_mcp_tools.py](e2e-tests/test_sdk_mcp_tools.py_docs.md)

### test_sdk_mcp_without_permissions

**Found in 1 file(s):**
- [test_sdk_mcp_tools.py](e2e-tests/test_sdk_mcp_tools.py_docs.md)

### test_send_message_not_connected

**Found in 1 file(s):**
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)

### test_send_message_with_session_id

**Found in 1 file(s):**
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)

### test_server_creation

**Found in 1 file(s):**
- [test_sdk_mcp_integration.py](tests/test_sdk_mcp_integration.py_docs.md)

### test_session_continuation

**Found in 1 file(s):**
- [test_transport.py](tests/test_transport.py_docs.md)

### test_set_model

**Found in 1 file(s):**
- [test_dynamic_control.py](e2e-tests/test_dynamic_control.py_docs.md)

### test_set_permission_mode

**Found in 1 file(s):**
- [test_dynamic_control.py](e2e-tests/test_dynamic_control.py_docs.md)

### test_setting_sources_default

**Found in 1 file(s):**
- [test_agents_and_settings.py](e2e-tests/test_agents_and_settings.py_docs.md)

### test_setting_sources_project_included

**Found in 1 file(s):**
- [test_agents_and_settings.py](e2e-tests/test_agents_and_settings.py_docs.md)

### test_setting_sources_user_only

**Found in 1 file(s):**
- [test_agents_and_settings.py](e2e-tests/test_agents_and_settings.py_docs.md)

### test_simple_query_response

**Found in 1 file(s):**
- [test_integration.py](tests/test_integration.py_docs.md)

### test_simple_structured_output

**Found in 1 file(s):**
- [test_structured_output.py](e2e-tests/test_structured_output.py_docs.md)

### test_split_json_across_multiple_reads

**Found in 1 file(s):**
- [test_subprocess_buffering.py](tests/test_subprocess_buffering.py_docs.md)

### test_stderr_callback_captures_debug_output

**Found in 1 file(s):**
- [test_stderr_callback.py](e2e-tests/test_stderr_callback.py_docs.md)

### test_stderr_callback_without_debug

**Found in 1 file(s):**
- [test_stderr_callback.py](e2e-tests/test_stderr_callback.py_docs.md)

### test_structured_output_with_enum

**Found in 1 file(s):**
- [test_structured_output.py](e2e-tests/test_structured_output.py_docs.md)

### test_structured_output_with_tools

**Found in 1 file(s):**
- [test_structured_output.py](e2e-tests/test_structured_output.py_docs.md)

### test_tool_creation

**Found in 1 file(s):**
- [test_sdk_mcp_integration.py](tests/test_sdk_mcp_integration.py_docs.md)

### test_tool_result_block

**Found in 1 file(s):**
- [test_types.py](tests/test_types.py_docs.md)

### test_tool_use_block

**Found in 1 file(s):**
- [test_types.py](tests/test_types.py_docs.md)

### test_user_message_creation

**Found in 1 file(s):**
- [test_types.py](tests/test_types.py_docs.md)

### TestChangelog

**Found in 1 file(s):**
- [test_changelog.py](tests/test_changelog.py_docs.md)

### TestClaudeAgentOptionsIntegration

**Found in 1 file(s):**
- [test_tool_callbacks.py](tests/test_tool_callbacks.py_docs.md)

### TestClaudeSDKClientEdgeCases

**Found in 1 file(s):**
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)

### TestClaudeSDKClientStreaming

**Found in 1 file(s):**
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)

### TestErrorTypes

**Found in 1 file(s):**
- [test_errors.py](tests/test_errors.py_docs.md)

### TestHookCallbacks

**Found in 1 file(s):**
- [test_tool_callbacks.py](tests/test_tool_callbacks.py_docs.md)

### Testing

**Found in 1 file(s):**
- [.gitignore](./.gitignore_docs.md)

### TestIntegration

**Found in 1 file(s):**
- [test_integration.py](tests/test_integration.py_docs.md)

### TestMessageParser

**Found in 1 file(s):**
- [test_message_parser.py](tests/test_message_parser.py_docs.md)

### TestMessageTypes

**Found in 1 file(s):**
- [test_types.py](tests/test_types.py_docs.md)

### TestOptions

**Found in 1 file(s):**
- [test_types.py](tests/test_types.py_docs.md)

### TestQueryFunction

**Found in 1 file(s):**
- [test_client.py](tests/test_client.py_docs.md)

### TestQueryWithAsyncIterable

**Found in 1 file(s):**
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)

### tests

**Found in 1 file(s):**
- [CLAUDE.md](./CLAUDE.md_docs.md)

### Tests

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### TestSubprocessBuffering

**Found in 1 file(s):**
- [test_subprocess_buffering.py](tests/test_subprocess_buffering.py_docs.md)

### TestSubprocessCLITransport

**Found in 1 file(s):**
- [test_transport.py](tests/test_transport.py_docs.md)

### TestToolPermissionCallbacks

**Found in 1 file(s):**
- [test_tool_callbacks.py](tests/test_tool_callbacks.py_docs.md)

### TextBlock

**Found in 1 file(s):**
- [test_client.py](tests/test_client.py_docs.md)

### TextReceiveStream

**Found in 1 file(s):**
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)

### The

**Found in 3 file(s):**
- [LICENSE](./LICENSE_docs.md)
- [README.md](e2e-tests/README.md_docs.md)
- [initial-setup.sh](scripts/initial-setup.sh_docs.md)

### the

**Found in 7 file(s):**
- [stderr_callback_example.py](examples/stderr_callback_example.py_docs.md)
- [streaming_mode_ipython.py](examples/streaming_mode_ipython.py_docs.md)
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)
- [__init__.py](src/claude_agent_sdk/_internal/transport/__init__.py_docs.md)
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)
- [client.py](src/claude_agent_sdk/client.py_docs.md)
- [query.py](src/claude_agent_sdk/query.py_docs.md)

### These

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### This

**Found in 2 file(s):**
- [README.md](e2e-tests/README.md_docs.md)
- [greet.md](examples/plugins/demo-plugin/commands/greet.md_docs.md)

### this

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### TIME

**Found in 1 file(s):**
- [streaming_mode_ipython.py](examples/streaming_mode_ipython.py_docs.md)

### To

**Found in 1 file(s):**
- [initial-setup.sh](scripts/initial-setup.sh_docs.md)

### to_dict

**Found in 1 file(s):**
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### TODO

**Found in 2 file(s):**
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### TOML

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

### tool

**Found in 1 file(s):**
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)

### Tools

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### ToolUseBlock

**Found in 2 file(s):**
- [README.md](e2e-tests/README.md_docs.md)
- [test_integration.py](tests/test_integration.py_docs.md)

### transcript

**Found in 1 file(s):**
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### Transport

**Found in 8 file(s):**
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)
- [client.py](src/claude_agent_sdk/_internal/client.py_docs.md)
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)
- [__init__.py](src/claude_agent_sdk/_internal/transport/__init__.py_docs.md)
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)
- [client.py](src/claude_agent_sdk/client.py_docs.md)
- [query.py](src/claude_agent_sdk/query.py_docs.md)
- [test_tool_callbacks.py](tests/test_tool_callbacks.py_docs.md)

### transport

**Found in 1 file(s):**
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)

### transport.

**Found in 1 file(s):**
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)

### trio

**Found in 1 file(s):**
- [streaming_mode_trio.py](examples/streaming_mode_trio.py_docs.md)

### Troubleshooting

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### Type

**Found in 2 file(s):**
- [.gitignore](./.gitignore_docs.md)
- [CLAUDE.md](./CLAUDE.md_docs.md)

### TYPE_CHECKING

**Found in 2 file(s):**
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### Typecheck

**Found in 1 file(s):**
- [CLAUDE.md](./CLAUDE.md_docs.md)

### Typed

**Found in 1 file(s):**
- [pyproject.toml](./pyproject.toml_docs.md)

### Typing

**Found in 1 file(s):**
- [pyproject.toml](./pyproject.toml_docs.md)

### typing

**Found in 16 file(s):**
- [test_include_partial_messages.py](e2e-tests/test_include_partial_messages.py_docs.md)
- [test_sdk_mcp_tools.py](e2e-tests/test_sdk_mcp_tools.py_docs.md)
- [hooks.py](examples/hooks.py_docs.md)
- [mcp_calculator.py](examples/mcp_calculator.py_docs.md)
- [__init__.py](src/claude_agent_sdk/__init__.py_docs.md)
- [_errors.py](src/claude_agent_sdk/_errors.py_docs.md)
- [client.py](src/claude_agent_sdk/_internal/client.py_docs.md)
- [message_parser.py](src/claude_agent_sdk/_internal/message_parser.py_docs.md)
- [query.py](src/claude_agent_sdk/_internal/query.py_docs.md)
- [__init__.py](src/claude_agent_sdk/_internal/transport/__init__.py_docs.md)
- ... (16 total references)

### typing_extensions

**Found in 1 file(s):**
- [types.py](src/claude_agent_sdk/types.py_docs.md)


## U

### unittest.mock

**Found in 5 file(s):**
- [test_client.py](tests/test_client.py_docs.md)
- [test_integration.py](tests/test_integration.py_docs.md)
- [test_streaming_client.py](tests/test_streaming_client.py_docs.md)
- [test_subprocess_buffering.py](tests/test_subprocess_buffering.py_docs.md)
- [test_transport.py](tests/test_transport.py_docs.md)

### update_version

**Found in 1 file(s):**
- [update_version.py](scripts/update_version.py_docs.md)

### Use

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### UserPromptSubmitHookInput

**Found in 1 file(s):**
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### UserPromptSubmitHookSpecificOutput

**Found in 1 file(s):**
- [types.py](src/claude_agent_sdk/types.py_docs.md)

### uuid

**Found in 1 file(s):**
- [test_transport.py](tests/test_transport.py_docs.md)


## V

### Validates

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### Verifies

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### Verify

**Found in 1 file(s):**
- [README.md](e2e-tests/README.md_docs.md)

### Virtual

**Found in 1 file(s):**
- [.gitignore](./.gitignore_docs.md)


## W

### WARNING

**Found in 1 file(s):**
- [__init__.py](src/claude_agent_sdk/_internal/transport/__init__.py_docs.md)

### warnings

**Found in 1 file(s):**
- [pyproject.toml](./pyproject.toml_docs.md)

### WERE

**Found in 1 file(s):**
- [test_agents_and_settings.py](e2e-tests/test_agents_and_settings.py_docs.md)

### When

**Found in 2 file(s):**
- [README.md](e2e-tests/README.md_docs.md)
- [greet.md](examples/plugins/demo-plugin/commands/greet.md_docs.md)

### WILL

**Found in 1 file(s):**
- [setting_sources.py](examples/setting_sources.py_docs.md)

### WITH

**Found in 1 file(s):**
- [streaming_mode_ipython.py](examples/streaming_mode_ipython.py_docs.md)

### with_options_example

**Found in 1 file(s):**
- [quick_start.py](examples/quick_start.py_docs.md)

### with_reasonable_budget

**Found in 1 file(s):**
- [max_budget_usd.py](examples/max_budget_usd.py_docs.md)

### with_tight_budget

**Found in 1 file(s):**
- [max_budget_usd.py](examples/max_budget_usd.py_docs.md)

### with_tools_example

**Found in 1 file(s):**
- [quick_start.py](examples/quick_start.py_docs.md)

### without_budget

**Found in 1 file(s):**
- [max_budget_usd.py](examples/max_budget_usd.py_docs.md)

### Workflow

**Found in 1 file(s):**
- [CLAUDE.md](./CLAUDE.md_docs.md)

### write

**Found in 3 file(s):**
- [__init__.py](src/claude_agent_sdk/_internal/transport/__init__.py_docs.md)
- [subprocess_cli.py](src/claude_agent_sdk/_internal/transport/subprocess_cli.py_docs.md)
- [test_tool_callbacks.py](tests/test_tool_callbacks.py_docs.md)


## Y

### YAML

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)


## Z

### Z_

**Found in 1 file(s):**
- [generate_docs.py](scripts/generate_docs.py_docs.md)

