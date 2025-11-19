# CLAUDE.md - Guardrails AI Development Guide for AI Assistants

> **Last Updated**: 2025-11-19
> **Version**: 0.6.7
> **Repository**: https://github.com/guardrails-ai/guardrails

## Table of Contents

1. [Project Overview](#project-overview)
2. [Codebase Structure](#codebase-structure)
3. [Core Architecture](#core-architecture)
4. [Development Workflows](#development-workflows)
5. [Testing Conventions](#testing-conventions)
6. [Code Quality Standards](#code-quality-standards)
7. [Key Conventions](#key-conventions)
8. [Common Tasks](#common-tasks)
9. [Important Patterns](#important-patterns)
10. [Dos and Don'ts](#dos-and-donts)

---

## Project Overview

**Guardrails AI** is a Python framework (Python 3.9-3.12) that helps build reliable AI applications by:
1. Running Input/Output Guards that detect, quantify, and mitigate specific types of risks
2. Generating structured data from LLMs

**Tech Stack**:
- **Language**: Python 3.9-3.12
- **Dependency Management**: Poetry
- **Package Manager**: pip (with Poetry)
- **Type Checking**: Pyright 1.1.334
- **Linting/Formatting**: Ruff
- **Testing**: Pytest with pytest-cov, pytest-asyncio, pytest-mock
- **Documentation**: Docusaurus (docs website), pydoc-markdown (API docs)
- **Observability**: OpenTelemetry
- **License**: Apache 2.0

**Key Dependencies**:
- `pydantic>=2.0.0, <3.0` - Data validation and type safety
- `openai>=1.30.1,<2.0.0` - OpenAI API integration
- `litellm>=1.37.14,<2.0.0` - Unified LLM provider interface
- `langchain-core>=0.1,<0.4` - LangChain integration
- `lxml>=4.9.3,<7.0.0` - XML parsing (RAIL schemas)
- `typer>=0.9.0,<0.20` - CLI framework

---

## Codebase Structure

### Directory Layout

```
guardrails/
├── guardrails/              # Main source package (175 Python files)
│   ├── guard.py            # Main Guard class (1,357 lines)
│   ├── async_guard.py      # AsyncGuard class (548 lines)
│   ├── validator_base.py   # Base Validator class (621 lines)
│   ├── llm_providers.py    # LLM provider integrations
│   ├── classes/            # Data structures and models (28 files)
│   │   ├── execution/      # Guard execution options
│   │   ├── history/        # Call tracking (Call, Iteration)
│   │   ├── llm/            # LLM-related classes
│   │   ├── schema/         # Schema handling
│   │   ├── validation/     # ValidationResult, ValidatorLogs
│   │   └── ...
│   ├── cli/                # CLI commands (22 files)
│   │   ├── guardrails.py   # Main CLI entry point
│   │   ├── hub/            # Hub commands (install, submit, etc.)
│   │   └── server/         # Server utilities
│   ├── run/                # Execution engines (5 files)
│   │   ├── runner.py       # Sync runner
│   │   ├── async_runner.py # Async runner
│   │   └── stream_runner.py # Streaming runners
│   ├── schema/             # Schema handling (6 files)
│   ├── actions/            # Failure actions (3 files)
│   ├── validators/         # Validator exports
│   ├── utils/              # Utilities (28 files)
│   ├── integrations/       # Framework integrations
│   │   ├── langchain/      # LangChain integration
│   │   ├── llama_index/    # LlamaIndex integration
│   │   └── databricks/     # MLflow instrumentation
│   ├── telemetry/          # OpenTelemetry (9 files)
│   ├── types/              # Type definitions (7 files)
│   ├── validator_service/  # Validator execution services
│   └── ...
├── tests/                   # Test suite (145 test files)
│   ├── unit_tests/         # Unit tests
│   │   ├── test_guard.py   # Guard tests (20,823 lines)
│   │   ├── test_async_guard.py # AsyncGuard tests (20,032 lines)
│   │   └── ...
│   ├── integration_tests/  # Integration tests
│   └── conftest.py         # Pytest configuration
├── docs/                    # Documentation
│   ├── src/                # Source docs
│   ├── dist/               # Built docs
│   └── pydocs/             # API doc generation
├── .github/workflows/       # CI/CD (10 workflows)
├── server_ci/              # Server deployment configs
├── pyproject.toml          # Poetry configuration
├── Makefile                # Build automation
└── .pre-commit-config.yaml # Pre-commit hooks
```

### Key Modules

**Core Components** (guardrails/ root):
- `guard.py` - Main `Guard` class orchestrating validators
- `async_guard.py` - `AsyncGuard` for async operations
- `validator_base.py` - Base `Validator` class and registration
- `llm_providers.py` - LLM provider wrappers and integrations
- `api_client.py` - Guardrails API client
- `settings.py` - Global settings management
- `logger.py` - Logging infrastructure

**Classes** (guardrails/classes/):
- `execution/` - GuardExecutionOptions
- `history/` - Call tracking (Call, Iteration, CallInputs, Outputs)
- `llm/` - LLMResponse, PromptCallable
- `validation/` - ValidationResult, ValidationSummary, ValidatorLogs
- `schema/` - ModelSchema, ProcessedSchema

**Utilities** (guardrails/utils/):
- `validator_utils.py` - Validator management
- `pydantic_utils.py` - Pydantic integration
- `openai_utils/` - OpenAI-specific utilities
- `structured_data_utils.py` - Structured output handling
- `telemetry_utils.py` - Telemetry collection
- `hub_telemetry_utils.py` - Hub-specific telemetry

---

## Core Architecture

### 1. Guard System

**Guard** is the main API for creating and managing validators:

```python
# Location: guardrails/guard.py:102
class Guard(IGuard, Generic[OT]):
    """Main orchestrator for validation"""
```

**Key Features**:
- Supports multiple validators via `.use()` and `.use_many()`
- Schema-driven validation (Pydantic, JSON Schema, RAIL)
- OnFailAction strategies: EXCEPTION, REASK, FIX, FILTER, REFRAIN, NOOP
- History tracking for all validations
- Sync and async execution
- Streaming support

**Guard Creation Patterns**:
```python
# From Pydantic model
guard = Guard.for_pydantic(output_class=MyModel)

# Direct instantiation with validators
guard = Guard().use(RegexMatch, regex="...")

# Multiple validators
guard = Guard().use_many(
    CompetitorCheck(...),
    ToxicLanguage(...)
)
```

### 2. Validator System

**Base Validator** (guardrails/validator_base.py):
- All validators inherit from `Validator` class
- Implement `validate()` method
- Return `PassResult` or `FailResult`
- Support for streaming validation
- Metadata requirements system
- Remote inference support for complex validators

**Validator Registration**:
```python
@register_validator(name="my-validator", data_type="string")
class MyValidator(Validator):
    def validate(self, value, metadata):
        # validation logic
        return PassResult() or FailResult()
```

### 3. Runner Pattern

**Execution Runners** (guardrails/run/):
- `Runner` - Synchronous execution
- `AsyncRunner` - Async execution
- `StreamRunner` - Streaming sync execution
- `AsyncStreamRunner` - Streaming async execution

**Responsibility**: Execute validators, handle reasks, manage iterations, track telemetry

### 4. Schema Abstraction

**Schema Types** (guardrails/schema/):
- RAIL format (.rail files) - XML-based schema (legacy)
- Pydantic models - Python class-based schemas
- JSON schemas - Standard JSON schema format
- Primitive schemas - Simple type validations

**Conversion**: All schemas converted to internal representation for unified processing

### 5. OnFail Actions (Strategy Pattern)

**Action Types** (guardrails/actions/):
- `EXCEPTION` - Raise exception on failure
- `REASK` - Prompt LLM for correction
- `FIX` - Attempt to fix invalid content
- `FILTER` - Remove invalid content
- `REFRAIN` - Skip validation
- `NOOP` - No operation
- `FIX_REASK` - Fix then reask if still invalid
- `CUSTOM` - Custom action handler

**Configuration**: Can be set per-validator or per-guard

### 6. Hub Architecture

**Guardrails Hub** (guardrails/hub/):
- Centralized validator repository
- CLI-based installation: `guardrails hub install hub://guardrails/validator-name`
- JWT authentication for Hub access
- Package management via `validator_package_service`
- Version management and dependencies

### 7. Telemetry and Observability

**OpenTelemetry Integration** (guardrails/telemetry/):
- Guard execution tracing
- Validator execution tracing
- Runner tracing
- Hub telemetry for usage analytics
- SQLite-based call tracing for debugging
- Context store for state sharing

### 8. LLM Provider Integration

**Provider Support** (guardrails/llm_providers.py):
- Wrapper pattern for different LLM providers
- Support for OpenAI, Anthropic, local models via LiteLLM
- Unified interface
- Function calling support for structured outputs
- Streaming support

---

## Development Workflows

### Initial Setup

```bash
# 1. Clone repository
git clone https://github.com/guardrails-ai/guardrails.git
cd guardrails

# 2. Install Poetry dependencies (creates .venv)
make dev        # Install dev dependencies
# OR
make full       # Install all extras (recommended for development)

# 3. Install pre-commit hooks
pre-commit install
```

### Daily Development Workflow

```bash
# 1. Make changes to code

# 2. Run autoformat (Ruff)
make autoformat

# 3. Run type checking (Pyright)
make type

# 4. Run linting (Ruff)
make lint

# 5. Run tests
make test        # All tests
make test-cov    # Tests with coverage

# 6. Commit (pre-commit hooks run automatically)
git add .
git commit -m "Description of changes"
```

### Make Commands

```bash
make autoformat     # Format code with ruff and docformatter
make type           # Type check with pyright
make lint           # Lint with ruff (no fixes)
make test           # Run pytest
make test-cov       # Run pytest with coverage
make dev            # Install dev dependencies
make full           # Install all extras
make docs-serve     # Serve documentation locally
make docs-gen       # Generate API documentation
make refresh        # Remove and recreate virtual environment
make precommit      # Run pre-commit checks manually
```

### Branch Strategy

- `main` - Production branch
- `dev` - Development branch
- Feature branches: `feat/*`
- Version branches: `0.*.*`

### CI/CD Pipeline

**Workflows** (.github/workflows/ci.yml):

1. **LicenseChecks** - Verify license compliance (Python 3.9-3.12)
2. **Linting** - Ruff linting (Python 3.9-3.12)
3. **Typing** - Pyright type checking (Python 3.9-3.12)
4. **Pytests** - Full test suite with coverage (Python 3.9-3.12, runs on LargeBois runners)

**All checks must pass before merging PRs**

---

## Testing Conventions

### Test Organization

```
tests/
├── conftest.py              # Shared fixtures
├── data/                    # Test data files
├── unit_tests/              # Unit tests
│   ├── test_guard.py        # Core guard tests
│   ├── test_async_guard.py  # Async guard tests
│   ├── test_validator_base.py # Validator tests
│   ├── actions/             # Action tests
│   ├── classes/             # Class tests
│   ├── cli/                 # CLI tests
│   └── ...
└── integration_tests/       # Integration tests
    ├── integrations/        # Framework integration tests
    ├── test_assets/         # Test fixtures
    │   ├── validators/
    │   ├── rail_specs/
    │   └── fixtures/
    └── ...
```

### Test Naming

- Files: `test_*.py`
- Classes: `Test*`
- Functions: `test_*`

### Test Patterns

```python
# Unit test example
def test_guard_validates_string():
    guard = Guard().use(RegexMatch, regex=r"\d+")
    result = guard.validate("123")
    assert result.validation_passed

# Async test example
@pytest.mark.asyncio
async def test_async_guard_validates():
    guard = AsyncGuard().use(...)
    result = await guard.validate_async(...)
    assert result.validation_passed

# Mocking example
def test_with_mock(mocker):
    mock_llm = mocker.patch('guardrails.llm_providers.OpenAIProvider')
    # test logic
```

### Test Markers

```python
# Custom marker for tests that need special setup
@pytest.mark.no_hub_telemetry_mock
def test_hub_telemetry():
    # test logic
```

### Running Tests

```bash
# All tests
pytest tests/

# Specific test file
pytest tests/unit_tests/test_guard.py

# Specific test function
pytest tests/unit_tests/test_guard.py::test_guard_validates_string

# With coverage
pytest tests/ --cov=./guardrails/ --cov-report=xml

# View coverage in browser
pytest tests/ --cov=./guardrails/ --cov-report html && open htmlcov/index.html
```

### Test Configuration

**pyproject.toml**:
```toml
[tool.pytest.ini_options]
python_classes = ["Test"]
python_functions = ["test_"]
python_files = ["test_*.py"]
testpaths = ["tests"]
markers = ["no_hub_telemetry_mock"]
```

---

## Code Quality Standards

### Type Checking

**Tool**: Pyright 1.1.334

**Configuration** (pyrightconfig.json):
```json
{
  "include": ["guardrails"],
  "typeCheckingMode": "basic"
}
```

**Usage**:
```bash
make type
# OR
pyright guardrails/
```

**Conventions**:
- All functions must have type hints
- Use `from typing import ...` for complex types
- Use `from typing_extensions import ...` for newer typing features
- Pydantic models for data validation
- Generic types for type-safe APIs: `Guard[OT]`, `Generic[OT]`

### Linting and Formatting

**Tool**: Ruff (replaces black, flake8, isort)

**Configuration** (pyproject.toml):
```toml
[tool.ruff.lint]
select = ["E4", "E7", "E9", "F", "E501"]
ignore = ["E731", "E203", "E741"]

[tool.ruff.lint.per-file-ignores]
"*.ipynb" = ["E501"]
```

**Usage**:
```bash
# Check and fix
make autoformat

# Check only
make lint

# Manual
ruff check guardrails/ tests/ --fix
ruff format guardrails/ tests/
```

**Pre-commit Hooks** (.pre-commit-config.yaml):
```yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.13.0
    hooks:
      - id: ruff
        args: ["--fix"]
      - id: ruff-format
```

### License Compliance

**Tool**: liccheck

**Configuration** (pyproject.toml):
- Authorized licenses: BSD, MIT, Apache 2.0, ISC, PSF, etc.
- Unauthorized licenses: GPL v3
- Level: Paranoid

**Usage**:
```bash
liccheck
```

### Documentation Standards

**Docstrings**:
- Use Google-style docstrings
- Document all public APIs
- Include type information in docstrings

**Example**:
```python
def validate(self, value: str, metadata: dict) -> ValidationResult:
    """Validates the input value.

    Args:
        value: The value to validate.
        metadata: Additional metadata for validation.

    Returns:
        ValidationResult with pass/fail status.

    Raises:
        ValidationError: If validation configuration is invalid.
    """
```

---

## Key Conventions

### 1. Code Organization

**Flat over Nested**:
- Key files at root of guardrails/ (guard.py, validator_base.py, llm_providers.py)
- Specialized code in subdirectories (classes/, utils/, cli/, etc.)

**Single Responsibility**:
- Each module has one clear purpose
- Utilities are shared via utils/ directory
- Framework-specific code isolated in integrations/

**Public API via __init__.py**:
```python
# guardrails/__init__.py exports main API
from guardrails.guard import Guard
from guardrails.async_guard import AsyncGuard
from guardrails.validator_base import Validator, register_validator
# etc.
```

### 2. Naming Conventions

**Files**:
- `snake_case.py` for all Python files
- `test_*.py` for test files
- Descriptive names: `validator_base.py`, `llm_providers.py`

**Classes**:
- `PascalCase` for classes: `Guard`, `Validator`, `ValidationResult`
- Descriptive names reflecting purpose

**Functions/Methods**:
- `snake_case` for functions and methods
- Verb-based names: `validate()`, `execute()`, `parse_schema()`

**Constants**:
- `UPPER_SNAKE_CASE` for constants
- Defined in constants/ directory or at module level

**Type Variables**:
- `OT` for output type: `Guard[OT]`
- `T` for generic type: `Generic[T]`

### 3. Type Hints

**Always use type hints**:
```python
def validate(self, value: str, metadata: dict) -> ValidationResult:
    pass

# Generics
class Guard(Generic[OT]):
    pass

# Optional types
from typing import Optional
def get_validator(name: str) -> Optional[Validator]:
    pass
```

### 4. Pydantic Models

**Use Pydantic for data validation**:
```python
from pydantic import BaseModel, Field

class ValidationResult(BaseModel):
    validation_passed: bool
    error_message: Optional[str] = None
    validated_output: Optional[Any] = None
```

### 5. Error Handling

**Custom Exceptions** (guardrails/errors/):
- Define specific exception types
- Inherit from appropriate base exceptions
- Include helpful error messages

**Example**:
```python
class ValidationError(Exception):
    """Raised when validation fails."""
    pass
```

### 6. Async Support

**Async/Await Pattern**:
- Use `async def` for async functions
- Use `await` for async calls
- Separate sync and async implementations: `Guard` vs `AsyncGuard`

**Example**:
```python
class AsyncGuard:
    async def validate_async(self, value: str) -> ValidationResult:
        # async validation logic
        return await self._validate(value)
```

### 7. Logging

**Use guardrails.logger**:
```python
from guardrails.logger import logger

logger.info("Starting validation")
logger.warning("Validation warning")
logger.error("Validation failed", exc_info=True)
```

### 8. Telemetry

**OpenTelemetry Integration**:
- Use telemetry for observability
- Trace guard execution, validator execution, runner execution
- Context propagation via stores/context.py

### 9. Configuration

**Settings Management**:
- Global settings in settings.py
- User settings in ~/.guardrailsrc
- Environment variables supported

**Example .guardrailsrc**:
```
id="user-id"
enable_metrics=false
```

### 10. CLI Design

**Use Typer**:
```python
import typer

app = typer.Typer()

@app.command()
def install(validator: str):
    """Install a validator from Guardrails Hub."""
    # implementation
```

---

## Common Tasks

### Adding a New Validator

1. **Create validator class**:
```python
# guardrails/validators/my_validator.py
from guardrails.validator_base import Validator, register_validator
from guardrails.classes.validation import PassResult, FailResult

@register_validator(name="my-validator", data_type="string")
class MyValidator(Validator):
    def validate(self, value: str, metadata: dict):
        if self._is_valid(value):
            return PassResult()
        return FailResult(error_message="Validation failed")
```

2. **Add tests**:
```python
# tests/unit_tests/test_my_validator.py
def test_my_validator_passes():
    validator = MyValidator()
    result = validator.validate("valid value", {})
    assert isinstance(result, PassResult)
```

3. **Update documentation** (if public API)

### Adding a New CLI Command

1. **Create command file**:
```python
# guardrails/cli/my_command.py
import typer

def my_command(arg: str):
    """Command description."""
    # implementation
```

2. **Register in CLI**:
```python
# guardrails/cli/guardrails.py
from guardrails.cli.my_command import my_command

app.command()(my_command)
```

3. **Add tests**:
```python
# tests/unit_tests/cli/test_my_command.py
def test_my_command():
    # test logic
```

### Adding a New Integration

1. **Create integration module**:
```python
# guardrails/integrations/my_framework/
# __init__.py, adapter.py, etc.
```

2. **Add tests**:
```python
# tests/integration_tests/integrations/my_framework/
```

3. **Update documentation**:
- Add guide in docs/src/integrations/
- Update README.md if major integration

### Updating Dependencies

1. **Update pyproject.toml**:
```toml
[project.dependencies]
new-package = ">=1.0.0,<2.0.0"
```

2. **Update lock file**:
```bash
poetry lock --no-update
```

3. **Test**:
```bash
make refresh  # Recreate venv
make test
```

### Releasing a New Version

1. **Update version** in pyproject.toml and guardrails/version.py
2. **Update CHANGELOG** (if exists)
3. **Run full test suite**: `make test`
4. **Create release** via GitHub (triggers release_version.yml workflow)
5. **Publish to PyPI** (automated via CI)

---

## Important Patterns

### 1. Validator Pattern

**Structure**:
```python
@register_validator(name="validator-name", data_type="string")
class MyValidator(Validator):
    def __init__(self, param1: str, **kwargs):
        super().__init__(**kwargs)
        self.param1 = param1

    def validate(self, value: str, metadata: dict):
        # Validation logic
        if valid:
            return PassResult()
        return FailResult(error_message="Error")
```

**Key Points**:
- Use `@register_validator` decorator
- Inherit from `Validator`
- Implement `validate()` method
- Return `PassResult` or `FailResult`

### 2. Guard Orchestration Pattern

**Usage**:
```python
# Create guard with validators
guard = Guard().use_many(
    Validator1(param1="value1"),
    Validator2(param2="value2")
)

# Validate
result = guard.validate("input value")

# Validate with LLM
result = guard(
    llm_api=openai.completions.create,
    prompt="Generate output",
    engine="gpt-4"
)
```

### 3. Schema-Driven Validation

**From Pydantic**:
```python
class Output(BaseModel):
    field1: str
    field2: int

guard = Guard.for_pydantic(output_class=Output)
```

**From JSON Schema**:
```python
schema = {"type": "object", "properties": {...}}
guard = Guard.from_json_schema(schema)
```

### 4. OnFail Strategy Pattern

**Configuration**:
```python
# Per-validator
guard = Guard().use(
    Validator1(on_fail=OnFailAction.EXCEPTION)
)

# Per-guard
guard = Guard(on_fail=OnFailAction.REASK)
```

### 5. Telemetry Pattern

**Tracing**:
```python
from guardrails.telemetry import trace_guard_execution

@trace_guard_execution
def execute_guard():
    # execution logic
```

### 6. Context Management

**Using Context Store**:
```python
from guardrails.stores.context import get_context, set_context

# Set context
set_context("key", value)

# Get context
value = get_context("key")
```

### 7. Async Pattern

**Async Guards**:
```python
from guardrails.async_guard import AsyncGuard

guard = AsyncGuard().use(...)
result = await guard.validate_async("value")
```

### 8. Streaming Pattern

**Streaming Validation**:
```python
guard = Guard().use(...)
for chunk in guard.validate_stream(stream):
    # Process chunk
```

---

## Dos and Don'ts

### DO

1. **Use type hints everywhere**
   ```python
   def validate(self, value: str) -> ValidationResult:
   ```

2. **Use Pydantic for data models**
   ```python
   class MyModel(BaseModel):
       field: str
   ```

3. **Write comprehensive tests**
   - Unit tests for all new code
   - Integration tests for framework integrations
   - Aim for high code coverage

4. **Follow the existing code structure**
   - Place validators in validators/
   - Place utilities in utils/
   - Place integrations in integrations/

5. **Use the existing error types**
   ```python
   from guardrails.errors import ValidationError
   ```

6. **Add telemetry to new features**
   ```python
   from guardrails.telemetry import trace_operation
   ```

7. **Update documentation**
   - Add docstrings to all public APIs
   - Update docs/ when adding features

8. **Run pre-commit hooks**
   ```bash
   make autoformat
   make type
   make lint
   ```

9. **Test across Python versions**
   - CI tests Python 3.9, 3.10, 3.11, 3.12
   - Ensure compatibility

10. **Use Poetry for dependency management**
    ```bash
    poetry add new-package
    poetry lock
    ```

### DON'T

1. **Don't bypass type checking**
   ```python
   # Bad
   def validate(self, value):  # No type hints

   # Good
   def validate(self, value: str) -> ValidationResult:
   ```

2. **Don't add dependencies without justification**
   - Every dependency increases maintenance burden
   - Check if functionality exists in existing deps

3. **Don't ignore test failures**
   - All tests must pass before merging
   - Fix or update failing tests

4. **Don't use GPL-licensed dependencies**
   - Check license compliance with `liccheck`
   - Use authorized licenses only

5. **Don't skip documentation**
   - All public APIs need docstrings
   - Update docs/ for user-facing features

6. **Don't hardcode values**
   ```python
   # Bad
   API_URL = "https://api.example.com"

   # Good
   API_URL = os.getenv("API_URL", "https://api.example.com")
   ```

7. **Don't create tight coupling**
   - Use dependency injection
   - Keep modules independent

8. **Don't ignore telemetry**
   - Add tracing to new execution paths
   - Use OpenTelemetry standards

9. **Don't break backward compatibility**
   - Deprecate features before removing
   - Follow semantic versioning

10. **Don't commit directly to main**
    - Use feature branches
    - Create PRs for review

---

## Additional Resources

### Documentation

- **Official Docs**: https://www.guardrailsai.com/docs
- **API Reference**: https://www.guardrailsai.com/docs/api_reference
- **Guardrails Hub**: https://hub.guardrailsai.com/
- **Blog**: https://www.guardrailsai.com/blog

### Community

- **Discord**: https://discord.gg/gw4cR9QvYE
- **Twitter/X**: https://x.com/guardrails_ai
- **GitHub Issues**: https://github.com/guardrails-ai/guardrails/issues

### Contributing

- See CONTRIBUTING.md for contribution guidelines
- Join Discord to discuss features and bugs
- Check existing issues before creating new ones

---

## Quick Reference

### Essential Commands

```bash
# Setup
make dev              # Install dev dependencies
make full             # Install all dependencies

# Development
make autoformat       # Format code
make type             # Type check
make lint             # Lint code
make test             # Run tests
make test-cov         # Tests with coverage

# Documentation
make docs-serve       # Serve docs locally
make docs-gen         # Generate API docs

# Maintenance
make refresh          # Recreate virtual environment
poetry lock           # Update lock file
```

### File Locations

| Component | Location |
|-----------|----------|
| Main Guard | `guardrails/guard.py` |
| Async Guard | `guardrails/async_guard.py` |
| Validator Base | `guardrails/validator_base.py` |
| CLI Entry | `guardrails/cli/guardrails.py` |
| Tests | `tests/unit_tests/`, `tests/integration_tests/` |
| Docs | `docs/src/` |
| Config | `pyproject.toml`, `.pre-commit-config.yaml` |

### Key Classes

| Class | Purpose | Location |
|-------|---------|----------|
| `Guard` | Main validation orchestrator | `guardrails/guard.py:102` |
| `AsyncGuard` | Async validation orchestrator | `guardrails/async_guard.py` |
| `Validator` | Base validator class | `guardrails/validator_base.py` |
| `ValidationResult` | Validation result container | `guardrails/classes/validation/` |
| `Runner` | Sync execution runner | `guardrails/run/runner.py` |
| `AsyncRunner` | Async execution runner | `guardrails/run/async_runner.py` |

---

**Last Updated**: 2025-11-19
**Maintainer**: Guardrails AI Team
**For Issues**: https://github.com/guardrails-ai/guardrails/issues
