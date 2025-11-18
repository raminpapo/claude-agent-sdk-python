# Keywords: README.md

**File:** `e2e-tests/README.md`
**Keywords Extracted:** 100

## Keyword Index

### 

## Cost Considerations

⚠️ **Important**: These tests make actual API calls to Claude, which incur costs based on your Anthropic pricing plan.

- Each test typically uses 1-3 API calls
- Tests use simple prompts to minimize token usage
- The complete test suite should cost less than $0.10 to run

## Test Coverage

### MCP Calculator Tests (

**Identifier:** `

## Cost Considerations

⚠️ **Important**: These tests make actual API calls to Claude, which incur costs based on your Anthropic pricing plan.

- Each test typically uses 1-3 API calls
- Tests use simple prompts to minimize token usage
- The complete test suite should cost less than $0.10 to run

## Test Coverage

### MCP Calculator Tests (`
**File:** [e2e-tests/README.md](README.md_docs.md#

## cost considerations

⚠️ **important**: these tests make actual api calls to claude, which incur costs based on your anthropic pricing plan-

- each test typically uses 1-3 api calls
- tests use simple prompts to minimize token usage
- the complete test suite should cost less than $0-10 to run

## test coverage

### mcp calculator tests ()
**Context:** Found in README.md

### 

## Running the Tests

### Run all e2e tests:



**Identifier:** `

## Running the Tests

### Run all e2e tests:

`
**File:** [e2e-tests/README.md](README.md_docs.md#

## running the tests

### run all e2e tests:

)
**Context:** Found in README.md

### 

### Dependencies

Install the development dependencies:



**Identifier:** `

### Dependencies

Install the development dependencies:

`
**File:** [e2e-tests/README.md](README.md_docs.md#

### dependencies

install the development dependencies:

)
**Context:** Found in README.md

### 

### Run a specific test:



**Identifier:** `

### Run a specific test:

`
**File:** [e2e-tests/README.md](README.md_docs.md#

### run a specific test:

)
**Context:** Found in README.md

### 

### Run with e2e marker only:



**Identifier:** `

### Run with e2e marker only:

`
**File:** [e2e-tests/README.md](README.md_docs.md#

### run with e2e marker only:

)
**Context:** Found in README.md

### 
- The tests will not skip - they require the key to run

### Tests timing out
- Check your API key is valid and has quota available
- Ensure network connectivity to api.anthropic.com

### Permission denied errors
- Verify the 

**Identifier:** `
- The tests will not skip - they require the key to run

### Tests timing out
- Check your API key is valid and has quota available
- Ensure network connectivity to api.anthropic.com

### Permission denied errors
- Verify the `
**File:** [e2e-tests/README.md](README.md_docs.md#
- the tests will not skip - they require the key to run

### tests timing out
- check your api key is valid and has quota available
- ensure network connectivity to api-anthropic-com

### permission denied errors
- verify the )
**Context:** Found in README.md

###  branch (via GitHub Actions)
- Manual workflow dispatch

The workflow uses 

**Identifier:** ` branch (via GitHub Actions)
- Manual workflow dispatch

The workflow uses `
**File:** [e2e-tests/README.md](README.md_docs.md# branch (via github actions)
- manual workflow dispatch

the workflow uses )
**Context:** Found in README.md

###  decorator
2. Use the 

**Identifier:** ` decorator
2. Use the `
**File:** [e2e-tests/README.md](README.md_docs.md# decorator
2- use the )
**Context:** Found in README.md

###  from GitHub Secrets.

## Troubleshooting

### "ANTHROPIC_API_KEY environment variable is required" error
- Set your API key: 

**Identifier:** ` from GitHub Secrets.

## Troubleshooting

### "ANTHROPIC_API_KEY environment variable is required" error
- Set your API key: `
**File:** [e2e-tests/README.md](README.md_docs.md# from github secrets-

## troubleshooting

### "anthropic-api-key environment variable is required" error
- set your api key: )
**Context:** Found in README.md

###  parameter includes the necessary MCP tools
- Check that tool names match the expected format (e.g., 

**Identifier:** ` parameter includes the necessary MCP tools
- Check that tool names match the expected format (e.g., `
**File:** [e2e-tests/README.md](README.md_docs.md# parameter includes the necessary mcp tools
- check that tool names match the expected format (e-g-, )
**Context:** Found in README.md

### "ANTHROPIC_API_KEY

**Identifier:** `"ANTHROPIC_API_KEY`
**File:** [e2e-tests/README.md](README.md_docs.md#"anthropic-api-key)
**Context:** Found in README.md

### (REQUIRED)

**Identifier:** `(REQUIRED)`
**File:** [e2e-tests/README.md](README.md_docs.md#(required))
**Context:** Found in README.md

### (`test_mcp_calculator.py`)

**Identifier:** `(`test_mcp_calculator.py`)`
**File:** [e2e-tests/README.md](README.md_docs.md#(`test-mcp-calculator-py`))
**Context:** Found in README.md

### )

## Adding New E2E Tests

When adding new e2e tests:

1. Mark tests with 

**Identifier:** `)

## Adding New E2E Tests

When adding new e2e tests:

1. Mark tests with `
**File:** [e2e-tests/README.md](README.md_docs.md#)

## adding new e2e tests

when adding new e2e tests:

1- mark tests with )
**Context:** Found in README.md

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

**Identifier:** `)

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
- Pushes to `
**File:** [e2e-tests/README.md](README.md_docs.md#)

tests the mcp (model context protocol) integration with calculator tools:

- **test-basic-addition**: verifies the add tool executes correctly
- **test-division**: tests division with decimal results
- **test-square-root**: validates square root calculations
- **test-power**: tests exponentiation
- **test-multi-step-calculation**: verifies multiple tools can be used in sequence
- **test-tool-permissions-enforced**: ensures permission system works correctly

each test validates:
1- tools are actually called (tooluseblock present in response)
2- correct tool inputs are provided
3- expected results are returned
4- permission system is enforced

## ci/cd integration

these tests run automatically on:
- pushes to )
**Context:** Found in README.md

### ANTHROPIC_API_KEY

**Identifier:** `ANTHROPIC_API_KEY`
**File:** [e2e-tests/README.md](README.md_docs.md#anthropic-api-key)
**Context:** Found in README.md

### Actions

**Identifier:** `Actions`
**File:** [e2e-tests/README.md](README.md_docs.md#actions)
**Context:** Found in README.md

### Adding

**Identifier:** `Adding`
**File:** [e2e-tests/README.md](README.md_docs.md#adding)
**Context:** Found in README.md

### Anthropic

**Identifier:** `Anthropic`
**File:** [e2e-tests/README.md](README.md_docs.md#anthropic)
**Context:** Found in README.md

### CI/CD

**Identifier:** `CI/CD`
**File:** [e2e-tests/README.md](README.md_docs.md#ci/cd)
**Context:** Found in README.md

### Calculator

**Identifier:** `Calculator`
**File:** [e2e-tests/README.md](README.md_docs.md#calculator)
**Context:** Found in README.md

### Check

**Identifier:** `Check`
**File:** [e2e-tests/README.md](README.md_docs.md#check)
**Context:** Found in README.md

### Claude

**Identifier:** `Claude`
**File:** [e2e-tests/README.md](README.md_docs.md#claude)
**Context:** Found in README.md

### Claude,

**Identifier:** `Claude,`
**File:** [e2e-tests/README.md](README.md_docs.md#claude,)
**Context:** Found in README.md

### Code

**Identifier:** `Code`
**File:** [e2e-tests/README.md](README.md_docs.md#code)
**Context:** Found in README.md

### Considerations

**Identifier:** `Considerations`
**File:** [e2e-tests/README.md](README.md_docs.md#considerations)
**Context:** Found in README.md

### Context

**Identifier:** `Context`
**File:** [e2e-tests/README.md](README.md_docs.md#context)
**Context:** Found in README.md

### Correct

**Identifier:** `Correct`
**File:** [e2e-tests/README.md](README.md_docs.md#correct)
**Context:** Found in README.md

### Cost

**Identifier:** `Cost`
**File:** [e2e-tests/README.md](README.md_docs.md#cost)
**Context:** Found in README.md

### Coverage

**Identifier:** `Coverage`
**File:** [e2e-tests/README.md](README.md_docs.md#coverage)
**Context:** Found in README.md

### Dependencies

**Identifier:** `Dependencies`
**File:** [e2e-tests/README.md](README.md_docs.md#dependencies)
**Context:** Found in README.md

### Document

**Identifier:** `Document`
**File:** [e2e-tests/README.md](README.md_docs.md#document)
**Context:** Found in README.md

### Each

**Identifier:** `Each`
**File:** [e2e-tests/README.md](README.md_docs.md#each)
**Context:** Found in README.md

### End

**Identifier:** `End`
**File:** [e2e-tests/README.md](README.md_docs.md#end)
**Context:** Found in README.md

### End-to-End

**Identifier:** `End-to-End`
**File:** [e2e-tests/README.md](README.md_docs.md#end-to-end)
**Context:** Found in README.md

### Ensure

**Identifier:** `Ensure`
**File:** [e2e-tests/README.md](README.md_docs.md#ensure)
**Context:** Found in README.md

### Ensures

**Identifier:** `Ensures`
**File:** [e2e-tests/README.md](README.md_docs.md#ensures)
**Context:** Found in README.md

### Expected

**Identifier:** `Expected`
**File:** [e2e-tests/README.md](README.md_docs.md#expected)
**Context:** Found in README.md

### GitHub

**Identifier:** `GitHub`
**File:** [e2e-tests/README.md](README.md_docs.md#github)
**Context:** Found in README.md

### Important

**Identifier:** `Important`
**File:** [e2e-tests/README.md](README.md_docs.md#important)
**Context:** Found in README.md

### Install

**Identifier:** `Install`
**File:** [e2e-tests/README.md](README.md_docs.md#install)
**Context:** Found in README.md

### Integration

**Identifier:** `Integration`
**File:** [e2e-tests/README.md](README.md_docs.md#integration)
**Context:** Found in README.md

### Keep

**Identifier:** `Keep`
**File:** [e2e-tests/README.md](README.md_docs.md#keep)
**Context:** Found in README.md

### Key

**Identifier:** `Key`
**File:** [e2e-tests/README.md](README.md_docs.md#key)
**Context:** Found in README.md

### Manual

**Identifier:** `Manual`
**File:** [e2e-tests/README.md](README.md_docs.md#manual)
**Context:** Found in README.md

### Mark

**Identifier:** `Mark`
**File:** [e2e-tests/README.md](README.md_docs.md#mark)
**Context:** Found in README.md

### Model

**Identifier:** `Model`
**File:** [e2e-tests/README.md](README.md_docs.md#model)
**Context:** Found in README.md

### New

**Identifier:** `New`
**File:** [e2e-tests/README.md](README.md_docs.md#new)
**Context:** Found in README.md

### Permission

**Identifier:** `Permission`
**File:** [e2e-tests/README.md](README.md_docs.md#permission)
**Context:** Found in README.md

### Protocol

**Identifier:** `Protocol`
**File:** [e2e-tests/README.md](README.md_docs.md#protocol)
**Context:** Found in README.md

### Pushes

**Identifier:** `Pushes`
**File:** [e2e-tests/README.md](README.md_docs.md#pushes)
**Context:** Found in README.md

### Requirements

**Identifier:** `Requirements`
**File:** [e2e-tests/README.md](README.md_docs.md#requirements)
**Context:** Found in README.md

### Run

**Identifier:** `Run`
**File:** [e2e-tests/README.md](README.md_docs.md#run)
**Context:** Found in README.md

### Running

**Identifier:** `Running`
**File:** [e2e-tests/README.md](README.md_docs.md#running)
**Context:** Found in README.md

### Secrets

**Identifier:** `Secrets`
**File:** [e2e-tests/README.md](README.md_docs.md#secrets)
**Context:** Found in README.md

### Set

**Identifier:** `Set`
**File:** [e2e-tests/README.md](README.md_docs.md#set)
**Context:** Found in README.md

### Test

**Identifier:** `Test`
**File:** [e2e-tests/README.md](README.md_docs.md#test)
**Context:** Found in README.md

### Tests

**Identifier:** `Tests`
**File:** [e2e-tests/README.md](README.md_docs.md#tests)
**Context:** Found in README.md

### The

**Identifier:** `The`
**File:** [e2e-tests/README.md](README.md_docs.md#the)
**Context:** Found in README.md

### These

**Identifier:** `These`
**File:** [e2e-tests/README.md](README.md_docs.md#these)
**Context:** Found in README.md

### This

**Identifier:** `This`
**File:** [e2e-tests/README.md](README.md_docs.md#this)
**Context:** Found in README.md

### ToolUseBlock

**Identifier:** `ToolUseBlock`
**File:** [e2e-tests/README.md](README.md_docs.md#tooluseblock)
**Context:** Found in README.md

### Tools

**Identifier:** `Tools`
**File:** [e2e-tests/README.md](README.md_docs.md#tools)
**Context:** Found in README.md

### Troubleshooting

**Identifier:** `Troubleshooting`
**File:** [e2e-tests/README.md](README.md_docs.md#troubleshooting)
**Context:** Found in README.md

### Use

**Identifier:** `Use`
**File:** [e2e-tests/README.md](README.md_docs.md#use)
**Context:** Found in README.md

### Validates

**Identifier:** `Validates`
**File:** [e2e-tests/README.md](README.md_docs.md#validates)
**Context:** Found in README.md

### Verifies

**Identifier:** `Verifies`
**File:** [e2e-tests/README.md](README.md_docs.md#verifies)
**Context:** Found in README.md

### Verify

**Identifier:** `Verify`
**File:** [e2e-tests/README.md](README.md_docs.md#verify)
**Context:** Found in README.md

### When

**Identifier:** `When`
**File:** [e2e-tests/README.md](README.md_docs.md#when)
**Context:** Found in README.md

### `ANTHROPIC_API_KEY`

**Identifier:** ``ANTHROPIC_API_KEY``
**File:** [e2e-tests/README.md](README.md_docs.md#`anthropic-api-key`)
**Context:** Found in README.md

### actual

**Identifier:** `actual`
**File:** [e2e-tests/README.md](README.md_docs.md#actual)
**Context:** Found in README.md

### based

**Identifier:** `based`
**File:** [e2e-tests/README.md](README.md_docs.md#based)
**Context:** Found in README.md

### bash
export ANTHROPIC_API_KEY="your-api-key-here"


**Identifier:** `bash
export ANTHROPIC_API_KEY="your-api-key-here"
`
**File:** [e2e-tests/README.md](README.md_docs.md#bash
export anthropic-api-key="your-api-key-here"
)
**Context:** Found in README.md

### bash
pip install -e ".[dev]"


**Identifier:** `bash
pip install -e ".[dev]"
`
**File:** [e2e-tests/README.md](README.md_docs.md#bash
pip install -e "-[dev]"
)
**Context:** Found in README.md

### bash
python -m pytest e2e-tests/ -v


**Identifier:** `bash
python -m pytest e2e-tests/ -v
`
**File:** [e2e-tests/README.md](README.md_docs.md#bash
python -m pytest e2e-tests/ -v
)
**Context:** Found in README.md

### bash
python -m pytest e2e-tests/ -v -m e2e


**Identifier:** `bash
python -m pytest e2e-tests/ -v -m e2e
`
**File:** [e2e-tests/README.md](README.md_docs.md#bash
python -m pytest e2e-tests/ -v -m e2e
)
**Context:** Found in README.md

### bash
python -m pytest e2e-tests/test_mcp_calculator.py::test_basic_addition -v


**Identifier:** `bash
python -m pytest e2e-tests/test_mcp_calculator.py::test_basic_addition -v
`
**File:** [e2e-tests/README.md](README.md_docs.md#bash
python -m pytest e2e-tests/test-mcp-calculator-py::test-basic-addition -v
)
**Context:** Found in README.md

### calculations

**Identifier:** `calculations`
**File:** [e2e-tests/README.md](README.md_docs.md#calculations)
**Context:** Found in README.md

### calls

**Identifier:** `calls`
**File:** [e2e-tests/README.md](README.md_docs.md#calls)
**Context:** Found in README.md

### correctly

**Identifier:** `correctly`
**File:** [e2e-tests/README.md](README.md_docs.md#correctly)
**Context:** Found in README.md

### costs

**Identifier:** `costs`
**File:** [e2e-tests/README.md](README.md_docs.md#costs)
**Context:** Found in README.md

### decimal

**Identifier:** `decimal`
**File:** [e2e-tests/README.md](README.md_docs.md#decimal)
**Context:** Found in README.md

### denied

**Identifier:** `denied`
**File:** [e2e-tests/README.md](README.md_docs.md#denied)
**Context:** Found in README.md

### division

**Identifier:** `division`
**File:** [e2e-tests/README.md](README.md_docs.md#division)
**Context:** Found in README.md

### environment

**Identifier:** `environment`
**File:** [e2e-tests/README.md](README.md_docs.md#environment)
**Context:** Found in README.md

### error

**Identifier:** `error`
**File:** [e2e-tests/README.md](README.md_docs.md#error)
**Context:** Found in README.md

### errors

**Identifier:** `errors`
**File:** [e2e-tests/README.md](README.md_docs.md#errors)
**Context:** Found in README.md

### executes

**Identifier:** `executes`
**File:** [e2e-tests/README.md](README.md_docs.md#executes)
**Context:** Found in README.md

### exponentiation

**Identifier:** `exponentiation`
**File:** [e2e-tests/README.md](README.md_docs.md#exponentiation)
**Context:** Found in README.md

### fail

**Identifier:** `fail`
**File:** [e2e-tests/README.md](README.md_docs.md#fail)
**Context:** Found in README.md

### incur

**Identifier:** `incur`
**File:** [e2e-tests/README.md](README.md_docs.md#incur)
**Context:** Found in README.md

### make

**Identifier:** `make`
**File:** [e2e-tests/README.md](README.md_docs.md#make)
**Context:** Found in README.md

### marker

**Identifier:** `marker`
**File:** [e2e-tests/README.md](README.md_docs.md#marker)
**Context:** Found in README.md

### multiple

**Identifier:** `multiple`
**File:** [e2e-tests/README.md](README.md_docs.md#multiple)
**Context:** Found in README.md

### only:

**Identifier:** `only:`
**File:** [e2e-tests/README.md](README.md_docs.md#only:)
**Context:** Found in README.md

### permission

**Identifier:** `permission`
**File:** [e2e-tests/README.md](README.md_docs.md#permission)
**Context:** Found in README.md

### plan.

**Identifier:** `plan.`
**File:** [e2e-tests/README.md](README.md_docs.md#plan-)
**Context:** Found in README.md

### pricing

**Identifier:** `pricing`
**File:** [e2e-tests/README.md](README.md_docs.md#pricing)
**Context:** Found in README.md

### required"

**Identifier:** `required"`
**File:** [e2e-tests/README.md](README.md_docs.md#required")
**Context:** Found in README.md

### results

**Identifier:** `results`
**File:** [e2e-tests/README.md](README.md_docs.md#results)
**Context:** Found in README.md

