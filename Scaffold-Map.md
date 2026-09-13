# 🗂 Scaffold map

```text
./
├── .github/       # Issue forms, PR checks, release automation
├── docs/          # Repository maintenance documentation
├── contrib/       # Validation, tests, packaging
├── ai-scaffold/   # Empty; the owner defines its contents
├── AGENTS.md      # Rules for maintaining this repository
└── README.md
```

| Area | Responsibility |
| --- | --- |
| `.github/` | Collaboration and automation |
| `docs/` | Branch, validation, release, security, and wiki guidance |
| `contrib/` | Maintenance tools and tests |
| `ai-scaffold/` | Owner-provided distributable files |
| Root `AGENTS.md` | Maintenance rules; excluded from release ZIPs |

Only the payload directory and its tracked files enter `scaffold.zip`. The initial
empty payload contains no README, AI instructions, architecture documents, prompts,
or placeholders. Git does not track the empty folder; `mkdir -p ai-scaffold` recreates
it locally. The release builder always creates its directory entry in the ZIP.
