# Installation

This repository is designed for tools that support Agent Skills or skill-like workflow folders.

## 1. Clone the Repository

```bash
git clone https://github.com/<your-account>/toneflow-skills.git
cd toneflow-skills
```

## 2. Locate the Skill

The first skill is:

```text
skills/brand-detail-page-copy
```

The folder name and `SKILL.md` frontmatter `name` must remain exactly:

```text
brand-detail-page-copy
```

## 3. Copy the Skill Folder

Copy `skills/brand-detail-page-copy` into the skill directory required by your Agent Skills-compatible tool.

The target directory depends on your agent environment. Common patterns include:

```text
<agent-config>/skills/brand-detail-page-copy
<workspace>/.skills/brand-detail-page-copy
<user-home>/skills/brand-detail-page-copy
```

Use the path documented by your specific agent tool.

## 4. Restart or Refresh the Agent

Restart the agent, reload its skill index, or refresh the workspace so the new skill can be discovered.

## 5. Test Trigger

Use a prompt like:

```text
Use brand-detail-page-copy to generate a brand-aligned ecommerce detail page for this product.
```

Then provide:

- Brand profile
- Product information
- Use cases
- Specifications
- Key selling points or source material

## Troubleshooting

- If the skill is not triggered, confirm the folder name is exactly `brand-detail-page-copy`.
- Confirm `SKILL.md` includes valid YAML frontmatter.
- Confirm the agent has been restarted after copying the folder.
- Keep the skill folder intact, including `references`, `examples`, and `schemas`.
