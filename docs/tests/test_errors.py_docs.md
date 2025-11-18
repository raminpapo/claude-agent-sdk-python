# Documentation: test_errors.py

## File Metadata
- **Path:** `tests/test_errors.py`
- **Extension:** `.py`
- **Size:** 1,779 bytes
- **Lines:** 53
- **Words:** 163

## Overview

Python source file for the claude-agent-sdk-python project.

**Module Description:**
Tests for Claude SDK error handling.

**Classes:** TestErrorTypes

**Functions/Methods:** test_base_error, test_cli_not_found_error, test_connection_error, test_process_error, test_json_decode_error

**Dependencies:**
- `from claude_agent_sdk import (`

## Source Code

```py
"""Tests for Claude SDK error handling."""

from claude_agent_sdk import (
    ClaudeSDKError,
    CLIConnectionError,
    CLIJSONDecodeError,
    CLINotFoundError,
    ProcessError,
)


class TestErrorTypes:
    """Test error types and their properties."""

    def test_base_error(self):
        """Test base ClaudeSDKError."""
        error = ClaudeSDKError("Something went wrong")
        assert str(error) == "Something went wrong"
        assert isinstance(error, Exception)

    def test_cli_not_found_error(self):
        """Test CLINotFoundError."""
        error = CLINotFoundError("Claude Code not found")
        assert isinstance(error, ClaudeSDKError)
        assert "Claude Code not found" in str(error)

    def test_connection_error(self):
        """Test CLIConnectionError."""
        error = CLIConnectionError("Failed to connect to CLI")
        assert isinstance(error, ClaudeSDKError)
        assert "Failed to connect to CLI" in str(error)

    def test_process_error(self):
        """Test ProcessError with exit code and stderr."""
        error = ProcessError("Process failed", exit_code=1, stderr="Command not found")
        assert error.exit_code == 1
        assert error.stderr == "Command not found"
        assert "Process failed" in str(error)
        assert "exit code: 1" in str(error)
        assert "Command not found" in str(error)

    def test_json_decode_error(self):
        """Test CLIJSONDecodeError."""
        import json

        try:
            json.loads("{invalid json}")
        except json.JSONDecodeError as e:
            error = CLIJSONDecodeError("{invalid json}", e)
            assert error.line == "{invalid json}"
            assert error.original_error == e
            assert "Failed to decode JSON" in str(error)

```

## Related Files

- [conftest.py](conftest.py_docs.md)
- [test_changelog.py](test_changelog.py_docs.md)
- [test_client.py](test_client.py_docs.md)
- [test_integration.py](test_integration.py_docs.md)
- [test_message_parser.py](test_message_parser.py_docs.md)
- [test_sdk_mcp_integration.py](test_sdk_mcp_integration.py_docs.md)
- [test_streaming_client.py](test_streaming_client.py_docs.md)
- [test_subprocess_buffering.py](test_subprocess_buffering.py_docs.md)
- [test_tool_callbacks.py](test_tool_callbacks.py_docs.md)
- [test_transport.py](test_transport.py_docs.md)

