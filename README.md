# Visual Prompt Translator

把自然语言转化为专业设计术语，再生成适配不同 AI 图像与视频工具的高质量提示词。

**Natural Language → Professional Visual Terminology → Structured Prompt → Platform Adaptation**

## What it does

Visual Prompt Translator acts as a visual designer, art director, and prompt engineer. It helps turn incomplete ideas, casual descriptions, and visual feedback into clear instructions that generative AI tools can understand.

- **Intent analysis** — identify the actual deliverable, visual goal, audience, and use context.
- **Professional terminology** — translate vague phrases such as “高级一点”, “更有层次”, and “不要 AI 感” into concrete visual decisions.
- **Prompt construction** — organize subject, composition, style, color, lighting, material, typography, camera, and output constraints.
- **Platform adaptation** — create suitable versions for 即梦 AI, FLUX, ChatGPT image generation, Gemini, and compatible tools.
- **Image editing** — distinguish what must remain unchanged from what should be modified.
- **Video prompting** — describe timelines, camera movement, continuity, lighting transitions, and seamless loops.
- **Constraint checking** — preserve exact text, object counts, proportions, reference-image roles, and explicit exclusions.

## Repository structure

    visual-prompt-translator/
    ├── SKILL.md
    ├── README.md
    ├── agents/
    │   └── openai.yaml
    ├── references/
    │   ├── platform-adapters.md
    │   └── design-terminology.md
    └── examples/
        └── prompt-conversion-examples.md

## How to use

Use this repository as an Agent Skill in an environment that supports the Agent Skills format, or provide the contents of SKILL.md to an AI assistant as its operating instructions.

Example requests:

- “把我这段口语化描述转成专业的视觉设计提示词。”
- “把这个包装设计需求分别改写成即梦、FLUX 和 Gemini 能理解的版本。”
- “我想要更高级、更克制的感觉，帮我转成可执行的设计术语。”
- “优化这段视频提示词，重点控制人物一致性和首尾循环。”
- “根据参考图，明确哪些元素保留，哪些元素修改。”

## Default behavior

- Simplified Chinese by default.
- Preserve exact user-provided copy and non-negotiable constraints.
- Prefer clear, executable descriptions over keyword stuffing.
- Ask only when a missing detail materially changes the result.
- Never invent unsupported model parameters or guarantee a particular generation result.

## Files

- Skill instructions: SKILL.md
- Platform adapters: references/platform-adapters.md
- Design terminology: references/design-terminology.md
- Conversion examples: examples/prompt-conversion-examples.md

## License

No license has been added yet. All rights remain with the repository owner unless a license is added.


## ChatGPT / Codex Plugin package

A standards-based, skills-only Agent Plugin is also included under `plugins/visual-prompt-translator/`.

- Portable manifest: `plugins/visual-prompt-translator/plugin.json`
- Codex compatibility manifest: `plugins/visual-prompt-translator/.codex-plugin/plugin.json`
- Bundled skill: `plugins/visual-prompt-translator/skills/visual-prompt-translator/SKILL.md`
- GitHub marketplace manifest: `.agents/plugins/marketplace.json`

The plugin contains reusable instructions and references only; it does not require an MCP server or external account connection. ChatGPT plan and workspace permissions still determine whether it can be installed and used. See `plugins/visual-prompt-translator/README.md` for setup notes.


### Install in ChatGPT

The repository includes a skills-only Agent Plugin package under `plugins/visual-prompt-translator/` and a GitHub marketplace manifest at `.agents/plugins/marketplace.json`.

A GitHub repository alone does not install a plugin into ChatGPT. For individual users, package the plugin folder as a ZIP (with `plugin.json` at the ZIP root), upload it through the OpenAI Platform Plugins portal, complete identity verification and review, then publish it to the universal Plugins Directory. For managed Business, Enterprise, or Edu workspaces, an administrator can import this repository's GitHub marketplace.

See [Plugin installation and publishing notes](plugins/visual-prompt-translator/README.md). Personal Skills access and plugin installation remain subject to plan and workspace availability.
