# Guardrails AI Claude Skill - Installation Guide

## 📦 Package Contents

This zip file contains the Guardrails AI expert skill for Claude Desktop, including:

1. **guardrails-expert.md** - The main Claude skill with expert knowledge
2. **claude.md** - Comprehensive usage guide (22KB)
3. **SPECIFICATION.md** - Technical specification (34KB)
4. **COMPARISON.md** - Comparison with alternatives (25KB)
5. **README.md** - Project overview
6. **.claude/README.md** - Skill directory documentation

**Total Size**: 34KB compressed, 107KB uncompressed

---

## 🚀 Installation Instructions

### For Claude Desktop

#### Step 1: Extract the Zip File
Extract `guardrails-claude-skill.zip` to a temporary location on your computer.

#### Step 2: Locate Claude Desktop Skills Directory

**macOS:**
```bash
~/Library/Application Support/Claude/skills/
```

**Windows:**
```
%APPDATA%\Claude\skills\
```

**Linux:**
```bash
~/.config/Claude/skills/
```

#### Step 3: Copy the Skill File

Copy the extracted `.claude/skills/guardrails-expert.md` file to your Claude Desktop skills directory:

**macOS/Linux:**
```bash
# Create the directory if it doesn't exist
mkdir -p ~/Library/Application\ Support/Claude/skills/

# Copy the skill file
cp .claude/skills/guardrails-expert.md ~/Library/Application\ Support/Claude/skills/
```

**Windows (PowerShell):**
```powershell
# Create the directory if it doesn't exist
New-Item -ItemType Directory -Force -Path "$env:APPDATA\Claude\skills"

# Copy the skill file
Copy-Item ".claude\skills\guardrails-expert.md" -Destination "$env:APPDATA\Claude\skills\"
```

#### Step 4: Copy Documentation Files (Optional but Recommended)

For the skill to reference the full documentation, copy the documentation files to a convenient location:

**Option A: Keep with skill**
```bash
# macOS/Linux
cp claude.md SPECIFICATION.md COMPARISON.md ~/Library/Application\ Support/Claude/skills/
```

**Option B: Keep in your projects folder**
```bash
# Create a Guardrails docs folder
mkdir -p ~/Documents/guardrails-docs/
cp claude.md SPECIFICATION.md COMPARISON.md README.md ~/Documents/guardrails-docs/
```

#### Step 5: Restart Claude Desktop

Close and reopen Claude Desktop to load the new skill.

---

## ✅ Verify Installation

After restarting Claude Desktop, test the skill by asking:

```
"How do I create a Guard in Guardrails AI?"
```

or

```
"Show me an example of using Guardrails with a custom validator"
```

Claude should respond with detailed Guardrails-specific knowledge and code examples.

---

## 🎯 Using the Skill

### Automatic Activation

The skill automatically activates when you ask about:
- Guardrails AI concepts
- LLM validation
- Structured output generation
- Creating custom validators
- Integrating with LangChain, LlamaIndex, etc.

### Example Questions

**Basic Usage:**
```
"How do I install and configure Guardrails AI?"
```

**Validation:**
```
"I need to prevent toxic language in my LLM outputs"
```

**Structured Output:**
```
"How do I extract structured data from text using Guardrails?"
```

**Custom Validators:**
```
"Show me how to create a custom validator"
```

**Integration:**
```
"How do I integrate Guardrails with LangChain?"
```

**Troubleshooting:**
```
"My Guardrails validation keeps failing, how do I debug it?"
```

---

## 📚 Documentation Reference

The skill references these comprehensive guides:

1. **claude.md** - Complete usage guide with examples
2. **SPECIFICATION.md** - Technical architecture and API reference
3. **COMPARISON.md** - How Guardrails compares to alternatives
4. **README.md** - Project overview from the official repo

You can keep these files anywhere accessible and reference them when needed.

---

## 🔧 Troubleshooting

### Skill Not Loading

1. **Check file location**: Ensure `guardrails-expert.md` is in the correct skills directory
2. **Check file extension**: Must be `.md` (markdown)
3. **Restart Claude**: Completely quit and reopen Claude Desktop
4. **Check permissions**: Ensure the file is readable

### Skill Not Activating

1. **Be specific**: Mention "Guardrails" or "Guardrails AI" in your question
2. **Ask directly**: "Using the Guardrails skill, show me..."
3. **Check installation**: Verify the file is in the skills directory

---

## 🔄 Updating the Skill

To update the skill with new features:

1. Download the latest version
2. Replace `guardrails-expert.md` in your skills directory
3. Restart Claude Desktop

---

## 🤝 Contributing

Found an issue or have improvements? The skill is part of the Guardrails AI repository:
- GitHub: https://github.com/guardrails-ai/guardrails
- Documentation: https://www.guardrailsai.com/docs

---

## 📄 License

This skill and documentation are licensed under Apache 2.0, same as Guardrails AI.

---

## 🆘 Support

For help with:
- **The skill itself**: Check this installation guide
- **Guardrails AI library**: Visit https://discord.gg/gw4cR9QvYE
- **Claude Desktop**: Visit Claude support

---

## 📊 What's Included

| File | Size | Description |
|------|------|-------------|
| guardrails-expert.md | 13KB | Main skill with expert knowledge |
| claude.md | 23KB | Comprehensive usage guide |
| SPECIFICATION.md | 34KB | Technical specification |
| COMPARISON.md | 25KB | Comparison with alternatives |
| README.md | 9KB | Project overview |
| .claude/README.md | 3KB | Skill directory documentation |

**Total Documentation**: 107KB of comprehensive Guardrails AI knowledge

---

**Version**: 1.0
**Created**: 2025
**Compatible With**: Claude Desktop (all platforms)
