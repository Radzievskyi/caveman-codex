# Caveman for Codex

Terse answers. Full technical substance.

Caveman for Codex is a small collection of Codex skills that reduces conversational filler while
keeping code, commands, paths, numbers, errors, and technical meaning exact. It is adapted from
the original [Caveman project for Claude Code](https://github.com/JuliusBrussee/caveman).

This Codex adaptation is intentionally narrower: all Wenyan modes were removed. It supports only
`lite`, `full`, and `ultra` compression levels.

## Included skills

| Skill | Purpose |
|---|---|
| `caveman` | Compress normal chat responses while preserving technical accuracy. `full` is the default. |
| `caveman-commit` | Generate concise, exact [Conventional Commits](https://www.conventionalcommits.org/) messages. |
| `caveman-review` | Write short, actionable code-review findings with locations, severity, and fixes. |
| `caveman-compress` | Safely shorten prose and memory files while preserving code and document structure. |

## Install

Copy the skill directories into Codex’s personal skill directory:

```bash
CODEX_HOME="${CODEX_HOME:-$HOME/.codex}"
mkdir -p "$CODEX_HOME/skills"
cp -R caveman caveman-commit caveman-review caveman-compress "$CODEX_HOME/skills/"
```

Run the command from this repository’s `Codex/` directory. Start a new Codex session after
installation if the skills do not appear immediately.

## Use

Invoke a skill explicitly with its `$` name, or use the natural-language triggers described in
each `SKILL.md`:

```text
Use $caveman to explain this error briefly.
Use $caveman-commit to write a commit message for this diff.
Use $caveman-review to review this pull request with concise findings.
Use $caveman-compress to shorten ./AGENTS.md while preserving code and commands.
```

Use an explicit compression level when needed:

```text
/caveman ultra
Explain why this test fails and give the smallest safe fix.
```

The selected level remains active until you change it or say `stop caveman` / `normal mode`.

### Caveman levels

- `lite` — remove filler and hedging; keep full sentences.
- `full` — remove articles, filler, pleasantries, and hedging; fragments are acceptable.
- `ultra` — use bare fragments and maximum safe compression.

Say `stop caveman` or `normal mode` to return to normal prose.

## Design principles

- Preserve technical substance over brevity.
- Keep code blocks, inline code, commands, paths, API names, numbers, units, and exact errors
  unchanged.
- Preserve the user's language; compress style, not meaning or language.
- Do not compress localization or translation output. Keep user-facing strings natural, complete,
  idiomatic, and faithful to target-language grammar, tone, placeholders, markup, plural forms,
  and cultural context.
- Use normal prose for security warnings, irreversible actions, and ambiguous multi-step sequences.
- Keep persisted artifacts—code, comments, commits, documentation, and issue text—in normal prose.

### Compression safety

`caveman-compress` is Codex-native and performs no external API calls. It:

1. Operates only on the exact file named by the user.
2. Skips code, configuration, data, lock, environment, and unknown files.
3. Creates a recoverable backup outside the source directory.
4. Validates headings, code blocks, URLs, paths, bullets, and inline code before replacement.
5. Leaves the original untouched when validation reports an error.

The bundled Python helpers use only the standard library:

```bash
python3 caveman-compress/scripts/detect.py path/to/file.md
python3 caveman-compress/scripts/validate.py original.md candidate.md
```

## What changed from the original

This repository is a Codex-focused adaptation, not a replacement for the original project. The
main behavior and development workflows were carried over, while Claude-specific hooks, stats,
help cards, and subagent-specific workflows were left out. Wenyan modes were also completely
removed from the Codex skills.

See the original project for its broader agent integrations, installer, benchmarks, and Claude
Code implementation:

<https://github.com/JuliusBrussee/caveman>

## Repository layout

```text
Codex/
├── caveman/
│   ├── SKILL.md
│   └── agents/openai.yaml
├── caveman-commit/
├── caveman-review/
└── caveman-compress/
    └── scripts/
        ├── detect.py
        └── validate.py
```

Each skill is self-contained. `SKILL.md` contains the model-facing instructions; `agents/openai.yaml`
contains Codex UI metadata.

## License

MIT License. See [LICENSE](./LICENSE).

This work is adapted from [Julius Brussee’s Caveman project](https://github.com/JuliusBrussee/caveman);
the original copyright and license notice are retained.
