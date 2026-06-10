# Toneflow Skills

Reusable Agent Skills derived from the Toneflow brand-copy methodology.

Toneflow｜品牌表达工作台 is currently an experimental brand-copy workbench. This repository contains reusable workflow skills derived from its methodology. It does not include the Toneflow Web App source code, product backend, private prompt system, brand asset library, or future paid templates.

## Current Skill

### `brand-detail-page-copy`

Toneflow Brand Detail Page Copy helps agents turn brand profiles and product materials into structured, brand-aligned ecommerce detail-page copy.

It is useful for:

- 商品详情页文案
- 电商详情页结构
- 产品卖点提炼
- 品牌型详情页
- 香氛、饰品、食品、美妆、生活方式产品文案
- 产品价值型、情绪叙事型与功效证明型详情页

It does not handle frontend implementation, image generation, visual design files, or unsupported claims such as invented test results, patents, ingredients, or legal guarantees.

## Who It Is For

This repository is for brand strategists, copywriters, ecommerce operators, founders, product marketers, and AI agents that need a reusable workflow for turning product facts into refined detail-page copy.

## Repository Structure

```text
toneflow-skills/
├── README.md
├── LICENSE
├── .gitignore
├── skills/
│   └── brand-detail-page-copy/
│       ├── SKILL.md
│       ├── references/
│       │   ├── framework-types.md
│       │   ├── module-library.md
│       │   ├── copy-rules.md
│       │   └── quality-checklist.md
│       ├── examples/
│       │   ├── charm-charming-input.md
│       │   └── charm-charming-output.md
│       └── schemas/
│           └── detail-page.schema.json
└── docs/
    └── installation.md
```

## Installation

See [docs/installation.md](docs/installation.md).

General flow:

1. Clone this repository.
2. Locate `skills/brand-detail-page-copy`.
3. Copy that folder into the skill directory required by your Agent Skills-compatible tool.
4. Restart or refresh the agent.
5. Test with a product-detail-page copy task.

## Usage Example

Prompt an agent with:

```text
Use the brand-detail-page-copy skill.

Brand: Charm Charming
Tone: simple, light, design-aware, specific, not overly literary, not hard-selling.
Product: Olive Mix Bag Charm, an olive-green mixed-material bag charm with pearl, silver metal beads, spotted beads, amber square bead, and black heart charm.
Use cases: commute, weekend outings, travel, gatherings, gifting. Can attach to bags, phone loops, and key rings.

Please generate a brand-aligned ecommerce detail page.
```

## Output Example

The skill defaults to Markdown with:

1. A concise page strategy summary
2. Complete editable detail-page copy

When structured output is requested, use:

```text
Return JSON following skills/brand-detail-page-copy/schemas/detail-page.schema.json.
```

## Known Limits

- The skill does not verify external product claims.
- It must not invent test data, patents, ingredients, efficacy, institutions, or user research.
- Missing facts should be marked as `待确认`.
- It does not generate images, frontend code, or design files.
- It should not mechanically imitate a specific third-party brand.

## Roadmap

- Add more examples for fragrance, food, skincare, and lifestyle products.
- Add marketplace-specific variants for Shopify, Tmall, Xiaohongshu, and Amazon-style PDPs.
- Add optional claim-risk tagging for regulated categories.
- Add bilingual output examples.

## License

Skill content is released under the MIT License.

Toneflow names and brand marks are not granted for trademark use. This repository does not include Toneflow Web App source code or private commercial assets.
