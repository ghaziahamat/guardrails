# Guardrails AI - Technical Specification

**Version**: 0.6.7
**License**: Apache 2.0
**Repository**: https://github.com/guardrails-ai/guardrails
**Documentation**: https://www.guardrailsai.com/docs

---

## Table of Contents
1. [Executive Summary](#executive-summary)
2. [System Architecture](#system-architecture)
3. [Core Components](#core-components)
4. [Data Flow & Execution Model](#data-flow--execution-model)
5. [Module Specifications](#module-specifications)
6. [Dependencies](#dependencies)
7. [API Reference](#api-reference)
8. [Configuration & Settings](#configuration--settings)
9. [Extension Points](#extension-points)
10. [Performance Characteristics](#performance-characteristics)
11. [Security Considerations](#security-considerations)

---

## Executive Summary

### Purpose
Guardrails AI is a production-grade Python framework (v0.6.7) designed to add reliability, safety, and structure to Large Language Model (LLM) applications through:
- Input/Output validation guards
- Structured data generation
- Risk detection and mitigation
- Multi-LLM provider support

### Design Philosophy
- **Modularity**: Composable validators and extensible architecture
- **Flexibility**: Support for 100+ LLM providers via LiteLLM
- **Observability**: Built-in telemetry, tracing, and history tracking
- **Developer Experience**: Simple API with powerful abstractions

### Target Use Cases
1. Production LLM applications requiring safety guarantees
2. Structured data extraction from unstructured LLM outputs
3. Multi-stage validation pipelines
4. LLM application monitoring and observability
5. Risk mitigation (PII, toxicity, hallucinations, etc.)

---

## System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Application Layer                        │
│  (User Code, LangChain, LlamaIndex, FastAPI, etc.)          │
└─────────────────────┬───────────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────────┐
│                   Guard Interface                            │
│         (Guard, AsyncGuard, StreamRunner)                    │
└─────────────┬─────────────────────────┬─────────────────────┘
              │                         │
    ┌─────────▼─────────┐    ┌──────────▼──────────┐
    │   Runner System   │    │   Validator System  │
    │  - Runner         │    │  - ValidatorBase    │
    │  - AsyncRunner    │    │  - ValidatorService │
    │  - StreamRunner   │    │  - Hub Validators   │
    └─────────┬─────────┘    └──────────┬──────────┘
              │                         │
    ┌─────────▼─────────────────────────▼──────────┐
    │            LLM Provider Layer                 │
    │  (OpenAI, Anthropic, LiteLLM, Custom)        │
    └─────────┬─────────────────────────────────────┘
              │
    ┌─────────▼─────────────────────────────────────┐
    │     Supporting Infrastructure                  │
    │  - Schema Management                          │
    │  - Telemetry & Tracing (OpenTelemetry)       │
    │  - History & Call Tracking                    │
    │  - Remote Inference                           │
    │  - Settings & Configuration                   │
    └───────────────────────────────────────────────┘
```

### Component Interaction Flow

```
User Request
    │
    ▼
┌─────────────┐
│   Guard     │ ◄── Orchestration & Configuration
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Runner    │ ◄── Execution Logic & Iteration Management
└──────┬──────┘
       │
       ├──► Input Validation (Validator Service)
       │
       ├──► LLM Call (LLM Provider Wrapper)
       │
       ├──► Output Validation (Validator Service)
       │
       ├──► Reask Logic (if validation fails)
       │
       ▼
┌─────────────┐
│  Outcome    │ ◄── Final Result + History + Telemetry
└─────────────┘
```

---

## Core Components

### 1. Guard System

**Location**: `guardrails/guard.py` (1357 lines), `guardrails/async_guard.py` (548 lines)

**Responsibility**: Primary orchestration interface for all guard operations

**Key Classes**:
- `Guard`: Synchronous guard implementation
- `AsyncGuard`: Asynchronous guard implementation

**Core Attributes**:
```python
class Guard:
    id: str                              # Unique identifier
    name: Optional[str]                  # Human-readable name
    description: Optional[str]           # Documentation
    validators: List[Validator]          # Applied validators
    output_schema: Optional[Schema]      # Expected output structure
    num_reasks: int = 0                  # Maximum reask attempts
    history: Stack[Call]                 # Execution history
    tracer: Optional[Tracer]            # OpenTelemetry tracer
```

**Factory Methods**:
1. `Guard()` - Basic initialization
2. `Guard.for_pydantic(output_class)` - From Pydantic model
3. `Guard.for_rail(rail_file)` - From RAIL XML file
4. `Guard.for_rail_string(rail_string)` - From RAIL XML string
5. `Guard.for_string(validators)` - String-only validation

**Key Methods**:
- `use(validator_class, **kwargs)`: Add single validator
- `use_many(*validators)`: Add multiple validators
- `validate(value, **kwargs)`: Validate without LLM
- `__call__(llm_api, **kwargs)`: Execute with LLM
- `parse(llm_output)`: Parse existing LLM output

### 2. Validator System

**Location**:
- Base: `guardrails/validator_base.py` (621 lines)
- Service: `guardrails/validator_service/` (47KB)
- Hub: `guardrails/validators/`

**Responsibility**: Validation logic execution and management

**Key Classes**:

```python
class Validator(ABC):
    """Abstract base for all validators"""

    # Class-level metadata
    name: str                            # Validator identifier
    data_type: str                       # Supported data type
    has_guardrails_endpoint: bool        # Remote inference support

    # Instance configuration
    on_fail: OnFailAction                # Failure handling strategy
    use_remote: bool = False             # Remote inference flag

    @abstractmethod
    def validate(self, value: Any, metadata: Dict) -> Dict:
        """
        Core validation logic

        Returns:
            {
                "outcome": "pass" | "fail" | "exception",
                "error_message": str (if failed),
                "fix_value": Any (if fix action)
            }
        """
        pass
```

**Validator Service Architecture**:
```python
class ValidatorServiceBase:
    """Manages validator execution"""

    def validate(
        self,
        value: Any,
        metadata: Dict,
        validator_map: ValidatorMap,
        **kwargs
    ) -> ValidationResult:
        """Execute validators sequentially or in parallel"""
        pass

class SequentialValidatorService(ValidatorServiceBase):
    """Executes validators one at a time"""

class AsyncValidatorService(ValidatorServiceBase):
    """Executes validators asynchronously"""
```

**OnFailAction Types**:
```python
class OnFailAction(str, Enum):
    EXCEPTION = "exception"   # Raise exception
    REASK = "reask"          # Retry with corrective prompt
    FILTER = "filter"        # Remove invalid portions
    REFRAIN = "refrain"      # Return None
    FIX = "fix"              # Auto-correct
    CUSTOM = "custom"        # User-defined handler
    NOOP = "noop"            # No action (warn only)
```

### 3. Runner System

**Location**: `guardrails/run/` (66KB)

**Responsibility**: Execute guard logic with LLM interaction and iteration management

**Key Classes**:
```python
class Runner:
    """Synchronous execution"""
    def __call__(
        self,
        call_log: Call,
        prompt: str,
        instructions: str,
        output_schema: Schema,
        **kwargs
    ) -> ValidationOutcome:
        pass

class AsyncRunner:
    """Asynchronous execution"""
    async def __call__(...) -> ValidationOutcome:
        pass

class StreamRunner:
    """Streaming execution"""
    def __call__(...) -> Iterator[ValidationOutcome]:
        pass

class AsyncStreamRunner:
    """Async streaming execution"""
    async def __call__(...) -> AsyncIterator[ValidationOutcome]:
        pass
```

**Execution Flow**:
1. **Preparation**: Parse schema, prepare prompt
2. **Input Validation**: Run input validators
3. **LLM Call**: Execute LLM API with formatted prompt
4. **Output Validation**: Run output validators
5. **Failure Handling**: Apply OnFailAction (exception, reask, filter, etc.)
6. **Iteration**: Retry if reask action (up to num_reasks)
7. **Result**: Return ValidationOutcome

### 4. Schema Management

**Location**: `guardrails/schema/` (69KB)

**Responsibility**: Schema conversion, validation, and management

**Supported Schema Types**:
1. **Pydantic Models** → JSON Schema
2. **JSON Schema** → Internal representation
3. **RAIL (XML)** → JSON Schema
4. **Primitive Types** → JSON Schema

**Key Modules**:
```python
# guardrails/schema/pydantic_schema.py
def pydantic_model_to_schema(model: Type[BaseModel]) -> ModelSchema:
    """Convert Pydantic model to JSON Schema"""

# guardrails/schema/rail_schema.py
def rail_file_to_schema(rail_file: str) -> ModelSchema:
    """Parse RAIL XML file to schema"""

# guardrails/schema/validator.py
def validate_json_schema(schema: Dict) -> bool:
    """Validate JSON Schema correctness"""
```

**ProcessedSchema Class**:
```python
class ProcessedSchema:
    """Processed schema with metadata"""
    json_schema: Dict                # JSON Schema representation
    validator_map: ValidatorMap      # Validators per field
    reask_prompt_template: str       # Template for reask prompts
    reask_instructions_template: str # Template for reask instructions
```

### 5. LLM Provider Layer

**Location**: `guardrails/llm_providers.py` (909 lines)

**Responsibility**: Abstract LLM provider differences and provide unified interface

**Supported Providers**:
- **OpenAI**: GPT-3.5, GPT-4, GPT-4o (with function calling)
- **Anthropic**: Claude 2, Claude 3 (Haiku, Sonnet, Opus)
- **Cohere**: Command, Command-R
- **HuggingFace**: Any transformers model
- **LiteLLM**: 100+ providers (Bedrock, Azure, Vertex AI, etc.)
- **Manifest ML**: Prompt management
- **Custom**: User-defined wrappers

**Key Classes**:
```python
class PromptCallableBase(ABC):
    """Base class for LLM provider wrappers"""

    @abstractmethod
    def __call__(self, *args, **kwargs) -> LLMResponse:
        """Execute LLM call"""

class OpenAIWrapper(PromptCallableBase):
    """OpenAI API wrapper with function calling support"""

class AnthropicWrapper(PromptCallableBase):
    """Anthropic API wrapper"""
```

**LLM API Enum**:
```python
class LLMAPIEnum(str, Enum):
    OPENAI = "openai"
    ANTHROPIC = "anthropic"
    COHERE = "cohere"
    HUGGINGFACE = "huggingface"
    LITELLM = "litellm"
    MANIFEST = "manifest"
```

**Function Calling Support**:
```python
def json_function_calling_tool(schema: Dict) -> Dict:
    """
    Convert JSON schema to OpenAI function calling format

    Returns:
        {
            "type": "function",
            "function": {
                "name": "...",
                "description": "...",
                "parameters": schema
            }
        }
    """
```

### 6. History & Tracing

**Location**: `guardrails/classes/history/` (124KB)

**Responsibility**: Track execution history and provide audit trail

**Key Classes**:
```python
class Call:
    """Single guard execution"""
    id: str
    iterations: List[Iteration]
    inputs: CallInputs
    outputs: CallOutputs
    exception: Optional[Exception]

class Iteration:
    """Single validation iteration within a call"""
    id: str
    index: int
    call_id: str
    inputs: IterationInputs
    outputs: IterationOutputs
    validations: List[ValidationResult]

class ValidationResult:
    """Individual validator result"""
    validator_name: str
    validator_instance_id: str
    passed: bool
    error_message: Optional[str]
    fix_value: Optional[Any]
    start_time: datetime
    end_time: datetime
```

**Call Tracing**:
```python
# guardrails/call_tracing/trace_handler.py
class SQLiteTraceHandler:
    """Persist call history to SQLite"""

    def log_call(self, call: Call):
        """Save call to database"""

    def get_call(self, call_id: str) -> Call:
        """Retrieve call by ID"""
```

### 7. Telemetry System

**Location**: `guardrails/telemetry/` (60KB)

**Responsibility**: OpenTelemetry integration for observability

**Components**:
```python
# OpenTelemetry integration
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider

def trace_guard_execution(guard_name: str):
    """Create span for guard execution"""
    tracer = trace.get_tracer(__name__)
    with tracer.start_as_current_span(f"guard.{guard_name}") as span:
        span.set_attribute("guard.name", guard_name)
        span.set_attribute("guard.version", VERSION)
        # ... execution

# Hub telemetry
class HubTelemetry:
    """Track validator usage from Hub"""

    def log_validator_usage(
        self,
        validator_name: str,
        success: bool,
        latency_ms: float
    ):
        """Log validator execution metrics"""
```

**Tracing Context**:
```python
class Context:
    """Thread-local context for tracing"""
    tracer: Optional[Tracer]
    guard_name: Optional[str]
    call_kwargs: Dict[str, Any]

# Context vars for async support
tracer_context_var: ContextVar[Optional[Tracer]]
```

---

## Data Flow & Execution Model

### Standard Validation Flow

```
┌──────────────┐
│ User Input   │
└──────┬───────┘
       │
       ▼
┌──────────────────────────────────────────┐
│  1. Guard Initialization                 │
│     - Load validators                    │
│     - Parse schema                       │
│     - Setup tracer                       │
└──────┬───────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────┐
│  2. Input Validation (Optional)          │
│     - Run input validators               │
│     - Apply OnFailAction                 │
└──────┬───────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────┐
│  3. Prompt Construction                  │
│     - Inject schema into prompt          │
│     - Format for LLM provider            │
│     - Add instructions                   │
└──────┬───────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────┐
│  4. LLM Invocation                       │
│     - Call LLM API                       │
│     - Handle streaming (if enabled)      │
│     - Parse response                     │
└──────┬───────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────┐
│  5. Output Validation                    │
│     - Parse structured output            │
│     - Run output validators              │
│     - Collect validation results         │
└──────┬───────────────────────────────────┘
       │
       ├─ All Pass ──────────────────┐
       │                             │
       └─ Any Fail                   │
           │                         │
           ▼                         │
    ┌─────────────────────────┐     │
    │  6. OnFailAction        │     │
    │     - EXCEPTION: Raise  │     │
    │     - REASK: Retry      │─┐   │
    │     - FILTER: Remove    │ │   │
    │     - FIX: Correct      │ │   │
    │     - REFRAIN: None     │ │   │
    └─────────────────────────┘ │   │
                                │   │
           ┌────────────────────┘   │
           │ (if REASK &            │
           │  iterations < max)     │
           │                        │
           ▼                        │
    ┌──────────────────┐            │
    │  7. Reask Loop   │            │
    │     - Update     │            │
    │       prompt     │            │
    │     - Goto step 4│            │
    └──────────────────┘            │
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │  8. Final Outcome   │
                         │     - validated_    │
                         │       output        │
                         │     - history       │
                         │     - telemetry     │
                         └─────────────────────┘
```

### Streaming Flow

```
LLM Stream
    │
    ▼
┌────────────────┐
│  Token Batch   │ (chunk received)
└────────┬───────┘
         │
         ▼
┌────────────────────────┐
│  Accumulate Tokens     │
└────────┬───────────────┘
         │
         ▼
┌────────────────────────┐
│  Incremental           │
│  Validation            │
│  (if applicable)       │
└────────┬───────────────┘
         │
         ├─ Valid ──► Yield to User
         │
         └─ Invalid ──► Buffer/Discard
```

---

## Module Specifications

### Module: guardrails/

**Purpose**: Root package containing all components

**Key Submodules**:

| Module | Lines | Purpose |
|--------|-------|---------|
| `guard.py` | 1357 | Main Guard class |
| `async_guard.py` | 548 | Async Guard implementation |
| `validator_base.py` | 621 | Validator base class |
| `llm_providers.py` | 909 | LLM provider wrappers |
| `actions/` | 15KB | OnFail action handlers |
| `classes/` | 124KB | Data classes (Call, Iteration, etc.) |
| `cli/` | 68KB | CLI commands |
| `hub/` | ~40KB | Hub integration |
| `run/` | 66KB | Runner implementations |
| `schema/` | 69KB | Schema management |
| `telemetry/` | 60KB | OpenTelemetry integration |
| `validator_service/` | 47KB | Validator execution |
| `utils/` | 96KB | Utility functions |

### Module: CLI (`guardrails/cli/`)

**Purpose**: Command-line interface for Guardrails

**Commands**:
```bash
guardrails configure        # Setup configuration
guardrails hub install      # Install validators
guardrails hub list         # List installed validators
guardrails hub search       # Search Hub
guardrails hub uninstall    # Remove validators
guardrails create           # Create guard config
guardrails start            # Start server
guardrails validate         # Validate data
guardrails watch            # Watch mode for development
```

**Implementation**:
- Framework: Typer (click-based)
- Rich terminal UI
- Configuration persistence in `~/.guardrailsrc`

### Module: Hub (`guardrails/hub/`)

**Purpose**: Integration with Guardrails Hub validator marketplace

**Key Functions**:
```python
def install(package_uri: str, **kwargs):
    """
    Install validator from Hub

    Args:
        package_uri: hub://namespace/validator_name
        upgrade: Force upgrade if exists
        quiet: Suppress output
    """

def get_installed_validators() -> List[Dict]:
    """List all installed validators"""

def uninstall(package_name: str):
    """Remove validator"""
```

**Package Structure**:
- Validators installed in site-packages
- Auto-import via `guardrails.hub` namespace
- Dependency management via pip

### Module: Integrations (`guardrails/integrations/`)

**Purpose**: Third-party framework integrations

**LangChain Integration**:
```python
from guardrails.integrations.langchain import GuardrailsRunnable

runnable = GuardrailsRunnable(guard=guard)
# Implements Runnable protocol
```

**LlamaIndex Integration**:
```python
from guardrails.integrations.llama_index import GuardrailsChatEngine

engine = GuardrailsChatEngine(llm=llm, guard=guard)
```

**Databricks/MLflow Integration**:
```python
from guardrails.integrations.databricks import log_guard_metrics

with mlflow.start_run():
    result = guard(...)
    log_guard_metrics(result)
```

---

## Dependencies

### Core Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| `pydantic` | >=2.0.0, <3.0 | Data validation, schema definition |
| `openai` | >=1.30.1, <2.0.0 | OpenAI API client |
| `litellm` | >=1.37.14, <2.0.0 | Multi-provider LLM support |
| `langchain-core` | >=0.1, <0.4 | LangChain integration |
| `lxml` | >=4.9.3, <7.0.0 | XML parsing (RAIL) |
| `tiktoken` | >=0.5.1, <1.0.0 | Token counting |
| `typer` | >=0.9.0, <0.20 | CLI framework |
| `rich` | >=13.6.0, <15.0.0 | Terminal UI |
| `requests` | >=2.31.0, <3.0.0 | HTTP client |
| `tenacity` | >=8.1.0, <10.0.0 | Retry logic |
| `opentelemetry-sdk` | >=1.24.0 | Telemetry |
| `guardrails-api-client` | >=0.4.0, <0.5.0 | API client for server mode |

### Optional Dependencies

**SQL** (`pip install "guardrails-ai[sql]"`):
- `sqlvalidator>=0.0.20`
- `sqlalchemy>=2.0.9`
- `sqlglot>=19.0.3`

**Vector DB** (`pip install "guardrails-ai[vectordb]"`):
- `faiss-cpu>=1.7.4`
- `numpy>=1.25`

**Anthropic** (`pip install "guardrails-ai[anthropic]"`):
- `anthropic>=0.7.2`

**HuggingFace** (`pip install "guardrails-ai[huggingface]"`):
- `transformers>=4.38.0`
- `torch>=2.1.1`
- `guardrails-jsonformer>=0.13.1`

**API/Server** (`pip install "guardrails-ai[api]"`):
- `guardrails-api>=0.1.0a1`
- `boto3>1`

**Databricks** (`pip install "guardrails-ai[databricks]"`):
- `mlflow>=2.0.1`

**LlamaIndex** (`pip install "guardrails-ai[llama]"`):
- `llama-index>=0.11.0`

---

## API Reference

### Guard API

```python
class Guard(Generic[OT]):
    def __init__(
        self,
        id: Optional[str] = None,
        name: Optional[str] = None,
        description: Optional[str] = None,
        validators: List[Validator] = [],
        output_schema: Optional[Schema] = None,
        num_reasks: int = 0,
        tracer: Optional[Tracer] = None,
    ):
        """Initialize Guard"""

    @classmethod
    def for_pydantic(
        cls,
        output_class: Type[BaseModel],
        prompt: Optional[str] = None,
        instructions: Optional[str] = None,
        **kwargs
    ) -> "Guard[Type[BaseModel]]":
        """Create Guard from Pydantic model"""

    def use(
        self,
        validator: Union[Type[Validator], Validator],
        *args,
        on: Optional[str] = None,
        **kwargs
    ) -> "Guard":
        """Add validator to guard"""

    def use_many(
        self,
        *validators: Union[Validator, UseManyValidatorTuple]
    ) -> "Guard":
        """Add multiple validators"""

    def validate(
        self,
        value: Any,
        metadata: Optional[Dict] = None,
        **kwargs
    ) -> ValidationOutcome[OT]:
        """Validate value without LLM call"""

    def __call__(
        self,
        llm_api: Optional[Callable] = None,
        prompt: Optional[str] = None,
        instructions: Optional[str] = None,
        msg_history: Optional[List] = None,
        metadata: Optional[Dict] = None,
        full_schema_reask: bool = False,
        num_reasks: Optional[int] = None,
        stream: bool = False,
        **kwargs
    ) -> Union[ValidationOutcome[OT], Iterator[ValidationOutcome[OT]]]:
        """Execute guard with LLM call"""

    def parse(
        self,
        llm_output: str,
        metadata: Optional[Dict] = None,
        **kwargs
    ) -> ValidationOutcome[OT]:
        """Parse existing LLM output"""

    # Server mode
    def to_dict(self) -> Dict:
        """Serialize guard for server"""

    @classmethod
    def from_dict(cls, guard_dict: Dict) -> "Guard":
        """Deserialize guard from server"""
```

### Validator API

```python
class Validator(ABC):
    def __init__(
        self,
        on_fail: Optional[Union[Callable, str]] = None,
        **kwargs
    ):
        """Initialize validator"""

    @abstractmethod
    def validate(
        self,
        value: Any,
        metadata: Dict
    ) -> Dict:
        """
        Core validation logic

        Returns:
            {
                "outcome": "pass" | "fail",
                "error_message": Optional[str],
                "fix_value": Optional[Any]
            }
        """

    def to_dict(self) -> Dict:
        """Serialize validator"""

    @classmethod
    def from_dict(cls, validator_dict: Dict) -> "Validator":
        """Deserialize validator"""

@register_validator(name="...", data_type="...")
def my_validator_decorator(cls: Type[Validator]) -> Type[Validator]:
    """Register custom validator"""
```

### ValidationOutcome API

```python
@dataclass
class ValidationOutcome(Generic[OT]):
    """Result of guard execution"""

    # Core results
    raw_llm_output: Optional[str]           # Original LLM response
    validated_output: Optional[OT]          # Validated/corrected output
    validation_passed: bool                 # Success indicator

    # Error information
    error: Optional[str]                    # Error message if failed
    error_spans: List[ErrorSpan]           # Specific error locations

    # History
    call_id: str                           # Call identifier
    reask_history: List[ReAsk]             # History of reasks

    # Metadata
    validation_summary: ValidationSummary   # Summary of validations
    tokens_consumed: Optional[int]          # Token usage
    prompt_tokens_consumed: Optional[int]   # Prompt tokens
    completion_tokens_consumed: Optional[int]  # Completion tokens
```

---

## Configuration & Settings

### Settings Class

**Location**: `guardrails/settings.py`

```python
class Settings:
    """Global Guardrails settings (singleton)"""

    # Server mode
    use_server: bool = False
    guardrails_server: str = "http://localhost:8000"

    # Telemetry
    enable_metrics: bool = True
    enable_telemetry: bool = True
    hub_telemetry_endpoint: str = "..."

    # Tracing
    otel_endpoint: Optional[str] = None
    use_otel: bool = False

    # Hub
    hub_token: Optional[str] = None

    # Performance
    max_workers: int = 10
    request_timeout: int = 30

    # Caching
    use_cache: bool = False
    cache_ttl: int = 3600

# Global instance
settings = Settings()
```

### Configuration File

**Location**: `~/.guardrailsrc`

```ini
[guardrails]
enable_metrics = true
enable_telemetry = true
use_server = false

[hub]
token = your_hub_token_here

[otel]
endpoint = http://localhost:4317
enabled = false
```

---

## Extension Points

### 1. Custom Validators

```python
from guardrails import Validator, register_validator

@register_validator("my_validator", "string")
class MyValidator(Validator):
    def validate(self, value, metadata):
        # Your logic
        return {"outcome": "pass"}
```

### 2. Custom OnFail Handlers

```python
def custom_handler(value, error, **kwargs):
    # Custom failure handling
    return corrected_value

guard = Guard().use(Validator, on_fail=custom_handler)
```

### 3. Custom LLM Providers

```python
from guardrails import PromptCallableBase

class MyLLMWrapper(PromptCallableBase):
    def __call__(self, *args, **kwargs):
        # Call your LLM
        return {
            "output": "...",
            "raw_output": "...",
        }

guard(llm_api=MyLLMWrapper())
```

### 4. Custom Formatters

```python
from guardrails.formatters import BaseFormatter

class MyFormatter(BaseFormatter):
    def format(self, schema: Dict) -> str:
        # Custom schema formatting
        return formatted_string
```

### 5. Custom Tracers

```python
from guardrails.stores.context import Tracer

class MyTracer(Tracer):
    def start_span(self, name, **attrs):
        # Custom tracing logic
        pass
```

---

## Performance Characteristics

### Validation Latency

| Component | Typical Latency | Notes |
|-----------|----------------|-------|
| Schema Parsing | <10ms | Cached after first use |
| Input Validation | 1-50ms | Depends on validator complexity |
| LLM Call | 500ms-10s | Varies by model and length |
| Output Validation | 1-100ms | ML validators are slower |
| Total (no LLM) | 1-150ms | Pure validation |
| Total (with LLM) | 500ms-10s | Dominated by LLM latency |

### Memory Usage

| Component | Memory | Notes |
|-----------|--------|-------|
| Guard Instance | ~1-10KB | Minimal overhead |
| Call History | ~10-100KB/call | Configurable retention |
| Schema Cache | ~100KB-1MB | Per unique schema |
| ML Validators | 100MB-1GB | If loaded locally |

### Scalability

- **Async Support**: Full async/await for concurrent requests
- **Streaming**: Token-level streaming support
- **Remote Inference**: Offload ML validators
- **Stateless**: Guards are stateless (except history)
- **Horizontal Scaling**: Server mode with load balancing

---

## Security Considerations

### 1. Input Validation
- Sanitize user inputs before LLM calls
- Use `PIIDetection` validator to prevent data leaks
- Implement rate limiting in production

### 2. Prompt Injection
- Guard against prompt injection attacks
- Use dedicated validators for prompt safety
- Validate all user-provided content

### 3. API Key Management
- Store keys in environment variables
- Use secrets management (AWS Secrets Manager, etc.)
- Never commit keys to version control

### 4. Validator Security
- Review third-party validators before use
- Validators run in same process (isolation recommended)
- Remote inference for untrusted validators

### 5. Telemetry Privacy
- Telemetry can be disabled via settings
- PII filtering for telemetry data
- Self-hosted tracing backends recommended

---

## Appendix

### A. RAIL Schema Format

RAIL (Reliable AI Markup Language) is an XML-based format for defining output schemas:

```xml
<rail version="0.1">
  <output>
    <object name="person">
      <string name="name" description="Person's full name"/>
      <integer name="age" description="Age in years" min="0" max="150"/>
      <string name="email" description="Email address" format="email"/>
    </object>
  </output>
  <prompt>
    Generate a person's information...
  </prompt>
</rail>
```

### B. Validator Hub Categories

1. **Text Quality**: Toxic language, profanity, reading level
2. **Security**: PII detection, secrets detection, prompt injection
3. **Business Logic**: Competitor mentions, banned topics, brand guidelines
4. **Format**: Regex, JSON validation, length constraints
5. **Factuality**: Citation checking, hallucination detection, fact verification
6. **Code**: SQL injection, code quality, syntax validation
7. **Compliance**: GDPR, HIPAA, industry-specific regulations

### C. Version History

- **v0.6.7** (Current): Latest stable release
- **v0.6.x**: Pydantic v2 support, improved streaming
- **v0.5.x**: Async support, LiteLLM integration
- **v0.4.x**: Guardrails Hub launch
- **v0.3.x**: OpenTelemetry integration
- **v0.2.x**: Server mode
- **v0.1.x**: Initial release

---

## Conclusion

Guardrails AI provides a comprehensive, production-ready framework for building reliable LLM applications. Its modular architecture, extensive LLM support, and powerful validation system make it suitable for a wide range of use cases from simple validation to complex multi-stage pipelines.

**Key Strengths**:
- Flexible validator composition
- Multi-LLM provider support
- Strong observability features
- Active development and community
- Extensive pre-built validators

**Ideal For**:
- Production LLM applications
- Structured data extraction
- Safety-critical AI systems
- Multi-stage validation pipelines
- LLM monitoring and governance
