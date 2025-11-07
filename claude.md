# Guardrails AI - Comprehensive Guide for Claude

## Table of Contents
1. [Overview](#overview)
2. [Core Concepts](#core-concepts)
3. [Installation & Setup](#installation--setup)
4. [Quick Start](#quick-start)
5. [Core Components](#core-components)
6. [Usage Patterns](#usage-patterns)
7. [Advanced Features](#advanced-features)
8. [Integration Examples](#integration-examples)
9. [Best Practices](#best-practices)
10. [Troubleshooting](#troubleshooting)

---

## Overview

**Guardrails AI** (v0.6.7) is a Python framework for building reliable AI applications by adding validation, safety, and structure to LLM interactions.

### Purpose
Guardrails serves two primary functions:
1. **Risk Mitigation**: Run Input/Output Guards that detect, quantify, and mitigate specific types of risks in LLM applications
2. **Structured Data Generation**: Generate validated, structured data from LLMs using Pydantic models or JSON schemas

### Key Benefits
- **Safety**: Prevent toxic language, PII leaks, competitor mentions, hallucinations
- **Reliability**: Ensure LLM outputs match expected schemas and constraints
- **Flexibility**: Support for 100+ LLM providers via LiteLLM
- **Composability**: Combine multiple validators into comprehensive guards
- **Observability**: Built-in telemetry, tracing, and history tracking

---

## Core Concepts

### 1. Guards
A **Guard** is the central orchestration object that wraps LLM interactions and applies validation logic.

```python
from guardrails import Guard

# Basic guard
guard = Guard()

# Guard with validators
guard = Guard().use(ValidatorClass, param1=value1)

# Guard for structured output
guard = Guard.for_pydantic(output_class=MyModel)
```

### 2. Validators
**Validators** are reusable components that check inputs or outputs against specific criteria.

Types:
- **Pre-built**: Available from Guardrails Hub (hub://guardrails/validator_name)
- **Custom**: Create your own by extending `Validator` base class

Categories:
- Text quality (toxic language, profanity)
- Security (PII detection, prompt injection)
- Business rules (competitor mentions, banned topics)
- Format validation (regex, length, structure)
- Factuality (citation checking, hallucination detection)

### 3. OnFailAction
Defines behavior when validation fails:

| Action | Behavior | Use Case |
|--------|----------|----------|
| `EXCEPTION` | Raise exception | Strict validation required |
| `REASK` | Retry LLM with corrective prompt | Recoverable failures |
| `FILTER` | Remove invalid portions | Partial results acceptable |
| `REFRAIN` | Return None | Prefer no response to invalid |
| `FIX` | Auto-correct with validator | Known correction patterns |
| `CUSTOM` | User-defined handler | Complex failure logic |

### 4. Validation Outcome
Result object containing:
- `validated_output`: The validated/corrected output
- `raw_llm_output`: Original LLM response
- `validation_passed`: Boolean success indicator
- `error`: Error message if failed
- `reask_history`: History of reask attempts

---

## Installation & Setup

### Basic Installation
```bash
pip install guardrails-ai
```

### Optional Extras
```bash
# SQL validation support
pip install "guardrails-ai[sql]"

# Vector database support
pip install "guardrails-ai[vectordb]"

# Anthropic integration
pip install "guardrails-ai[anthropic]"

# HuggingFace models
pip install "guardrails-ai[huggingface]"

# Server mode
pip install "guardrails-ai[api]"

# Databricks/MLflow
pip install "guardrails-ai[databricks]"

# LlamaIndex integration
pip install "guardrails-ai[llama]"

# All features
pip install "guardrails-ai[dev,sql,vectordb,anthropic,huggingface,api,databricks,llama]"
```

### Configuration
```bash
# Configure Guardrails (one-time setup)
guardrails configure

# This creates ~/.guardrailsrc with settings like:
# - API keys
# - Hub token
# - Telemetry preferences
```

### Installing Validators from Hub
```bash
# Search for validators
guardrails hub search toxic

# Install a validator
guardrails hub install hub://guardrails/toxic_language

# Install multiple validators
guardrails hub install hub://guardrails/regex_match hub://guardrails/competitor_check

# List installed validators
guardrails hub list
```

---

## Quick Start

### Example 1: Basic Validation
```python
from guardrails import Guard, OnFailAction
from guardrails.hub import RegexMatch

# Create guard with regex validator
guard = Guard().use(
    RegexMatch,
    regex=r"\(?\d{3}\)?-? *\d{3}-? *-?\d{4}",
    on_fail=OnFailAction.EXCEPTION
)

# Validate input
try:
    result = guard.validate("123-456-7890")  # Passes
    print(f"Valid: {result.validated_output}")
except Exception as e:
    print(f"Invalid: {e}")

# This will fail
guard.validate("1234-789-0000")  # Raises exception
```

### Example 2: Multiple Validators
```python
from guardrails import Guard, OnFailAction
from guardrails.hub import CompetitorCheck, ToxicLanguage

guard = Guard().use_many(
    CompetitorCheck(
        competitors=["Apple", "Microsoft", "Google"],
        on_fail=OnFailAction.FILTER
    ),
    ToxicLanguage(
        threshold=0.5,
        validation_method="sentence",
        on_fail=OnFailAction.EXCEPTION
    )
)

text = """
Our product is better than alternatives.
It provides great value for customers.
"""

result = guard.validate(text)
print(result.validated_output)
```

### Example 3: Structured Output Generation
```python
from pydantic import BaseModel, Field
from guardrails import Guard
import openai

# Define output structure
class Pet(BaseModel):
    pet_type: str = Field(description="Species of pet")
    name: str = Field(description="A unique pet name")
    age: int = Field(description="Age in years", gt=0, lt=30)

# Create guard
prompt = "What kind of pet should I get and what should I name it?"
guard = Guard.for_pydantic(output_class=Pet, prompt=prompt)

# Call LLM with validation
result = guard(
    llm_api=openai.chat.completions.create,
    model="gpt-4",
    max_tokens=500
)

print(result.validated_output)
# Output: Pet(pet_type='dog', name='Buddy', age=3)
```

### Example 4: Input and Output Guards
```python
from guardrails import Guard
from guardrails.hub import ToxicLanguage, PIIDetection

# Guard for user input
input_guard = Guard().use_many(
    ToxicLanguage(threshold=0.3, on_fail=OnFailAction.EXCEPTION),
    PIIDetection(on_fail=OnFailAction.FILTER)
)

# Guard for LLM output
output_guard = Guard().use(
    ToxicLanguage(threshold=0.5, on_fail=OnFailAction.REASK)
)

# Validate user input
user_input = "Tell me about privacy policies"
validated_input = input_guard.validate(user_input)

# Call LLM with output validation
response = output_guard(
    llm_api=openai.chat.completions.create,
    model="gpt-4",
    messages=[{"role": "user", "content": validated_input.validated_output}]
)
```

---

## Core Components

### Guard Class

#### Factory Methods
```python
# Basic guard
guard = Guard()

# From Pydantic model
guard = Guard.for_pydantic(output_class=MyModel, prompt="...")

# From RAIL file (XML schema)
guard = Guard.for_rail(rail_file="path/to/spec.rail")

# From RAIL string
rail_spec = """<rail version="0.1">...</rail>"""
guard = Guard.for_rail_string(rail_spec)

# For string validation only
guard = Guard.for_string(
    validators=[validator1, validator2],
    description="What to validate"
)
```

#### Key Methods
```python
# Add validators
guard.use(ValidatorClass, param1=value1)
guard.use_many(validator1, validator2)

# Validate only (no LLM call)
outcome = guard.validate(output_value)

# Call LLM with validation
outcome = guard(
    llm_api=openai.chat.completions.create,
    model="gpt-4",
    messages=[...],
    max_tokens=500
)

# Parse existing output against schema
outcome = guard.parse(llm_output_string)

# Streaming
for chunk in guard(
    llm_api=openai.chat.completions.create,
    model="gpt-4",
    messages=[...],
    stream=True
):
    print(chunk)
```

#### Configuration Options
```python
guard = Guard(
    name="my-guard",                    # Guard identifier
    description="Guard description",     # Documentation
    num_reasks=2,                       # Max reask attempts
    tracer=my_tracer,                   # Custom tracer
    output_schema=schema,               # Expected output schema
)
```

### AsyncGuard Class

Identical API to `Guard` but with async/await support:

```python
from guardrails import AsyncGuard
import asyncio

async def main():
    guard = AsyncGuard().use(ValidatorClass)

    # Async validation
    result = await guard.validate(data)

    # Async LLM call
    result = await guard(
        llm_api=openai.chat.completions.create,
        model="gpt-4",
        messages=[...]
    )

    # Async streaming
    async for chunk in guard(
        llm_api=openai.chat.completions.create,
        model="gpt-4",
        messages=[...],
        stream=True
    ):
        print(chunk)

asyncio.run(main())
```

### Validator Base Class

Create custom validators by extending `Validator`:

```python
from guardrails import Validator, register_validator
from typing import Any, Dict

@register_validator(name="my_validator", data_type="string")
class MyValidator(Validator):
    """Description of what this validator does."""

    def __init__(
        self,
        param1: str,
        on_fail: str = "exception",
        **kwargs
    ):
        super().__init__(on_fail=on_fail, **kwargs)
        self.param1 = param1

    def validate(self, value: Any, metadata: Dict = {}) -> Dict:
        """
        Validate the value.

        Returns:
            Dict with 'outcome' key:
            - 'pass': validation succeeded
            - 'fail': validation failed
            - 'exception': exception occurred

            If failed, include 'error_message' key.
            If fix action, include 'fix_value' key.
        """
        if self._is_valid(value):
            return {"outcome": "pass"}
        else:
            return {
                "outcome": "fail",
                "error_message": f"Value failed validation: {value}"
            }

    def _is_valid(self, value: Any) -> bool:
        # Your validation logic
        return True
```

---

## Usage Patterns

### Pattern 1: Validation-Only (No LLM)
```python
guard = Guard().use(ValidatorClass, param=value)

# Validate existing data
result = guard.validate(my_data)

if result.validation_passed:
    print(f"Valid: {result.validated_output}")
else:
    print(f"Invalid: {result.error}")
```

### Pattern 2: LLM with Validation
```python
guard = Guard().use(ValidatorClass, on_fail=OnFailAction.REASK)

# LLM call with automatic validation and reasks
result = guard(
    llm_api=openai.chat.completions.create,
    model="gpt-4",
    messages=[{"role": "user", "content": "..."}],
    max_tokens=500,
    temperature=0.7
)
```

### Pattern 3: Structured Output with Validation
```python
from pydantic import BaseModel, Field

class Output(BaseModel):
    name: str = Field(..., min_length=3)
    email: str
    age: int = Field(..., gt=0, lt=150)

guard = Guard.for_pydantic(output_class=Output)

# Add custom validators on top of Pydantic validation
guard.use(EmailValidator, on_fail=OnFailAction.FILTER)

result = guard(
    llm_api=openai.chat.completions.create,
    model="gpt-4",
    messages=[{"role": "user", "content": "Generate a user profile"}]
)

# result.validated_output is an Output instance
print(result.validated_output.email)
```

### Pattern 4: Streaming with Validation
```python
guard = Guard().use(ValidatorClass)

for fragment in guard(
    llm_api=openai.chat.completions.create,
    model="gpt-4",
    messages=[...],
    stream=True
):
    # fragment is validated in real-time
    print(fragment, end="", flush=True)
```

### Pattern 5: Input + Output Guards
```python
# Separate guards for input and output
input_guard = Guard().use(InputValidator)
output_guard = Guard.for_pydantic(Output).use(OutputValidator)

# Validate input
validated_input = input_guard.validate(user_input)

# Call LLM with validated input and output validation
result = output_guard(
    llm_api=openai.chat.completions.create,
    model="gpt-4",
    messages=[{"role": "user", "content": validated_input.validated_output}]
)
```

### Pattern 6: Guard Reuse Across LLMs
```python
# Define guard once
guard = Guard().use_many(
    Validator1(param=value),
    Validator2(param=value)
)

# Use with OpenAI
result1 = guard(
    llm_api=openai.chat.completions.create,
    model="gpt-4",
    messages=[...]
)

# Use with Anthropic
import anthropic
result2 = guard(
    llm_api=anthropic.Anthropic().messages.create,
    model="claude-3-opus-20240229",
    messages=[...]
)

# Use with LiteLLM (any provider)
from litellm import completion
result3 = guard(
    llm_api=completion,
    model="bedrock/anthropic.claude-v2",
    messages=[...]
)
```

---

## Advanced Features

### 1. Custom OnFail Handlers
```python
from guardrails.types import OnFailAction

def custom_handler(value, error, **kwargs):
    # Custom logic
    corrected_value = fix_value(value, error)
    return corrected_value

guard = Guard().use(
    ValidatorClass,
    on_fail=custom_handler
)
```

### 2. Validator Chaining
```python
# Validators run sequentially
guard = Guard().use_many(
    ValidatorA(on_fail=OnFailAction.FIX),      # Fix issues
    ValidatorB(on_fail=OnFailAction.FILTER),   # Filter invalid
    ValidatorC(on_fail=OnFailAction.EXCEPTION) # Final check
)
```

### 3. Conditional Validation
```python
from guardrails import Guard

class ConditionalValidator(Validator):
    def validate(self, value, metadata={}):
        # Access metadata for conditional logic
        if metadata.get("user_type") == "admin":
            return {"outcome": "pass"}

        # Regular validation for non-admins
        return self._validate_regular(value)

guard = Guard().use(ConditionalValidator)

# Pass metadata
result = guard.validate(
    value=data,
    metadata={"user_type": "admin"}
)
```

### 4. Remote Validation
```python
# Offload ML-heavy validators to remote inference
from guardrails.hub import ToxicLanguage

guard = Guard().use(
    ToxicLanguage(
        use_remote=True,           # Use remote inference
        remote_endpoint="https://...",
        threshold=0.5
    )
)
```

### 5. Telemetry & Tracing
```python
from guardrails import Guard
from guardrails.telemetry import trace_guard
from opentelemetry import trace

# Enable tracing
tracer = trace.get_tracer(__name__)

guard = Guard(tracer=tracer).use(ValidatorClass)

# Automatic span creation
with trace_guard("my-guard-execution"):
    result = guard(
        llm_api=openai.chat.completions.create,
        messages=[...]
    )

# View traces in your observability platform
# (Jaeger, Zipkin, DataDog, etc.)
```

### 6. Guard Configuration Files
```python
# config.py
from guardrails import Guard
from guardrails.hub import ValidatorA, ValidatorB

config = {
    "guards": [
        {
            "name": "guard1",
            "validators": [
                {"type": ValidatorA, "params": {"threshold": 0.5}},
                {"type": ValidatorB, "params": {"max_length": 100}}
            ]
        }
    ]
}
```

### 7. Server Mode
```bash
# Start Guardrails server
guardrails start --config=./config.py --port=8000

# Or with Docker
docker run -p 8000:8000 \
  -v $(pwd)/config.py:/app/config.py \
  guardrails/guardrails:latest \
  guardrails start --config=/app/config.py
```

Access via API:
```python
import guardrails as gr

# Configure client to use server
gr.settings.use_server = True
gr.settings.guardrails_server = "http://localhost:8000"

# Use guards normally - requests go to server
guard = gr.Guard(name='guard1')
result = guard.validate(data)
```

Or use OpenAI-compatible endpoint:
```python
import openai

# Point OpenAI SDK to Guardrails server
openai.base_url = "http://localhost:8000/guards/guard1/openai/v1/"

response = openai.chat.completions.create(
    model="gpt-4",
    messages=[{"role": "user", "content": "Hello"}]
)
# Response is automatically validated by guard1
```

---

## Integration Examples

### LangChain Integration
```python
from guardrails.integrations.langchain import GuardrailsRunnable
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate

# Create guard
guard = Guard().use(ValidatorClass)

# Wrap as LangChain Runnable
guardrails_runnable = GuardrailsRunnable(guard=guard)

# Use in LangChain chains
prompt = ChatPromptTemplate.from_template("Tell me about {topic}")
llm = ChatOpenAI(model="gpt-4")

chain = prompt | llm | guardrails_runnable

result = chain.invoke({"topic": "AI safety"})
```

### LlamaIndex Integration
```python
from guardrails.integrations.llama_index import GuardrailsChatEngine
from llama_index.llms import OpenAI

# Create guard
guard = Guard().use(ValidatorClass)

# Create LlamaIndex chat engine with guardrails
llm = OpenAI(model="gpt-4")
chat_engine = GuardrailsChatEngine(
    llm=llm,
    guard=guard
)

# Chat with validation
response = chat_engine.chat("What is AI?")
```

### Databricks / MLflow Integration
```python
from guardrails.integrations.databricks import log_guard_metrics
import mlflow

# Track guard execution in MLflow
with mlflow.start_run():
    result = guard(
        llm_api=openai.chat.completions.create,
        messages=[...]
    )

    # Log metrics
    log_guard_metrics(result)
```

### FastAPI Integration
```python
from fastapi import FastAPI
from guardrails import Guard

app = FastAPI()
guard = Guard().use(ValidatorClass)

@app.post("/validate")
async def validate(data: str):
    result = guard.validate(data)
    return {
        "valid": result.validation_passed,
        "output": result.validated_output,
        "error": result.error
    }
```

---

## Best Practices

### 1. Guard Design
- **Use specific validators**: Choose validators that match your exact requirements
- **Order matters**: Place corrective validators (FIX) before strict validators (EXCEPTION)
- **Reask limits**: Set `num_reasks` to prevent infinite loops (default: 0)
- **Fail fast**: Use EXCEPTION for critical validations, FILTER for optional ones

### 2. Performance Optimization
- **Remote inference**: Use `use_remote=True` for ML-heavy validators
- **Async for concurrency**: Use `AsyncGuard` when handling multiple requests
- **Streaming**: Enable streaming for long-form content to reduce latency
- **Caching**: Validators support result caching for repeated validations

### 3. Error Handling
```python
from guardrails.errors import ValidationError

try:
    result = guard.validate(data)
except ValidationError as e:
    # Handle validation failure
    print(f"Validation failed: {e}")
    print(f"Failed validators: {e.validators}")
    print(f"Original value: {e.value}")
```

### 4. Testing Guards
```python
import pytest

def test_guard_validation():
    guard = Guard().use(ValidatorClass, param=value)

    # Test valid input
    result = guard.validate("valid data")
    assert result.validation_passed

    # Test invalid input
    result = guard.validate("invalid data")
    assert not result.validation_passed
    assert "error message" in result.error
```

### 5. Monitoring & Observability
```python
# Enable telemetry
from guardrails.settings import settings
settings.enable_metrics = True
settings.enable_telemetry = True

# Access execution history
result = guard(llm_api=..., messages=[...])

# Inspect call history
for call in guard.history.calls:
    print(f"Iterations: {len(call.iterations)}")
    for iteration in call.iterations:
        print(f"  Input: {iteration.input}")
        print(f"  Output: {iteration.output}")
        print(f"  Validation: {iteration.validation_result}")
```

### 6. Prompt Engineering with Guards
```python
from guardrails import Prompt, Instructions

# Use Guardrails prompt templates
instructions = Instructions("You are a helpful assistant...")
prompt = Prompt(
    """
    Generate a response about {topic}.

    {gr.complete_json_suffix_v2}
    """
)

guard = Guard.for_pydantic(
    output_class=Output,
    instructions=instructions,
    prompt=prompt
)
```

---

## Troubleshooting

### Common Issues

#### Issue: Validator not found
```python
# Error: ModuleNotFoundError: No module named 'guardrails.hub.validator_name'

# Solution: Install the validator
# bash
guardrails hub install hub://guardrails/validator_name
```

#### Issue: Reask loop
```python
# Guard keeps reask indefinitely

# Solution: Set max reasks
guard = Guard(num_reasks=2).use(
    ValidatorClass,
    on_fail=OnFailAction.REASK
)
```

#### Issue: Schema validation fails
```python
# Pydantic validation errors

# Solution: Add error handling and use FIX action
from guardrails.hub import ValidJson

guard = Guard.for_pydantic(Output).use(
    ValidJson(on_fail=OnFailAction.FIX)
)
```

#### Issue: Performance degradation
```python
# Validators running slowly

# Solution: Use remote inference
guard = Guard().use(
    SlowValidator(use_remote=True)
)

# Or use async
async_guard = AsyncGuard().use_many(
    Validator1(),
    Validator2(),
    Validator3()
)
```

#### Issue: Import errors
```python
# Error: Cannot import LLM provider

# Solution: Install optional dependencies
# bash
pip install "guardrails-ai[anthropic]"  # For Anthropic
pip install "guardrails-ai[huggingface]"  # For HF
```

### Debug Mode
```python
# Enable debug logging
import logging

logging.basicConfig(level=logging.DEBUG)
logger = logging.getLogger("guardrails")
logger.setLevel(logging.DEBUG)

# Run guard with detailed logs
result = guard.validate(data)
```

### Getting Help
- **Documentation**: https://www.guardrailsai.com/docs
- **Discord**: https://discord.gg/gw4cR9QvYE
- **GitHub Issues**: https://github.com/guardrails-ai/guardrails/issues
- **Hub**: https://hub.guardrailsai.com
- **Examples**: https://github.com/guardrails-ai/guardrails/tree/main/docs/examples

---

## Summary

Guardrails AI provides a comprehensive framework for building reliable LLM applications. Key takeaways:

1. **Guards** wrap LLM calls and apply validation logic
2. **Validators** check inputs/outputs against criteria (100+ available on Hub)
3. **OnFailAction** defines behavior when validation fails
4. **Structured output** via Pydantic models ensures type safety
5. **Integrations** with LangChain, LlamaIndex, and major LLM providers
6. **Server mode** enables deployment as a standalone service
7. **Async support** for high-concurrency applications
8. **Observability** through OpenTelemetry and execution history

Start with simple validation guards, then expand to complex multi-validator pipelines as your needs grow.
