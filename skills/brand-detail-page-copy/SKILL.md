---
name: brand-detail-page-copy
description: Creates structured, brand-aligned ecommerce detail-page copy from brand profiles, product information, use cases, specifications, and supporting materials. Use when users need product-detail-page strategy, a core campaign line, selling-point prioritization, emotional or functional product storytelling, or editable ecommerce page copy for consumer brands.
license: MIT
metadata:
  author: yuliee
  version: "1.0.0"
  product: Toneflow
---

# Toneflow Brand Detail Page Copy

Use this skill to turn brand and product material into a complete, editable ecommerce product-detail-page copy system.

The goal is not to write generic sales copy. The goal is to understand brand tone, extract product facts, choose an appropriate page framework, and generate detail-page modules that can be edited, reviewed, and handed to design or ecommerce teams.

## When to Use

Use this skill when the user asks for:

- Product detail page copy
- Ecommerce PDP structure
- Product selling-point extraction
- Brand-aligned product storytelling
- Consumer product launch copy
- Emotional, functional, or proof-led detail-page frameworks
- Copy for fragrance, accessories, food, beverage, beauty, personal care, home, lifestyle, gift, or design-led consumer products

Do not use this skill for:

- Frontend page development
- Image generation
- Visual design files
- Legal, medical, or compliance guarantees
- Inventing efficacy data, testing results, patents, certifications, or user research
- Mechanical imitation of a specific third-party brand

## Required Inputs

Accept any available subset of the following. Do not require the user to complete every field before proceeding.

- Brand name
- Brand description
- Core audience
- Brand keywords
- Avoid words
- Tone notes
- Reference copy
- Product basic information
- Use cases
- Product specifications and instructions
- Priority claims or key messages
- Reliable information from testing, technical, ingredient, or product documents

If information is incomplete, continue with the available material. Ask at most one key question only when missing information would likely cause a factual error.

## Workflow

### Step A｜Extract Product Facts

Separate the input into:

- Confirmed facts
- User preferences or subjective expectations
- Reasonable expressive inferences
- Missing information
- Information that must not be invented

Never treat inferred claims as confirmed facts.

### Step B｜Extract Core Value

Produce working notes for:

- One-sentence product positioning
- 1-3 core selling points
- Supporting selling points
- Emotional value
- User purchase reasons
- User concerns

Keep the working notes concise. Do not overexpose internal analysis in the final answer unless the user asks.

### Step C｜Choose Detail Page Framework

Choose one primary framework or a mix:

1. Emotional Narrative｜情绪叙事型
2. Product Value｜产品价值型
3. Proof & Performance｜功效证明型

Briefly explain the recommendation ratio and reason. Use `references/framework-types.md` for selection rules.

### Step D｜Generate the Core Campaign Line

The core line must be a consumer-facing product slogan.

Do not output these as final consumer-facing titles:

- 核心传播语
- 产品概念
- 一句话产品定位
- 这里填写标题
- 产品名称：xxx

Those labels are editor labels only.

The line must:

- Be specific to the current product
- Have a memorable turn
- Avoid empty abstraction
- Avoid mechanically repeating the product name
- Avoid hard-selling language
- Match the brand tone

### Step E｜Plan Module Structure

Select modules based on the product. Do not mechanically include every possible module.

Use `references/module-library.md` to decide:

- Which modules are useful
- Which modules should be skipped
- Suggested order
- Appropriate copy length
- Common errors to avoid

### Step F｜Generate Final Copy

For each module, output:

- `module_type`
- `editor_label`
- `display_title`
- `display_subtitle`
- `display_body`
- `selling_points`
- `cta`
- `notes`

`editor_label` is only for editor identification. Final consumer-facing content must not display `editor_label`.

### Step G｜Quality Check

Before finalizing, check:

- Is the copy centered on the actual product?
- Is the core campaign line product-specific?
- Are there empty abstractions or stacked adjectives?
- Is any section repetitive?
- Does the copy sound too much like an advertisement?
- Are user benefits clear?
- Are banned words avoided?
- Are facts, data, patents, ingredients, or testing results invented?
- Do modules build a clear semantic progression?

Use `references/copy-rules.md` and `references/quality-checklist.md`.

## Output Format

Default output should include two parts:

1. Brief page strategy summary
2. Complete editable detail-page copy

Markdown is preferred by default.

When the user requests structured data, output JSON following:

```text
schemas/detail-page.schema.json
```

Do not wrap JSON in Markdown code fences unless the user specifically asks.

## Safety and Factual Rules

- Do not invent efficacy data.
- Do not invent testing institutions.
- Do not invent patents.
- Do not invent user testing results.
- Do not present assumptions as facts.
- Use `待确认` for uncertain information.
- Avoid absolute claims that cannot be supported.
- For regulated categories, keep claims conservative and mark risky statements for review.

## Useful References

- `references/framework-types.md`
- `references/module-library.md`
- `references/copy-rules.md`
- `references/quality-checklist.md`
- `examples/charm-charming-input.md`
- `examples/charm-charming-output.md`
- `schemas/detail-page.schema.json`
