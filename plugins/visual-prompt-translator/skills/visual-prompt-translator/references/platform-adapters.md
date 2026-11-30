# Platform adapters

Use these notes to adapt the same visual brief to different model interfaces. Platform behavior and UI controls can change; follow the user's current interface and never invent parameters.

## Shared rule

Start from one accurate master brief, then change the instruction style, not the creative intent. Keep required content, exact text, composition, and preservation constraints consistent across every version.

Do not assume that a negative-prompt field, image-weight syntax, seed control, aspect-ratio flag, or reference-strength parameter exists in every product or version.

## 即梦 AI

### Recommended instruction style
- Chinese natural-language instructions are a practical default.
- Describe the main subject first, followed by composition, style, color, lighting, materials, and output requirements.
- Use direct and unambiguous spatial language: “主体位于画面右侧”, “顶部保留约三分之一留白”, “正视平面稿”, “飞机机翼突破外轮廓”.
- Separate required elements from optional atmosphere and decorative details.
- State exclusions explicitly, especially when the user says “不要”.

### Useful structure
1. 画面类型与主体
2. 主体特征、动作、数量
3. 构图、视角、位置关系
4. 风格与图形语言
5. 色彩、光影、材质
6. 文字内容与排版
7. 比例、清晰度和禁止项

### Avoid
- A pile of unrelated style tags.
- Repeating “高清、超清、8K、极致细节” without a real need.
- Contradictory instructions such as “极简” and “布满丰富装饰”.
- Assuming a specific parameter syntax without checking the current interface.

## FLUX

### Recommended instruction style
- Use clear, descriptive natural language rather than a raw keyword dump.
- Describe what is visibly present and how objects relate spatially.
- Be explicit about subject count, geometry, camera viewpoint, lighting direction, material response, and typography placement.
- A concise English version may be supplied when the user requests it or when their workflow benefits from English prompts. Do not imply that English is universally required.
- Keep exclusions in a clearly worded constraint sentence if the current interface does not expose a separate negative-prompt field.

### Useful structure
1. Main subject and action.
2. Scene and composition.
3. Shape, material, and surface detail.
4. Lighting and color.
5. Camera and viewpoint.
6. Exact text and layout.
7. Required exclusions.

### Avoid
- Unsupported weight syntax such as arbitrary parentheses or numeric weights.
- Assuming every FLUX interface exposes the same negative-prompt or image-reference controls.
- Abstract adjectives without visual evidence, such as “beautiful”, “premium”, or “cool”, on their own.
- Overloading the prompt with redundant quality claims.

## ChatGPT image generation

### Recommended instruction style
- Write in natural language as a clear creative brief.
- For a new image, state the intended final image and its non-negotiable requirements.
- For editing an uploaded image, divide instructions into **保持不变** and **需要修改**.
- Identify the role of each reference image and specify which image controls subject, style, layout, or details.
- Describe local edits precisely: what object, where it is, what changes, and what surrounding areas must remain untouched.
- Include exact text in quotation marks or a clearly separated copy block.

### Useful structure for image editing
1. “以图 X 为底图” or an equally clear source-image instruction.
2. Preserve: subject identity, pose, clothing, product geometry, existing copy, camera, or layout.
3. Change: exact region, object, color, background, lighting, or material.
4. Reference roles: what to borrow from each reference and what not to copy.
5. Output: aspect ratio, framing, and required fidelity.

### Avoid
- Saying only “参考这张图” when multiple images have different roles.
- Asking for global restyling when only a local edit is intended.
- Claiming that every small text detail or pixel-level feature can be guaranteed.

## Gemini and related image models

This adapter also covers user references such as “Gemini”, “gmini”, or “gmini Neon”. Do not assume which Gemini model or version is meant unless the user specifies it.

### Recommended instruction style
- Use explicit, step-by-step natural-language instructions.
- For editing, distinguish what must be preserved from what must be changed.
- If multiple images are provided, label them by role: source image, style reference, composition reference, or detail reference.
- State exact object placement and relationships rather than relying on broad stylistic adjectives.
- Repeat critical preservation rules in a concise final constraint sentence when the edit is complex.

### Useful structure
1. Task: create a new image or edit an existing image.
2. Source image and reference roles.
3. Preserve list.
4. Change list.
5. Composition and visual style.
6. Exact text and output constraints.

### Avoid
- Treating every Gemini product as having identical image-editing features.
- Inventing version-specific parameters.
- Combining multiple references without explaining which properties should be taken from each.

## Video-capable tools

When adapting a brief to a video model, preserve the shared visual brief and add temporal instructions:

- Duration, aspect ratio, frame rate, and resolution.
- Initial pose or first-frame state.
- A timeline of actions with approximate time ranges.
- Camera movement and shot continuity.
- Subject identity and wardrobe continuity.
- Lighting and environment transitions.
- Final-frame state and loop closure if required.

Do not add camera movement if the user asked for a locked camera. Do not invent exact timing if the user has not supplied it; propose a clearly labeled draft timeline instead.

## Multi-platform output policy

If the user requests multiple platforms:
- Keep one shared creative intent.
- Adapt syntax and instruction order for each platform.
- Do not copy one prompt unchanged under four different platform headings.
- Do not claim a platform-specific advantage without a reliable basis.
- If a platform's current capabilities are uncertain, provide a conservative natural-language prompt and flag the uncertain control rather than fabricating it.
