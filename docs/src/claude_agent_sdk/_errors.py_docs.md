# Documentation: _errors.py

## File Metadata
- **Path:** `src/claude_agent_sdk/_errors.py`
- **Extension:** `.py`
- **Size:** 1,579 bytes
- **Lines:** 57
- **Words:** 170

## Overview

Python source file for the claude-agent-sdk-python project.

**Module Description:**
Error types for Claude SDK.

**Classes:** ClaudeSDKError, CLIConnectionError, CLINotFoundError, ProcessError, CLIJSONDecodeError, MessageParseError

**Functions/Methods:** __init__, __init__, __init__, __init__

**Dependencies:**
- `from typing import Any`

## Source Code

```py
"""Error types for Claude SDK."""

from typing import Any


class ClaudeSDKError(Exception):
    """Base exception for all Claude SDK errors."""


class CLIConnectionError(ClaudeSDKError):
    """Raised when unable to connect to Claude Code."""


class CLINotFoundError(CLIConnectionError):
    """Raised when Claude Code is not found or not installed."""

    def __init__(
        self, message: str = "Claude Code not found", cli_path: str | None = None
    ):
        if cli_path:
            message = f"{message}: {cli_path}"
        super().__init__(message)


class ProcessError(ClaudeSDKError):
    """Raised when the CLI process fails."""

    def __init__(
        self, message: str, exit_code: int | None = None, stderr: str | None = None
    ):
        self.exit_code = exit_code
        self.stderr = stderr

        if exit_code is not None:
            message = f"{message} (exit code: {exit_code})"
        if stderr:
            message = f"{message}\nError output: {stderr}"

        super().__init__(message)


class CLIJSONDecodeError(ClaudeSDKError):
    """Raised when unable to decode JSON from CLI output."""

    def __init__(self, line: str, original_error: Exception):
        self.line = line
        self.original_error = original_error
        super().__init__(f"Failed to decode JSON: {line[:100]}...")


class MessageParseError(ClaudeSDKError):
    """Raised when unable to parse a message from CLI output."""

    def __init__(self, message: str, data: dict[str, Any] | None = None):
        self.data = data
        super().__init__(message)

```

## Related Files

- [__init__.py](__init__.py_docs.md)
- [_version.py](_version.py_docs.md)
- [client.py](client.py_docs.md)
- [py.typed](py.typed_docs.md)
- [query.py](query.py_docs.md)
- [types.py](types.py_docs.md)

