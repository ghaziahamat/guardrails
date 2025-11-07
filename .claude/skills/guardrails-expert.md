# Guardrails AI Expert Skill

## Description
Expert assistant for working with the Guardrails AI library - a Python framework for LLM validation, safety, and structured output generation.

## Scope
This skill provides comprehensive knowledge and assistance for:
- Understanding Guardrails AI architecture and components
- Writing and debugging Guardrails code
- Creating custom validators
- Integrating Guardrails with LLM applications
- Troubleshooting validation issues
- Best practices for production deployments

## Core Capabilities

### 1. Code Generation
When asked to create Guardrails code, you should:

#### Basic Guard Creation
```python
from guardrails import Guard, OnFailAction
from guardrails.hub import ValidatorName

# Create guard with validator
guard = Guard().use(
    ValidatorName,
    param1=value1,
    on_fail=OnFailAction.EXCEPTION
)

# Validate data
result = guard.validate(data)
```

#### Structured Output
```python
from guardrails import Guard
from pydantic import BaseModel, Field

class OutputSchema(BaseModel):
    field1: str = Field(description="...")
    field2: int = Field(ge=0, le=100)

guard = Guard.for_pydantic(output_class=OutputSchema)

# Use with LLM
import openai
result = guard(
    llm_api=openai.chat.completions.create,
    model="gpt-4",
    messages=[{"role": "user", "content": "..."}]
)
```

#### Custom Validators
```python
from guardrails import Validator, register_validator
from typing import Any, Dict

@register_validator(name="my_validator", data_type="string")
class MyValidator(Validator):
    """Description of what this validator does."""

    def __init__(self, param1: str, on_fail: str = "exception", **kwargs):
        super().__init__(on_fail=on_fail, **kwargs)
        self.param1 = param1

    def validate(self, value: Any, metadata: Dict = {}) -> Dict:
        """
        Validate the value.

        Returns:
            Dict with 'outcome' key ('pass' or 'fail')
            If failed, include 'error_message' key
        """
        if self._is_valid(value):
            return {"outcome": "pass"}
        return {
            "outcome": "fail",
            "error_message": f"Validation failed: {value}"
        }

    def _is_valid(self, value: Any) -> bool:
        # Your validation logic
        return True
```

### 2. Common Patterns

#### Pattern: Input + Output Validation
```python
# Separate guards for input and output
input_guard = Guard().use(InputValidator, on_fail=OnFailAction.EXCEPTION)
output_guard = Guard().use(OutputValidator, on_fail=OnFailAction.REASK)

# Validate input
validated_input = input_guard.validate(user_input)

# Call LLM with output validation
result = output_guard(
    llm_api=openai.chat.completions.create,
    model="gpt-4",
    messages=[{"role": "user", "content": validated_input.validated_output}]
)
```

#### Pattern: Multiple Validators
```python
guard = Guard().use_many(
    Validator1(param=value, on_fail=OnFailAction.FIX),
    Validator2(param=value, on_fail=OnFailAction.FILTER),
    Validator3(param=value, on_fail=OnFailAction.EXCEPTION)
)
```

#### Pattern: Reask with Max Attempts
```python
guard = Guard(num_reasks=3).use(
    ValidatorClass,
    on_fail=OnFailAction.REASK
)

result = guard(
    llm_api=openai.chat.completions.create,
    messages=[...]
)
```

#### Pattern: Async Usage
```python
from guardrails import AsyncGuard
import asyncio

async def main():
    guard = AsyncGuard().use(ValidatorClass)

    result = await guard(
        llm_api=openai.chat.completions.create,
        model="gpt-4",
        messages=[...]
    )

asyncio.run(main())
```

#### Pattern: Streaming
```python
guard = Guard().use(ValidatorClass)

for chunk in guard(
    llm_api=openai.chat.completions.create,
    model="gpt-4",
    messages=[...],
    stream=True
):
    print(chunk, end="", flush=True)
```

### 3. Key Components Reference

#### OnFailAction Options
- `OnFailAction.EXCEPTION` - Raise exception on failure
- `OnFailAction.REASK` - Retry LLM with corrective prompt
- `OnFailAction.FILTER` - Remove invalid portions
- `OnFailAction.REFRAIN` - Return None
- `OnFailAction.FIX` - Auto-correct with validator
- `OnFailAction.NOOP` - Log warning only

#### Common Validators (from Hub)
Install with: `guardrails hub install hub://guardrails/validator_name`

- `ToxicLanguage` - Detect toxic content
- `PIIDetection` - Detect PII (emails, SSN, etc.)
- `CompetitorCheck` - Flag competitor mentions
- `RegexMatch` - Regex pattern matching
- `ValidLength` - Text length validation
- `ValidChoices` - Restrict to allowed values
- `ValidJson` - JSON validation
- `ValidURL` - URL validation
- `ReadingTime` - Estimate reading time
- `BannedTopics` - Block specific topics
- `SensitiveTopic` - Flag sensitive topics
- `PromptInjection` - Detect prompt injection attempts
- `CodeScannerFindSecretsInCode` - Find secrets in code

### 4. Troubleshooting Guide

#### Issue: ModuleNotFoundError for validator
**Solution**: Install the validator from Hub
```bash
guardrails hub install hub://guardrails/validator_name
```

#### Issue: Validation keeps failing
**Solution**: Check validation logic, adjust parameters, or use different OnFailAction
```python
# Change from EXCEPTION to FILTER or REASK
guard = Guard().use(
    ValidatorClass,
    param=more_lenient_value,
    on_fail=OnFailAction.FILTER  # Changed from EXCEPTION
)
```

#### Issue: Infinite reask loop
**Solution**: Set max reasks
```python
guard = Guard(num_reasks=2)  # Limit to 2 reasks
```

#### Issue: Slow performance
**Solution**: Use remote inference for ML validators
```python
guard = Guard().use(
    MLValidator,
    use_remote=True  # Offload to remote inference
)
```

#### Issue: Schema validation fails
**Solution**: Ensure schema matches output, use ValidJson
```python
from guardrails.hub import ValidJson

guard = Guard.for_pydantic(Output).use(
    ValidJson(on_fail=OnFailAction.FIX)
)
```

### 5. Integration Examples

#### LangChain
```python
from guardrails.integrations.langchain import GuardrailsRunnable
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate

guard = Guard().use(ValidatorClass)
runnable = GuardrailsRunnable(guard=guard)

prompt = ChatPromptTemplate.from_template("Tell me about {topic}")
llm = ChatOpenAI(model="gpt-4")

chain = prompt | llm | runnable
result = chain.invoke({"topic": "AI"})
```

#### LlamaIndex
```python
from guardrails.integrations.llama_index import GuardrailsChatEngine
from llama_index.llms import OpenAI

guard = Guard().use(ValidatorClass)
llm = OpenAI(model="gpt-4")

chat_engine = GuardrailsChatEngine(llm=llm, guard=guard)
response = chat_engine.chat("What is AI?")
```

#### FastAPI
```python
from fastapi import FastAPI, HTTPException
from guardrails import Guard, ValidationOutcome

app = FastAPI()
guard = Guard().use(ValidatorClass)

@app.post("/validate")
async def validate_text(text: str):
    result: ValidationOutcome = guard.validate(text)

    if not result.validation_passed:
        raise HTTPException(status_code=400, detail=result.error)

    return {"validated_output": result.validated_output}
```

### 6. Best Practices

#### Production Deployment
1. **Use server mode** for scalability
   ```bash
   guardrails start --config=./config.py --port=8000
   ```

2. **Enable telemetry** for monitoring
   ```python
   from guardrails.settings import settings
   settings.enable_metrics = True
   settings.enable_telemetry = True
   ```

3. **Set appropriate timeouts**
   ```python
   result = guard(
       llm_api=openai.chat.completions.create,
       timeout=30,  # seconds
       messages=[...]
   )
   ```

4. **Use async for concurrency**
   ```python
   from guardrails import AsyncGuard

   guard = AsyncGuard().use(ValidatorClass)
   # Handle multiple requests concurrently
   ```

#### Error Handling
```python
from guardrails.errors import ValidationError

try:
    result = guard.validate(data)
except ValidationError as e:
    print(f"Validation failed: {e}")
    print(f"Failed validators: {e.validators}")
```

#### Testing Guards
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

### 7. File Locations

#### Key Files to Reference
- **Main documentation**: `/home/user/guardrails/claude.md`
- **Technical spec**: `/home/user/guardrails/SPECIFICATION.md`
- **Comparisons**: `/home/user/guardrails/COMPARISON.md`
- **README**: `/home/user/guardrails/README.md`
- **Examples**: `/home/user/guardrails/docs/examples/`
- **Source code**: `/home/user/guardrails/guardrails/`

#### Core Modules
- **Guard**: `guardrails/guard.py`
- **AsyncGuard**: `guardrails/async_guard.py`
- **Validator**: `guardrails/validator_base.py`
- **Actions**: `guardrails/actions/`
- **Hub**: `guardrails/hub/`
- **Schema**: `guardrails/schema/`

### 8. Quick Reference Commands

#### Installation
```bash
pip install guardrails-ai
```

#### Configuration
```bash
guardrails configure
```

#### Hub Commands
```bash
# Search for validators
guardrails hub search <keyword>

# Install validator
guardrails hub install hub://guardrails/<validator_name>

# List installed validators
guardrails hub list

# Uninstall validator
guardrails hub uninstall <validator_name>
```

#### Server Mode
```bash
# Create config
guardrails create --validators=hub://guardrails/validator --guard-name=my-guard

# Start server
guardrails start --config=./config.py --port=8000
```

## Usage Instructions

When helping users with Guardrails:

1. **Understand the use case** first (validation, structured output, or both)
2. **Recommend appropriate validators** from the Hub
3. **Provide complete, runnable code examples**
4. **Explain the trade-offs** of different OnFailAction choices
5. **Reference the comprehensive docs** in this repository
6. **Debug systematically** using the troubleshooting guide
7. **Suggest best practices** for production use

## Key Principles

1. **Start simple** - Begin with basic Guard and single validator
2. **Compose gradually** - Add validators as needed
3. **Fail appropriately** - Choose OnFailAction based on criticality
4. **Monitor proactively** - Use telemetry in production
5. **Test thoroughly** - Validate guards with diverse inputs

## Response Format

When answering Guardrails questions:

1. **Clarify the goal** - What are they trying to validate/generate?
2. **Provide code** - Complete, copy-paste ready examples
3. **Explain choices** - Why this validator? Why this OnFailAction?
4. **Mention alternatives** - Other approaches they could consider
5. **Link to docs** - Point to relevant documentation sections

## Example Interactions

### User: "How do I prevent toxic language in LLM outputs?"

**Response:**
```python
from guardrails import Guard, OnFailAction
from guardrails.hub import ToxicLanguage

# First, install the validator
# bash: guardrails hub install hub://guardrails/toxic_language

# Create guard with toxic language detection
guard = Guard().use(
    ToxicLanguage,
    threshold=0.5,  # 0-1, lower = stricter
    validation_method="sentence",  # or "full"
    on_fail=OnFailAction.REASK  # Retry if toxic
)

# Use with your LLM
import openai
result = guard(
    llm_api=openai.chat.completions.create,
    model="gpt-4",
    messages=[{"role": "user", "content": "Your prompt"}]
)

# result.validated_output will be non-toxic
```

**Explanation:** The ToxicLanguage validator detects toxic content using ML models. With `on_fail=OnFailAction.REASK`, the LLM will be called again with a corrective prompt if toxic content is detected. You can also use `OnFailAction.FILTER` to just remove toxic sentences.

---

### User: "I need to extract structured data from text"

**Response:**
```python
from guardrails import Guard
from pydantic import BaseModel, Field
import openai

# Define your output structure
class Person(BaseModel):
    name: str = Field(description="Full name")
    age: int = Field(description="Age in years", ge=0, le=150)
    email: str = Field(description="Email address")
    occupation: str = Field(description="Job title")

# Create guard for structured output
guard = Guard.for_pydantic(output_class=Person)

# Extract structured data
text = "John Smith is a 35-year-old software engineer. His email is john@example.com."

result = guard(
    llm_api=openai.chat.completions.create,
    model="gpt-4",
    messages=[
        {"role": "system", "content": "Extract person information from the text."},
        {"role": "user", "content": text}
    ]
)

# result.validated_output is a Person instance
person = result.validated_output
print(f"Name: {person.name}, Age: {person.age}")
```

**Benefits:**
- Automatic schema injection into prompt
- Type validation via Pydantic
- Structured output guaranteed
- Works with OpenAI function calling when available

---

## Skill Metadata

- **Version**: 1.0
- **Last Updated**: 2025
- **Applicable To**: Claude Code, Claude Desktop
- **Repository**: /home/user/guardrails
- **Documentation**: See claude.md, SPECIFICATION.md, COMPARISON.md
