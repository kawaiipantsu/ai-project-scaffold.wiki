# 🚀 Quick start

## Download and extract

```sh
cd /path/to/project
curl --fail --location --output scaffold.zip \
  https://github.com/kawaiipantsu/ai-project-scaffold/releases/latest/download/scaffold.zip
unzip -n scaffold.zip && rm scaffold.zip
```

The output is a top-level `ai-scaffold/` directory. Hidden files are included.
`--output` selects a local filename; `-O` cannot be followed by a local output name.
`unzip -n` skips existing files so an upgrade requires a deliberate comparison.
See [Releases](Releases) for checksum verification.

## Adopt deliberately

1. Read `ai-scaffold/README.md` and `ai-scaffold/AGENTS.md`.
2. Merge `AGENTS.md` into your project root for AI instruction discovery.
3. Merge the docs, prompts, GitHub templates, and ignore rules into your project.
4. Fill in purpose, scope, acceptance criteria, and open questions.
5. Record the actual stack, architecture, and verified development commands.
6. Add application CI and repository protections for the consuming project.

Do not blindly replace an existing project's instructions. Reconcile the agreements
and update relative paths when adopting the template.

## Visual walkthrough

![Rendered quick-start guide](https://raw.githubusercontent.com/wiki/kawaiipantsu/ai-project-scaffold/assets/quick-start.png)

*Screenshot of this wiki's companion quick-start guide, rendered locally from
`assets/quick-start.html`; it is a documentation illustration, not a GitHub UI capture.*
