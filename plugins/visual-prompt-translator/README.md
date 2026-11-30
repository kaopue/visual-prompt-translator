# Visual Prompt Translator Plugin

A skills-only Agent Plugin that packages the Visual Prompt Translator workflow for compatible ChatGPT and Codex plugin hosts.

## Included skill

- `skills/visual-prompt-translator/SKILL.md` — converts natural-language visual briefs into professional design terminology and production-ready prompts.
- `skills/visual-prompt-translator/references/` — platform adapters and terminology reference.
- `skills/visual-prompt-translator/examples/` — conversion examples.

This plugin has no MCP server and does not connect to external services. It provides reusable instructions and reference material only. It does not need a local executor and is not marked Desktop only.

## Package format

- `plugin.json` — portable Agent Plugins manifest.
- `.codex-plugin/plugin.json` — Codex compatibility manifest.
- `skills/` — bundled skill and references.

## Use in ChatGPT on the web

A public GitHub repository does not automatically install a plugin into ChatGPT. There are two supported distribution routes:

### 1. Publish to the universal Plugins Directory

This is the route intended for individual users who want to install the plugin from ChatGPT's public Plugins Directory.

1. Package the contents of this folder as a ZIP, with `plugin.json` at the ZIP root.
2. Open the OpenAI Platform Plugins portal: https://platform.openai.com/plugins
3. Select **Upload new or existing plugin** and upload the ZIP.
4. Complete the required developer identity verification and automated skill checks.
5. Submit the skills-only plugin for review. No MCP server, MCP test cases, or demo recording are needed for a skills-only package.
6. After approval, publish the plugin. It can then be discovered from supported ChatGPT and Codex plugin surfaces, subject to account and plan availability.

OpenAI's current submission guide: https://developers.openai.com/plugins/deploy/submission

### 2. Import the GitHub marketplace into a managed workspace

A ChatGPT Business, Enterprise, or Edu workspace administrator can import the marketplace manifest in this repository.

- Source: `https://github.com/kaopue/visual-prompt-translator`
- Path: leave blank (the marketplace manifest is at the repository root)
- Branch: `main`

In the Admin Console, open **Plugins → Add → Import marketplace**, authorize GitHub access, and import the repository. Then configure the plugin's installation policy in the workspace.

This route requires workspace administrator permissions; it is not a self-service import path for a personal Plus account.

## Personal Skills availability

OpenAI currently lists Personal Skills as generally available to eligible Business, Enterprise, Healthcare, and Edu users. Availability also depends on workspace settings and product surface. A public plugin's availability still depends on the plan and interface shown in the user's Plugins directory.

## Repository

https://github.com/kaopue/visual-prompt-translator
