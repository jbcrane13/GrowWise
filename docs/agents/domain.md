# Domain Docs

How the engineering skills should consume this repo's domain documentation when exploring the codebase. GrowWise is single-context.

## Before exploring, read these

- **`GLOSSARY.md`** at the repo root. It does not exist yet: the `/domain-modeling` skill creates it at the repo root when the first domain term is defined.
- **`docs/architecture/ADR.md`**: the architecture decision records. This repo keeps them as one file, not a `docs/adr/` directory; read the entries that touch the area you're about to work in. If a `docs/adr/` directory exists, read the relevant entries there too.

If any of these files don't exist, **proceed silently**. Don't flag their absence; don't suggest creating them upfront. The `/domain-modeling` skill (reached via `/grill-with-docs` and `/improve-codebase-architecture`) creates them lazily when terms or decisions actually get resolved.

## File structure

Single-context repo:

```
/
├── GLOSSARY.md          # not created yet; added when the first domain term is defined
└── docs/
    └── architecture/
        └── ADR.md
```

## Use the glossary's vocabulary

When your output names a domain concept (in an issue title, a refactor proposal, a hypothesis, a test name), use the term as defined in `GLOSSARY.md` once it exists. Don't drift to synonyms the glossary explicitly avoids.

If the concept you need isn't in the glossary yet, that's a signal: either you're inventing language the project doesn't use (reconsider) or there's a real gap (note it for `/domain-modeling`).

## Flag ADR conflicts

If your output contradicts an existing ADR, surface it explicitly rather than silently overriding:

> _Contradicts ADR-002 (no ViewModels, pure SwiftUI state management), but worth reopening because…_
