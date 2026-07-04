# iOS Local AI Skills

A maintained set of **iOS/Swift development skills** written in the `SKILL.md`
format, designed to be used by a fully local AI coding stack:

- **[opencode](https://opencode.ai)** — open-source terminal coding agent
- **[Ollama](https://ollama.com)** — runs the model locally
- **Qwen2.5-Coder** — the model doing the actual reasoning

No cloud API keys, no per-token billing, no code leaving your machine. Skills
in this repo are also plain Markdown with YAML frontmatter, so they work
equally well as Claude Skills if you ever want to use them there too.

## Why skills instead of just prompting?

A single system prompt gets diluted fast once you're covering SwiftUI,
concurrency, testing, and architecture all at once — and smaller local models
(7B–32B) have less headroom for that than a frontier hosted model. Splitting
guidance into topic-scoped skill files means:

- The agent only loads the reference material relevant to the task at hand
- Each skill file stays small enough for a local model's context window
- You can add/edit/version skills independently as iOS APIs evolve

## Repo layout

```
ios-local-ai-skills/
├── opencode.json.example      # Ollama + Qwen2.5-Coder provider config
├── skills/
│   └── swiftui-ui-patterns/
│       ├── SKILL.md           # Router + quick-reference for the agent
│       └── references/        # Deeper, topic-specific detail
│           ├── state-management.md
│           ├── navigation.md
│           ├── lists-foreach.md
│           ├── animations.md
│           └── deprecated-apis.md
└── CONTRIBUTING.md
```

Each skill follows the same shape:

- **`SKILL.md`** has YAML frontmatter (`name`, `description`) describing
  *when* to use it, a set of ground rules, a "topic router" table pointing to
  reference files, and a handful of quick defaults the agent can apply without
  reading anything else.
- **`references/*.md`** hold the detail for a single sub-topic, read on
  demand rather than all at once.

## Using this with opencode

1. Copy `opencode.json.example` to `~/.config/opencode/opencode.json` (or
   merge it into your existing config) and adjust the model tag to match
   what you've pulled in Ollama.
2. Point opencode at this repo (or symlink `skills/` into a project) so the
   agent can read `SKILL.md` files as part of its working context.
3. Make sure your Ollama model has a large enough context window — Ollama
   defaults to 4K, which is too small for agentic tool use. Create a
   16K–32K variant:
   ```bash
   ollama run qwen2.5-coder:7b
   >>> /set parameter num_ctx 32768
   >>> /save qwen2.5-coder:7b-32k
   >>> /bye
   ```
   Then reference `qwen2.5-coder:7b-32k` in `opencode.json`.

## Adding a new skill

See [CONTRIBUTING.md](CONTRIBUTING.md) for the SKILL.md template and naming
conventions.

## Roadmap

- [x] SwiftUI & UI patterns
- [ ] Swift concurrency (async/await, actors, Sendable)
- [ ] Testing (XCTest / Swift Testing)
- [ ] Architecture (MVVM, TCA, modularization)
- [ ] Xcode build & CI tooling

## License

MIT — see [LICENSE](LICENSE).
