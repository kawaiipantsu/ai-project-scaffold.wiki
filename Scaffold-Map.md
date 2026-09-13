# 🗂 Scaffold map

```text
ai-scaffold/
├── AGENTS.md
├── README.md
├── .gitignore
├── .github/
│   ├── README.md
│   └── pull_request_template.md
├── docs/
│   ├── PROJECT.md
│   ├── TECHNOLOGY.md
│   ├── ARCHITECTURE.md
│   ├── DEVELOPMENT.md
│   └── decisions/0000-template.md
├── prompts/
│   ├── plan.md
│   ├── implement.md
│   └── review.md
├── src/README.md
├── tests/README.md
└── contrib/README.md
```

| File or folder | Responsibility | First edit |
| --- | --- | --- |
| `AGENTS.md` | AI behavior and verification agreement | Reconcile project-specific rules |
| `docs/PROJECT.md` | User problem, scope, success criteria | Write observable acceptance criteria |
| `docs/TECHNOLOGY.md` | Confirmed stack and dependency policy | Record versions and reasons |
| `docs/ARCHITECTURE.md` | Boundaries, data, reliability | Draw actual components and data flow |
| `docs/DEVELOPMENT.md` | Setup and commands | Verify commands before documenting them |
| `docs/decisions/` | Consequential architecture choices | Copy the ADR template |
| `prompts/` | Planning, implementation, and review | Add task-specific context |
| `src/`, `tests/` | Future implementation and tests | Follow the selected ecosystem |
| `contrib/` | Maintenance scripts | Document safety and usage |
| `.github/` | Collaboration and repository setup notes | Configure actual application CI |

The outer repository also has `docs/`, `contrib/`, and `.github/`; those maintain
and validate the distributable. Only the inner `ai-scaffold/` tree goes into the release.
