# Customize responses

Tell the Personal SoT Assistant what you want in ordinary language. You do not
need to know Profile names, commands, files, or YAML.

For example:

```text
Make the answer shorter.
Use a more formal tone.
Compare these options in a table.
Teach this one step at a time.
Use a deep, professional research style.
```

The Assistant follows this flow:

```text
understand your goal
→ find existing capabilities
→ recommend a composition
→ reuse an existing Profile when useful
→ try it for the current task
→ offer a new Profile only for a repeated combination
```

It asks one useful question at a time when your request is unclear. You can say
“I don't know — recommend one” to get an example and a recommendation.

## What can be combined

- Format changes structure, such as a comparison table or an Obsidian-ready export.
- Tone changes voice, such as formal or neutral.
- Depth changes how brief or detailed the answer is.
- Controls and behaviors guide an existing interaction, such as step-by-step learning.
- A Profile saves a reusable combination of those existing capabilities.

The Assistant does not create new formats, tones, depth levels, controls, or
behaviors in Public V1. It recommends and combines only capabilities that the
repository can verify.

## Export a response to Obsidian

For a normal Obsidian note with metadata and a portable Markdown body, ask naturally:

```text
Give me an Obsidian-ready version of this answer with YAML frontmatter.
Preserve useful visuals and give me portable fallbacks for anything interactive.
```

Expert form:

```text
@fmt:yaml
@fmt:obsidian

<your request>
```

Use `@fmt:obsidian` instead of `@fmt:md` when the result is specifically intended for an Obsidian vault.

The Obsidian format keeps material information in the Markdown body even when the host also shows richer visual or interactive UI. Interactive cards, controls, charts, or diagrams may remain useful in chat, but the exported note gets a portable table, checklist, Mermaid diagram, values/result, or another compact fallback as appropriate.

### Images

If the answer uses an externally hosted image with a stable URL, the note may keep a normal Markdown image link.

For a generated/chat-only image, first move the real image into your Obsidian vault. Obsidian can create an attachment when you paste or drag the image into a note. The exported response should provide the suggested filename/caption and the intended embed instead of pretending the image already exists in your vault.

Typical local embed:

```md
![[image.png|640]]
```

Your actual attachment folder is controlled by Obsidian's Files & Links settings. Do not hard-code an attachment directory in Personal-SoT unless your vault configuration makes that path canonical.

### Recommended transfer workflow

```text
1. request @fmt:yaml + @fmt:obsidian
2. copy the YAML + Markdown note body into a new Obsidian note
3. paste/drag any generated images into Obsidian
4. replace/activate the suggested image embed if needed
5. verify Mermaid diagrams and local links in Obsidian
```

Do not combine `@fmt:md` and `@fmt:obsidian` unless you are intentionally testing a representation conflict; both own the main body.

## Saving a reusable combination

For a one-time request, direct composition is usually enough. If you repeatedly
use the same combination and no existing Profile fits, the Assistant can offer
the smallest Profile manifest.

Before a local write it shows the complete proposed change and waits for your
confirmation. It then rechecks for concurrent changes, writes only the Profile,
and runs Core, prompt, and public-distribution validation. If validation fails,
it clearly says that the file changed and provides a new repair proposal; it
does not silently repair anything.

ChatGPT and Claude Web provide the same guidance and preview. When they do not
have repository write access, they must say that nothing was written and no
validation was run.

## Keep facts separate

Profiles contain only references to existing presentation and behavior
capabilities. Do not put personal facts, project facts, context paths, copied
instructions, or secrets in a Profile. Store facts in their proper context
owner instead.

## Advanced

After the beginner recommendation, an expert may use directives such as
`@profile`, `@fmt`, `@tone`, `@depth`, and registered `@control` forms. These
are optional shortcuts, not required setup knowledge.
