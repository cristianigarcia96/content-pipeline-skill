# Content Pipeline Skill for Claude Code

A multi-agent copy generation pipeline that runs inside Claude Code. Three specialized agents work in sequence, with human feedback between each stage, to produce publication-ready content.

## How It Works

```
[Brand Guidelines from Notion]
         │
         ▼
┌─────────────────┐
│  Stage 1: Brief │  ← User provides topic OR uploads a brief
│     Agent       │  → Outputs structured content brief
└────────┬────────┘
         │ ✋ Human feedback
         ▼
┌─────────────────┐
│  Stage 2: Copy  │  ← Takes approved brief
│     Agent       │  → Outputs full draft (style-guide compliant)
└────────┬────────┘
         │ ✋ Human feedback
         ▼
┌─────────────────┐
│  Stage 3: Polish│  ← Takes draft + feedback
│     Agent       │  → Outputs publication-ready copy + compliance scorecard
└────────┬────────┘
         │ ✋ Final approval
         ▼
   [.docx export]
```

## Features

- **Two input modes:** Provide an existing content brief, or have the Brief Agent generate one from a topic
- **Style guide enforcement:** The Copy Agent checks every paragraph against the brand's style guide as it writes (not after)
- **AI pattern detection:** Built-in checks for em dashes, flabby colons, deny/affirm constructions, and 10+ other common AI writing patterns
- **SEO-aware:** Keyword targeting, competitor URL analysis, meta data recommendations, AIO/LLM optimization
- **Human-in-the-loop:** Nothing advances without user approval
- **Export:** Final copy exported as .docx with proper formatting; generation record saved locally

## Requirements

- [Claude Code](https://claude.ai/code) (CLI, desktop app, or IDE extension)
- Notion workspace with MCP integration connected
- Node.js (for .docx export)

## Quick Start

1. Build your Notion knowledge base (style guide + reference library)
2. Replace the placeholder page IDs in `SKILL.md`
3. Copy `SKILL.md` to `~/.claude/skills/content-pipeline/`
4. Run `/content-pipeline` in Claude Code

See **[CONFIG.md](CONFIG.md)** for detailed setup instructions.

## File Structure

```
content-pipeline-skill/
├── README.md          ← You are here
├── CONFIG.md          ← Setup and configuration guide
├── SKILL.md           ← The skill file (copy to ~/.claude/skills/content-pipeline/)
└── examples/
    └── style-guide-template.md  ← Starter template for the Notion style guide
```

## Customization

The skill is designed to be client-agnostic. The brand voice, tone rules, and content patterns all come from the Notion style guide, not the skill file. To use this for a different client:

1. Build a new Notion style guide for that client
2. Update the page IDs in SKILL.md
3. Done. The pipeline adapts to whatever voice the style guide defines.

See CONFIG.md for notes on adapting the AI pattern checks, brief template, and adding stages.
