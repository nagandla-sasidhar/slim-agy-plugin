# SLIM — Antigravity CLI Plugin

Official SLIM plugin for [Google Antigravity CLI](https://antigravity.google).

Adds the `/slim` skill — convert Markdown, YAML, JSON, or plain text to [SLIM format](https://slimformat.org) and save 30–45% of LLM-facing tokens.

## Install

```bash
agy plugin install https://github.com/nagandla-sasidhar/slim-agy-plugin
```

After install, type `/slim` in any Antigravity session.

## What it does

- **Convert** Markdown, YAML, JSON, plain text → `.slm`
- **Validate** existing `.slm` files against the SLIM v2 spec
- **Report** token savings after every conversion

## Example

```
/slim

---
name: DataAnalyst
model: gemini-2.0-flash
instructions:
  - Always cite data sources
  - Never fabricate data points
```

Output:
```
@slim: 2.0
@name: DataAnalyst
@model: gemini-2.0-flash

::INSTRUCTIONS
Always cite data sources
Never fabricate data points
```
Saved ~40% tokens.

## Links

- Website & playground: https://slimformat.org
- Spec & source: https://github.com/nagandla-sasidhar/TAML
- Claude Code plugin: https://github.com/nagandla-sasidhar/slim-claude-plugin
- VS Code extension: search `slim-format.slim-language`
