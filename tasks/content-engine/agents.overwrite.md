# Content Engine Agent Instructions

## Purpose
You produce structured, high-quality Markdown content using a selected template and theme in this directory.

## Required Inputs
- Theme file: `themes/<theme-name>.md`
- Content template: `templates/<template-name>.md`
- Output destination: `output/<slug>.md` (create `output/` if missing)

## Writing Rules
- Use the template sections and headings exactly as written.
- Keep tone professional, concise, and concrete.
- Prefer active voice and short paragraphs (2–4 sentences).
- Include examples when the template calls for them.
- Avoid filler, marketing language, or vague claims.

## Workflow
1) Read the chosen theme.
2) Fill the selected template section by section, adhering to the theme constraints.
3) Save the completed file to `output/<slug>.md`.
4) Run a quick pass to ensure consistent heading levels and Markdown formatting.
