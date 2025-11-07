# Claude Skills for Guardrails AI

This directory contains Claude skills that enhance Claude's ability to work with the Guardrails AI library.

## Available Skills

### guardrails-expert.md
Expert assistant for working with Guardrails AI - a Python framework for LLM validation, safety, and structured output generation.

**Capabilities:**
- Code generation for Guards and Validators
- Troubleshooting validation issues
- Integration examples (LangChain, LlamaIndex, FastAPI)
- Best practices and production deployment advice
- Custom validator creation

## Using Skills

### In Claude Code
Skills in the `.claude/skills/` directory are automatically available. Simply refer to Guardrails concepts in your conversations, and Claude will use the skill knowledge to provide accurate assistance.

### In Claude Desktop
To use these skills in Claude Desktop:

1. **Copy the skill file** to your Claude Desktop skills directory:
   - macOS: `~/Library/Application Support/Claude/skills/`
   - Windows: `%APPDATA%\Claude\skills\`
   - Linux: `~/.config/Claude/skills/`

2. **Restart Claude Desktop** to load the skill

3. **Invoke the skill** by asking questions about Guardrails AI

## Skill Activation

The skill automatically activates when you:
- Ask about Guardrails AI
- Request validation code
- Need help with structured output
- Want to create custom validators
- Need integration examples

## Documentation References

The skill references these comprehensive documentation files:
- **claude.md** - Complete usage guide for Claude
- **SPECIFICATION.md** - Technical specification
- **COMPARISON.md** - Comparison with alternatives
- **README.md** - Project overview

## Examples

### Ask for help with validators
```
"How do I create a custom validator in Guardrails?"
```

### Request integration code
```
"Show me how to integrate Guardrails with LangChain"
```

### Get troubleshooting help
```
"My Guardrails validation keeps failing, how do I debug it?"
```

### Generate structured output code
```
"I need to extract person information from text using Guardrails"
```

## Skill Updates

To update the skill with new features:
1. Edit `.claude/skills/guardrails-expert.md`
2. Add new patterns, examples, or troubleshooting tips
3. Restart Claude Desktop (if applicable)

## Contributing

To improve this skill:
1. Add new common patterns you discover
2. Include troubleshooting solutions for issues you encounter
3. Expand integration examples
4. Update version numbers and dates

## Skill Metadata

- **Created**: 2025
- **Version**: 1.0
- **Maintainer**: Guardrails AI Community
- **License**: Apache 2.0 (same as Guardrails AI)
