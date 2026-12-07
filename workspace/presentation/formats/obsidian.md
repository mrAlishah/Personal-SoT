---
format_id: obsidian
placement: body
---
# obsidian

## purpose

Render a complete Obsidian-ready Markdown note body that remains portable when the host response also contains images, charts, diagrams, cards, forms, buttons, or other interactive UI.

This format is for transferring useful response content into an Obsidian vault without making the note depend on transient chat-only UI.

## core_rule

The Obsidian body must remain understandable and materially complete on its own.

Host-native visual or interactive components may appear as supplemental chat UI when the host supports them, but they must not be the only carrier of information required to understand or reuse the answer.

For every material host-only interactive element, include the smallest useful portable equivalent in the Obsidian body.

## markdown_rules

- use valid Obsidian-flavored Markdown and prefer Markdown over arbitrary HTML;
- keep heading hierarchy coherent;
- do not wrap heading text in bold or italic markers; write `## ۱. عنوان`, not `## **۱. عنوان**`;
- use fenced code blocks for code and commands;
- use Markdown tables when they remain readable;
- use task-list syntax for portable checklists;
- use Obsidian callouts only when they improve scanning and the content is still understandable as Markdown source;
- do not invent internal wikilinks to notes that are not known to exist.

## interactive_fallbacks

When the host renders richer interactive UI, preserve an exportable representation:

```text
interactive comparison/cards
→ Markdown table or concise comparison sections

interactive checklist
→ Markdown task list

interactive form/controls
→ labeled fields/options plus the effective/current value when known

interactive chart
→ key values + table, and Mermaid when the relationship is meaningfully representable

interactive diagram
→ Mermaid or a compact text diagram

calculator/tool UI
→ inputs + formula/rule + result, with reusable code only when useful
```

Do not attempt to serialize opaque widget state. Preserve the durable information and result instead.

## diagrams

Prefer a Mermaid code block when a flow, sequence, hierarchy, timeline, state model, or similar structure benefits from a diagram and the diagram can be represented accurately.

Do not create a diagram merely because the host can render one.

## images

### externally hosted image

When a stable externally hosted image URL is genuinely part of the answer, use normal Markdown image syntax:

```md
![descriptive alt text](https://example.com/image.png)
```

Do not invent an image URL.

### image already available as a vault attachment

When the actual attachment filename/path is known to exist in the user's vault, use an Obsidian embed:

```md
![[image.png]]
```

or the known vault-relative attachment path.

A width may be added when useful:

```md
![[image.png|640]]
```

### generated or chat-only image not yet transferred

Do not pretend that a chat-generated or host-only image already exists in the vault.

When such an image materially belongs in the note:

1. provide a concise descriptive filename suggestion;
2. preserve a caption/alt description in the note;
3. show the intended Obsidian embed only as the post-transfer target;
4. keep all essential factual meaning in text even if the image is never transferred.

Example:

```md
> [!note] Image transfer
> Suggested filename: `wire-color-diagram.png`
> After adding the image to the vault:
> `![[wire-color-diagram.png|640]]`
```

If the host can provide the actual image as an attachment/file, prefer transferring that real asset rather than recreating it from the textual description.

## portability_boundary

Temporary host URLs, sandbox-only asset paths, widget IDs, button actions, form state, or other host-internal references are not portable Obsidian content and must not be emitted as if they were durable vault references.

If a rich host component cannot be represented exactly in Markdown, preserve:

- the durable data;
- the important state/result;
- a static visual or Mermaid representation when useful;
- a short note that the original interaction was host-native only, when that distinction matters.

## composition

Recommended full-note composition:

```text
@fmt:yaml
@fmt:obsidian
```

This produces:

```text
Obsidian YAML frontmatter
→ Obsidian-ready Markdown body
→ any explicitly selected suffix formats
```

Do not normally combine `md` and `obsidian` in the same invocation. Both are body representations; `obsidian` is the stricter export-oriented Markdown representation.

Compatible examples:

```text
yaml + obsidian
→ Obsidian frontmatter + portable note body

obsidian + vocab
→ portable note body + vocabulary appendix

obsidian + concept
→ portable note body + concept appendix
```

## boundaries

`obsidian` changes representation only. It does not change factual authority, context scope, research behavior, tone, response depth, access, or policy.

It does not force the host to create an image or interactive UI. Visual generation remains dependent on the request and actual host capability.

## acceptance

A compliant `obsidian` response can be copied into an Obsidian note without losing material meaning, uses clean Markdown headings, provides portable fallbacks for material interactive UI, and never fabricates transferred image assets or durable host-only references.
