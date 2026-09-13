# 🤖 Content ownership and AI instructions

## The owner defines the scaffold

The owner will supply the desired files, directory structure, requirements,
architecture notes, and AI prompts. Do not generate or populate these on their behalf.
The empty `ai-scaffold/` payload is intentional.

## Repository maintenance

The root `AGENTS.md` applies to maintaining this repository. It requires privacy,
focused commits, PRs into main, validation evidence, and documentation updates.
It is not copied into the payload or included in the release ZIP.

## Future validation

```mermaid
flowchart LR
    A[Owner adds scaffold files] --> B[Define required content]
    B --> C[Adapt lint to actual formats]
    C --> D[Merge checked policy through PR]
```

For now, required CI checks cover maintenance code and documentation. Payload
Markdown, links, file formats, and rule text are not prescribed. Once the owner is
ready, record their chosen required files and exact rule sentences in the contract
and configure the appropriate linters. Preserve the existing PR workflow.
