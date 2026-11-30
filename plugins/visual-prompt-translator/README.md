# Visual Prompt Translator Plugin

A skills-only Agent Plugin that packages the Visual Prompt Translator workflow for compatible ChatGPT and Codex plugin hosts.

## Included skill

- `skills/visual-prompt-translator/SKILL.md` — converts natural-language visual briefs into professional design terminology and production-ready prompts.
- `skills/visual-prompt-translator/references/` — platform adapters and terminology reference.
- `skills/visual-prompt-translator/examples/` — conversion examples.

This plugin has no MCP server and does not connect to external services. It provides reusable instructions and reference material only.

## Package format

- `plugin.json` — portable Agent Plugins manifest.
- `.codex-plugin/plugin.json` — Codex compatibility manifest.
- `skills/` — bundled skill and references.

## ChatGPT availability

ChatGPT's Plugins directory is available across plans, but installing and using an individual plugin depends on plan, workspace, and role. Personal Skills availability is currently limited to eligible ChatGPT Business, Enterprise, Healthcare, and Edu users. Importing a GitHub marketplace into a ChatGPT workspace requires a workspace administrator.

For workspace admins, import the repository as a marketplace using:

- Source: `https://github.com/kaopue/visual-prompt-translator`
- Path: leave blank (the marketplace manifest is at the repository root)
- Branch: `main`

Then install **专业提示词生成器** from the workspace plugin directory.

## Repository

https://github.com/kaopue/visual-prompt-translator
