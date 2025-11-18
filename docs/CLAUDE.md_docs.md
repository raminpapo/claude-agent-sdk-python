# Documentation: CLAUDE.md

## File Metadata
- **Path:** `CLAUDE.md`
- **Extension:** `.md`
- **Size:** 677 bytes
- **Lines:** 28
- **Words:** 99

## Overview

Markdown documentation file.

**Table of Contents:**
- Workflow
- Lint and style
- Check for issues and fix automatically
- Typecheck (only done for src/)
- Run all tests
- Run specific test file
- Codebase Structure

## Source Code

```md
# Workflow

```bash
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
```

# Codebase Structure

- `src/claude_agent_sdk/` - Main package
  - `client.py` - ClaudeSDKClient for interactive sessions
  - `query.py` - One-shot query function
  - `types.py` - Type definitions
  - `_internal/` - Internal implementation details
    - `transport/subprocess_cli.py` - CLI subprocess management
    - `message_parser.py` - Message parsing logic

```

## Related Files

- [.gitignore](.gitignore_docs.md)
- [CHANGELOG.md](CHANGELOG.md_docs.md)
- [LICENSE](LICENSE_docs.md)
- [README.md](README.md_docs.md)
- [pyproject.toml](pyproject.toml_docs.md)

