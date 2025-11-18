# Keywords: README.md

**File:** `README.md`
**Keywords Extracted:** 100

## Keyword Index

### 


## Types

See [src/claude_agent_sdk/types.py](src/claude_agent_sdk/types.py) for complete type definitions:
- 

**Identifier:** `


## Types

See [src/claude_agent_sdk/types.py](src/claude_agent_sdk/types.py) for complete type definitions:
- `
**File:** [README.md](README.md_docs.md#


## types

see [src/claude-agent-sdk/types-py](src/claude-agent-sdk/types-py) for complete type definitions:
- )
**Context:** Found in README.md

### 

## Basic Usage: query()



**Identifier:** `

## Basic Usage: query()

`
**File:** [README.md](README.md_docs.md#

## basic usage: query()

)
**Context:** Found in README.md

### 

## ClaudeSDKClient



**Identifier:** `

## ClaudeSDKClient

`
**File:** [README.md](README.md_docs.md#

## claudesdkclient

)
**Context:** Found in README.md

### 

## Quick Start



**Identifier:** `

## Quick Start

`
**File:** [README.md](README.md_docs.md#

## quick start

)
**Context:** Found in README.md

### 

### Hooks

A **hook** is a Python function that the Claude Code *application* (*not* Claude) invokes at specific points of the Claude agent loop. Hooks can provide deterministic processing and automated feedback for Claude. Read more in [Claude Code Hooks Reference](https://docs.anthropic.com/en/docs/claude-code/hooks).

For more examples, see examples/hooks.py.

#### Example



**Identifier:** `

### Hooks

A **hook** is a Python function that the Claude Code *application* (*not* Claude) invokes at specific points of the Claude agent loop. Hooks can provide deterministic processing and automated feedback for Claude. Read more in [Claude Code Hooks Reference](https://docs.anthropic.com/en/docs/claude-code/hooks).

For more examples, see examples/hooks.py.

#### Example

`
**File:** [README.md](README.md_docs.md#

### hooks

a **hook** is a python function that the claude code *application* (*not* claude) invokes at specific points of the claude agent loop- hooks can provide deterministic processing and automated feedback for claude- read more in [claude code hooks reference](https://docs-anthropic-com/en/docs/claude-code/hooks)-

for more examples, see examples/hooks-py-

#### example

)
**Context:** Found in README.md

### 

### Using Tools



**Identifier:** `

### Using Tools

`
**File:** [README.md](README.md_docs.md#

### using tools

)
**Context:** Found in README.md

### 

### Working Directory



**Identifier:** `

### Working Directory

`
**File:** [README.md](README.md_docs.md#

### working directory

)
**Context:** Found in README.md

### 

#### Benefits Over External MCP Servers

- **No subprocess management** - Runs in the same process as your application
- **Better performance** - No IPC overhead for tool calls
- **Simpler deployment** - Single Python process instead of multiple
- **Easier debugging** - All code runs in the same process
- **Type safety** - Direct Python function calls with type hints

#### Migration from External Servers



**Identifier:** `

#### Benefits Over External MCP Servers

- **No subprocess management** - Runs in the same process as your application
- **Better performance** - No IPC overhead for tool calls
- **Simpler deployment** - Single Python process instead of multiple
- **Easier debugging** - All code runs in the same process
- **Type safety** - Direct Python function calls with type hints

#### Migration from External Servers

`
**File:** [README.md](README.md_docs.md#

#### benefits over external mcp servers

- **no subprocess management** - runs in the same process as your application
- **better performance** - no ipc overhead for tool calls
- **simpler deployment** - single python process instead of multiple
- **easier debugging** - all code runs in the same process
- **type safety** - direct python function calls with type hints

#### migration from external servers

)
**Context:** Found in README.md

### 

#### Mixed Server Support

You can use both SDK and external MCP servers together:



**Identifier:** `

#### Mixed Server Support

You can use both SDK and external MCP servers together:

`
**File:** [README.md](README.md_docs.md#

#### mixed server support

you can use both sdk and external mcp servers together:

)
**Context:** Found in README.md

### 

**Prerequisites:**
- Python 3.10+
- Node.js
- Claude Code 2.0.0+: 

**Identifier:** `

**Prerequisites:**
- Python 3.10+
- Node.js
- Claude Code 2.0.0+: `
**File:** [README.md](README.md_docs.md#

**prerequisites:**
- python 3-10+
- node-js
- claude code 2-0-0+: )
**Context:** Found in README.md

### 

See [src/claude_agent_sdk/_errors.py](src/claude_agent_sdk/_errors.py) for all error types.

## Available Tools

See the [Claude Code documentation](https://docs.anthropic.com/en/docs/claude-code/settings#tools-available-to-claude) for a complete list of available tools.

## Examples

See [examples/quick_start.py](examples/quick_start.py) for a complete working example.

See [examples/streaming_mode.py](examples/streaming_mode.py) for comprehensive examples involving 

**Identifier:** `

See [src/claude_agent_sdk/_errors.py](src/claude_agent_sdk/_errors.py) for all error types.

## Available Tools

See the [Claude Code documentation](https://docs.anthropic.com/en/docs/claude-code/settings#tools-available-to-claude) for a complete list of available tools.

## Examples

See [examples/quick_start.py](examples/quick_start.py) for a complete working example.

See [examples/streaming_mode.py](examples/streaming_mode.py) for comprehensive examples involving `
**File:** [README.md](README.md_docs.md#

see [src/claude-agent-sdk/-errors-py](src/claude-agent-sdk/-errors-py) for all error types-

## available tools

see the [claude code documentation](https://docs-anthropic-com/en/docs/claude-code/settings#tools-available-to-claude) for a complete list of available tools-

## examples

see [examples/quick-start-py](examples/quick-start-py) for a complete working example-

see [examples/streaming-mode-py](examples/streaming-mode-py) for comprehensive examples involving )
**Context:** Found in README.md

### 

This installs a pre-push hook that runs lint checks before pushing, matching the CI workflow. To skip the hook temporarily, use 

**Identifier:** `

This installs a pre-push hook that runs lint checks before pushing, matching the CI workflow. To skip the hook temporarily, use `
**File:** [README.md](README.md_docs.md#

this installs a pre-push hook that runs lint checks before pushing, matching the ci workflow- to skip the hook temporarily, use )
**Context:** Found in README.md

###  - Configuration options
- 

**Identifier:** ` - Configuration options
- `
**File:** [README.md](README.md_docs.md# - configuration options
- )
**Context:** Found in README.md

###  - Content blocks

## Error Handling



**Identifier:** ` - Content blocks

## Error Handling

`
**File:** [README.md](README.md_docs.md# - content blocks

## error handling

)
**Context:** Found in README.md

###  - Message types
- 

**Identifier:** ` - Message types
- `
**File:** [README.md](README.md_docs.md# - message types
- )
**Context:** Found in README.md

###  additionally enables **custom tools** and **hooks**, both of which can be defined as Python functions.

### Custom Tools (as In-Process SDK MCP Servers)

A **custom tool** is a Python function that you can offer to Claude, for Claude to invoke as needed.

Custom tools are implemented in-process MCP servers that run directly within your Python application, eliminating the need for separate processes that regular MCP servers require.

For an end-to-end example, see [MCP Calculator](examples/mcp_calculator.py).

#### Creating a Simple Tool



**Identifier:** ` additionally enables **custom tools** and **hooks**, both of which can be defined as Python functions.

### Custom Tools (as In-Process SDK MCP Servers)

A **custom tool** is a Python function that you can offer to Claude, for Claude to invoke as needed.

Custom tools are implemented in-process MCP servers that run directly within your Python application, eliminating the need for separate processes that regular MCP servers require.

For an end-to-end example, see [MCP Calculator](examples/mcp_calculator.py).

#### Creating a Simple Tool

`
**File:** [README.md](README.md_docs.md# additionally enables **custom tools** and **hooks**, both of which can be defined as python functions-

### custom tools (as in-process sdk mcp servers)

a **custom tool** is a python function that you can offer to claude, for claude to invoke as needed-

custom tools are implemented in-process mcp servers that run directly within your python application, eliminating the need for separate processes that regular mcp servers require-

for an end-to-end example, see [mcp calculator](examples/mcp-calculator-py)-

#### creating a simple tool

)
**Context:** Found in README.md

###  is an async function for querying Claude Code. It returns an 

**Identifier:** ` is an async function for querying Claude Code. It returns an `
**File:** [README.md](README.md_docs.md# is an async function for querying claude code- it returns an )
**Context:** Found in README.md

###  of response messages. See [src/claude_agent_sdk/query.py](src/claude_agent_sdk/query.py).



**Identifier:** ` of response messages. See [src/claude_agent_sdk/query.py](src/claude_agent_sdk/query.py).

`
**File:** [README.md](README.md_docs.md# of response messages- see [src/claude-agent-sdk/query-py](src/claude-agent-sdk/query-py)-

)
**Context:** Found in README.md

###  rename
- Merged system prompt configuration
- Settings isolation and explicit control
- New programmatic subagents and session forking features

## Development

If you're contributing to this project, run the initial setup script to install git hooks:



**Identifier:** ` rename
- Merged system prompt configuration
- Settings isolation and explicit control
- New programmatic subagents and session forking features

## Development

If you're contributing to this project, run the initial setup script to install git hooks:

`
**File:** [README.md](README.md_docs.md# rename
- merged system prompt configuration
- settings isolation and explicit control
- new programmatic subagents and session forking features

## development

if you're contributing to this project, run the initial setup script to install git hooks:

)
**Context:** Found in README.md

###  supports bidirectional, interactive conversations with Claude
Code. See [src/claude_agent_sdk/client.py](src/claude_agent_sdk/client.py).

Unlike 

**Identifier:** ` supports bidirectional, interactive conversations with Claude
Code. See [src/claude_agent_sdk/client.py](src/claude_agent_sdk/client.py).

Unlike `
**File:** [README.md](README.md_docs.md# supports bidirectional, interactive conversations with claude
code- see [src/claude-agent-sdk/client-py](src/claude-agent-sdk/client-py)-

unlike )
**Context:** Found in README.md

###  → 

**Identifier:** ` → `
**File:** [README.md](README.md_docs.md# → )
**Context:** Found in README.md

### (in-process)

**Identifier:** `(in-process)`
**File:** [README.md](README.md_docs.md#(in-process))
**Context:** Found in README.md

### (separate

**Identifier:** `(separate`
**File:** [README.md](README.md_docs.md#(separate)
**Context:** Found in README.md

### (will

**Identifier:** `(will`
**File:** [README.md](README.md_docs.md#(will)
**Context:** Found in README.md

### , 

**Identifier:** `, `
**File:** [README.md](README.md_docs.md#, )
**Context:** Found in README.md

### . You can even run interactive examples in IPython from [examples/streaming_mode_ipython.py](examples/streaming_mode_ipython.py).

## Migrating from Claude Code SDK

If you're upgrading from the Claude Code SDK (versions < 0.1.0), please see the [CHANGELOG.md](CHANGELOG.md#010) for details on breaking changes and new features, including:

- 

**Identifier:** `. You can even run interactive examples in IPython from [examples/streaming_mode_ipython.py](examples/streaming_mode_ipython.py).

## Migrating from Claude Code SDK

If you're upgrading from the Claude Code SDK (versions < 0.1.0), please see the [CHANGELOG.md](CHANGELOG.md#010) for details on breaking changes and new features, including:

- `
**File:** [README.md](README.md_docs.md#- you can even run interactive examples in ipython from [examples/streaming-mode-ipython-py](examples/streaming-mode-ipython-py)-

## migrating from claude code sdk

if you're upgrading from the claude code sdk (versions < 0-1-0), please see the [changelog-md](changelog-md#010) for details on breaking changes and new features, including:

- )
**Context:** Found in README.md

### 010)

**Identifier:** `010)`
**File:** [README.md](README.md_docs.md#010))
**Context:** Found in README.md

### 3.10+

**Identifier:** `3.10+`
**File:** [README.md](README.md_docs.md#3-10+)
**Context:** Found in README.md

### @tool

**Identifier:** `@tool`
**File:** [README.md](README.md_docs.md#@tool)
**Context:** Found in README.md

### AFTER:

**Identifier:** `AFTER:`
**File:** [README.md](README.md_docs.md#after:)
**Context:** Found in README.md

### Agent

**Identifier:** `Agent`
**File:** [README.md](README.md_docs.md#agent)
**Context:** Found in README.md

### Alice

**Identifier:** `Alice`
**File:** [README.md](README.md_docs.md#alice)
**Context:** Found in README.md

### All

**Identifier:** `All`
**File:** [README.md](README.md_docs.md#all)
**Context:** Found in README.md

### AssistantMessage

**Identifier:** `AssistantMessage`
**File:** [README.md](README.md_docs.md#assistantmessage)
**Context:** Found in README.md

### AsyncIterator

**Identifier:** `AsyncIterator`
**File:** [README.md](README.md_docs.md#asynciterator)
**Context:** Found in README.md

### Available

**Identifier:** `Available`
**File:** [README.md](README.md_docs.md#available)
**Context:** Found in README.md

### BEFORE:

**Identifier:** `BEFORE:`
**File:** [README.md](README.md_docs.md#before:)
**Context:** Found in README.md

### Base

**Identifier:** `Base`
**File:** [README.md](README.md_docs.md#base)
**Context:** Found in README.md

### Bash

**Identifier:** `Bash`
**File:** [README.md](README.md_docs.md#bash)
**Context:** Found in README.md

### Basic

**Identifier:** `Basic`
**File:** [README.md](README.md_docs.md#basic)
**Context:** Found in README.md

### Benefits

**Identifier:** `Benefits`
**File:** [README.md](README.md_docs.md#benefits)
**Context:** Found in README.md

### Better

**Identifier:** `Better`
**File:** [README.md](README.md_docs.md#better)
**Context:** Found in README.md

### Calculator

**Identifier:** `Calculator`
**File:** [README.md](README.md_docs.md#calculator)
**Context:** Found in README.md

### Claude

**Identifier:** `Claude`
**File:** [README.md](README.md_docs.md#claude)
**Context:** Found in README.md

### Claude,

**Identifier:** `Claude,`
**File:** [README.md](README.md_docs.md#claude,)
**Context:** Found in README.md

### ClaudeAgentOptions

**Identifier:** `ClaudeAgentOptions`
**File:** [README.md](README.md_docs.md#claudeagentoptions)
**Context:** Found in README.md

### ClaudeCodeOptions

**Identifier:** `ClaudeCodeOptions`
**File:** [README.md](README.md_docs.md#claudecodeoptions)
**Context:** Found in README.md

### ClaudeSDKClient

**Identifier:** `ClaudeSDKClient`
**File:** [README.md](README.md_docs.md#claudesdkclient)
**Context:** Found in README.md

### Code

**Identifier:** `Code`
**File:** [README.md](README.md_docs.md#code)
**Context:** Found in README.md

### Command

**Identifier:** `Command`
**File:** [README.md](README.md_docs.md#command)
**Context:** Found in README.md

### Configuration

**Identifier:** `Configuration`
**File:** [README.md](README.md_docs.md#configuration)
**Context:** Found in README.md

### Connection

**Identifier:** `Connection`
**File:** [README.md](README.md_docs.md#connection)
**Context:** Found in README.md

### Content

**Identifier:** `Content`
**File:** [README.md](README.md_docs.md#content)
**Context:** Found in README.md

### Create

**Identifier:** `Create`
**File:** [README.md](README.md_docs.md#create)
**Context:** Found in README.md

### Creating

**Identifier:** `Creating`
**File:** [README.md](README.md_docs.md#creating)
**Context:** Found in README.md

### Custom

**Identifier:** `Custom`
**File:** [README.md](README.md_docs.md#custom)
**Context:** Found in README.md

### Define

**Identifier:** `Define`
**File:** [README.md](README.md_docs.md#define)
**Context:** Found in README.md

### Development

**Identifier:** `Development`
**File:** [README.md](README.md_docs.md#development)
**Context:** Found in README.md

### Direct

**Identifier:** `Direct`
**File:** [README.md](README.md_docs.md#direct)
**Context:** Found in README.md

### Directory

**Identifier:** `Directory`
**File:** [README.md](README.md_docs.md#directory)
**Context:** Found in README.md

### Easier

**Identifier:** `Easier`
**File:** [README.md](README.md_docs.md#easier)
**Context:** Found in README.md

### Error

**Identifier:** `Error`
**File:** [README.md](README.md_docs.md#error)
**Context:** Found in README.md

### Example

**Identifier:** `Example`
**File:** [README.md](README.md_docs.md#example)
**Context:** Found in README.md

### Examples

**Identifier:** `Examples`
**File:** [README.md](README.md_docs.md#examples)
**Context:** Found in README.md

### External

**Identifier:** `External`
**File:** [README.md](README.md_docs.md#external)
**Context:** Found in README.md

### Extract

**Identifier:** `Extract`
**File:** [README.md](README.md_docs.md#extract)
**Context:** Found in README.md

### Failed

**Identifier:** `Failed`
**File:** [README.md](README.md_docs.md#failed)
**Context:** Found in README.md

### For

**Identifier:** `For`
**File:** [README.md](README.md_docs.md#for)
**Context:** Found in README.md

### Greet

**Identifier:** `Greet`
**File:** [README.md](README.md_docs.md#greet)
**Context:** Found in README.md

### Handling

**Identifier:** `Handling`
**File:** [README.md](README.md_docs.md#handling)
**Context:** Found in README.md

### Hello

**Identifier:** `Hello`
**File:** [README.md](README.md_docs.md#hello)
**Context:** Found in README.md

### HookMatcher

**Identifier:** `HookMatcher`
**File:** [README.md](README.md_docs.md#hookmatcher)
**Context:** Found in README.md

### Hooks

**Identifier:** `Hooks`
**File:** [README.md](README.md_docs.md#hooks)
**Context:** Found in README.md

### If

**Identifier:** `If`
**File:** [README.md](README.md_docs.md#if)
**Context:** Found in README.md

### In

**Identifier:** `In`
**File:** [README.md](README.md_docs.md#in)
**Context:** Found in README.md

### In-Process

**Identifier:** `In-Process`
**File:** [README.md](README.md_docs.md#in-process)
**Context:** Found in README.md

### In-process

**Identifier:** `In-process`
**File:** [README.md](README.md_docs.md#in-process)
**Context:** Found in README.md

### Installation

**Identifier:** `Installation`
**File:** [README.md](README.md_docs.md#installation)
**Context:** Found in README.md

### It

**Identifier:** `It`
**File:** [README.md](README.md_docs.md#it)
**Context:** Found in README.md

### JSON

**Identifier:** `JSON`
**File:** [README.md](README.md_docs.md#json)
**Context:** Found in README.md

### License

**Identifier:** `License`
**File:** [README.md](README.md_docs.md#license)
**Context:** Found in README.md

### Merged

**Identifier:** `Merged`
**File:** [README.md](README.md_docs.md#merged)
**Context:** Found in README.md

### Message

**Identifier:** `Message`
**File:** [README.md](README.md_docs.md#message)
**Context:** Found in README.md

### Migrating

**Identifier:** `Migrating`
**File:** [README.md](README.md_docs.md#migrating)
**Context:** Found in README.md

### Migration

**Identifier:** `Migration`
**File:** [README.md](README.md_docs.md#migration)
**Context:** Found in README.md

### Mixed

**Identifier:** `Mixed`
**File:** [README.md](README.md_docs.md#mixed)
**Context:** Found in README.md

### New

**Identifier:** `New`
**File:** [README.md](README.md_docs.md#new)
**Context:** Found in README.md

### No

**Identifier:** `No`
**File:** [README.md](README.md_docs.md#no)
**Context:** Found in README.md

### Node

**Identifier:** `Node`
**File:** [README.md](README.md_docs.md#node)
**Context:** Found in README.md

### Over

**Identifier:** `Over`
**File:** [README.md](README.md_docs.md#over)
**Context:** Found in README.md

### Path

**Identifier:** `Path`
**File:** [README.md](README.md_docs.md#path)
**Context:** Found in README.md

### Path("/path/to/project")

**Identifier:** `Path("/path/to/project")`
**File:** [README.md](README.md_docs.md#path("/path/to/project"))
**Context:** Found in README.md

### Please

**Identifier:** `Please`
**File:** [README.md](README.md_docs.md#please)
**Context:** Found in README.md

### PreToolUse

**Identifier:** `PreToolUse`
**File:** [README.md](README.md_docs.md#pretooluse)
**Context:** Found in README.md

### Prerequisites

**Identifier:** `Prerequisites`
**File:** [README.md](README.md_docs.md#prerequisites)
**Context:** Found in README.md

### Prerequisites:

**Identifier:** `Prerequisites:`
**File:** [README.md](README.md_docs.md#prerequisites:)
**Context:** Found in README.md

### Process

**Identifier:** `Process`
**File:** [README.md](README.md_docs.md#process)
**Context:** Found in README.md

### ProcessError

**Identifier:** `ProcessError`
**File:** [README.md](README.md_docs.md#processerror)
**Context:** Found in README.md

### Python

**Identifier:** `Python`
**File:** [README.md](README.md_docs.md#python)
**Context:** Found in README.md

### Quick

**Identifier:** `Quick`
**File:** [README.md](README.md_docs.md#quick)
**Context:** Found in README.md

