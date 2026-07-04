# Contributing a skill

Each skill lives at `skills/<skill-name>/SKILL.md`, with an optional
`references/` folder for deeper topic detail. Keep the skill name kebab-case
and specific (`swiftui-ui-patterns`, not `swiftui` or `ui-stuff`).

## Frontmatter

```yaml
---
name: skill-name
description: >
  One paragraph. State exactly when this skill should trigger — the tasks,
  keywords, and phrasing that should cause an agent to load it. Be specific
  enough that it doesn't fire on unrelated Swift questions.
---
```

The `description` is the only thing an agent sees before deciding to open the
file, so front-load it with concrete trigger phrases, not just a topic name.

## Body structure

Keep this order — it's optimized for a local model with limited context to
find the right amount of detail fast:

1. **One-line title + scope statement** — what this skill covers and, if
   relevant, what it deliberately stays neutral on (e.g. "not opinionated
   about architecture").
2. **Ground Rules** — a short bullet list of non-negotiable defaults.
3. **Topic Router** — a table mapping task types to `references/*.md` files,
   so the agent reads only what it needs.
4. **Quick Defaults** — 3-6 short code snippets covering the most common
   correct pattern, inline in `SKILL.md` itself so trivial questions never
   need a reference file.
5. **Checklist** (optional) — an ordered list for review-style tasks.
6. **When to Read Reference Files** — explicit guidance on which situations
   warrant opening which reference file.

## Reference files

- One topic per file, named for the topic (`navigation.md`, not `part2.md`).
- Lead with the current/correct pattern; call out deprecated approaches
  explicitly so an older model checkpoint doesn't suggest them.
- Prefer runnable, minimal code blocks over prose explanation.

## Versioning skills against iOS/Swift releases

Note the target OS/Swift version at the top of the skill (e.g. "iOS 18 /
Swift 6"). When a new major iOS version changes recommended patterns, add a
new dated section or file rather than silently rewriting history — local
models benefit from being told "as of iOS 18" rather than getting an
undated blanket rule.

## Testing a skill locally

Before opening a PR, run a handful of realistic prompts through opencode +
your local model with the skill in context, and check the output against the
skill's own checklist. A skill that a 7B model can't follow reliably is too
dense — split it further.
