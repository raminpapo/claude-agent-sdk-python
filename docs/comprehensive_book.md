# claude-agent-sdk-python: Comprehensive Documentation

**Repository:** http://local_proxy@127.0.0.1:32094/git/raminpapo/claude-agent-sdk-python
**Commit:** `6f209075bc4a2991e53aae63991d949677c1e59f`
**Generated:** 2025-11-18T23:14:28.490782Z

---

## Table of Contents

1. [Introduction](#introduction)
2. [Repository Structure](#repository-structure)
3. [Detailed Documentation](#detailed-documentation)

---

## Introduction

This comprehensive book contains complete documentation for the claude-agent-sdk-python repository.
It includes detailed documentation for all 60 files across
11 directories.

## Repository Structure

  - e2e-tests/
  - examples/
    - plugins/
      - demo-plugin/
        - commands/
  - scripts/
  - src/
    - claude_agent_sdk/
      - _internal/
        - transport/
  - tests/

## Detailed Documentation


---

# Documentation: e2e-tests

## Overview

This directory contains test files for ensuring code quality and correctness.

## Contents

This directory contains 10 file(s) and 2 subdirectory(ies).

### Files by Type

**.md** (1 files)
- [README.md](README.md_docs.md)

**.py** (9 files)
- [conftest.py](conftest.py_docs.md)
- [test_agents_and_settings.py](test_agents_and_settings.py_docs.md)
- [test_dynamic_control.py](test_dynamic_control.py_docs.md)
- [test_hooks.py](test_hooks.py_docs.md)
- [test_include_partial_messages.py](test_include_partial_messages.py_docs.md)
- [test_sdk_mcp_tools.py](test_sdk_mcp_tools.py_docs.md)
- [test_stderr_callback.py](test_stderr_callback.py_docs.md)
- [test_structured_output.py](test_structured_output.py_docs.md)
- [test_tool_permissions.py](test_tool_permissions.py_docs.md)



---

# Documentation: examples

## Overview

This directory contains example code demonstrating usage of the project.

## Contents

This directory contains 14 file(s) and 2 subdirectory(ies).

### Files by Type

**.py** (14 files)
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
- [streaming_mode_ipython.py](streaming_mode_ipython.py_docs.md)
- [streaming_mode_trio.py](streaming_mode_trio.py_docs.md)
- [system_prompt.py](system_prompt.py_docs.md)
- [tool_permission_callback.py](tool_permission_callback.py_docs.md)



---

# Documentation: examples/plugins

## Overview

This directory contains example code demonstrating usage of the project.

## Contents

This directory contains 0 file(s) and 2 subdirectory(ies).



---

# Documentation: examples/plugins/demo-plugin

## Overview

This directory contains example code demonstrating usage of the project.

## Contents

This directory contains 0 file(s) and 2 subdirectory(ies).



---

# Documentation: examples/plugins/demo-plugin/commands

## Overview

This directory contains example code demonstrating usage of the project.

## Contents

This directory contains 1 file(s) and 0 subdirectory(ies).

### Files by Type

**.md** (1 files)
- [greet.md](greet.md_docs.md)



---

# Documentation: scripts

## Overview

This directory contains utility scripts for development and maintenance.

## Contents

This directory contains 4 file(s) and 2 subdirectory(ies).

### Files by Type

**no extension** (1 files)
- [pre-push](pre-push_docs.md)

**.py** (2 files)
- [generate_docs.py](generate_docs.py_docs.md)
- [update_version.py](update_version.py_docs.md)

**.sh** (1 files)
- [initial-setup.sh](initial-setup.sh_docs.md)



---

# Documentation: src

## Overview

This directory contains source code for the claude-agent-sdk-python project.

## Contents

This directory contains 0 file(s) and 2 subdirectory(ies).



---

# Documentation: src/claude_agent_sdk

## Overview

This directory contains source code for the claude-agent-sdk-python project.

## Contents

This directory contains 7 file(s) and 2 subdirectory(ies).

### Files by Type

**.py** (6 files)
- [__init__.py](__init__.py_docs.md)
- [_errors.py](_errors.py_docs.md)
- [_version.py](_version.py_docs.md)
- [client.py](client.py_docs.md)
- [query.py](query.py_docs.md)
- [types.py](types.py_docs.md)

**.typed** (1 files)
- [py.typed](py.typed_docs.md)



---

# Documentation: src/claude_agent_sdk/_internal

## Overview

This directory contains source code for the claude-agent-sdk-python project.

## Contents

This directory contains 4 file(s) and 2 subdirectory(ies).

### Files by Type

**.py** (4 files)
- [__init__.py](__init__.py_docs.md)
- [client.py](client.py_docs.md)
- [message_parser.py](message_parser.py_docs.md)
- [query.py](query.py_docs.md)



---

# Documentation: src/claude_agent_sdk/_internal/transport

## Overview

This directory contains source code for the claude-agent-sdk-python project.

## Contents

This directory contains 2 file(s) and 0 subdirectory(ies).

### Files by Type

**.py** (2 files)
- [__init__.py](__init__.py_docs.md)
- [subprocess_cli.py](subprocess_cli.py_docs.md)



---

# Documentation: tests

## Overview

This directory contains test files for ensuring code quality and correctness.

## Contents

This directory contains 12 file(s) and 2 subdirectory(ies).

### Files by Type

**.py** (12 files)
- [conftest.py](conftest.py_docs.md)
- [test_changelog.py](test_changelog.py_docs.md)
- [test_client.py](test_client.py_docs.md)
- [test_errors.py](test_errors.py_docs.md)
- [test_integration.py](test_integration.py_docs.md)
- [test_message_parser.py](test_message_parser.py_docs.md)
- [test_sdk_mcp_integration.py](test_sdk_mcp_integration.py_docs.md)
- [test_streaming_client.py](test_streaming_client.py_docs.md)
- [test_subprocess_buffering.py](test_subprocess_buffering.py_docs.md)
- [test_tool_callbacks.py](test_tool_callbacks.py_docs.md)
- [test_transport.py](test_transport.py_docs.md)
- [test_types.py](test_types.py_docs.md)


