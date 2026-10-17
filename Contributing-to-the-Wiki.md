# Contributing to the Wiki

The Wiki helps people and AI agents find the right capability and its canonical file. It is not where behavior is defined.

## Maintenance rule

> When a relevant capability changes, review the corresponding Wiki documentation.

"Relevant" means a workflow, framework, schema, output template, or policy that the Wiki links to is added, renamed, moved, removed, or materially changed. The author or reviewer of that change checks the matching page ([[Which capability do I need?|Which-Capability-Do-I-Need]], [[Capabilities]], or the [[Canonical source map|Canonical-Source-Map]]) and fixes it if needed. If a page disagrees with a canonical file, the canonical file wins and the page gets fixed.

## Where changes go

| You want to change | Change it in |
| --- | --- |
| Methodology, workflows, schemas, policies, templates, packaging | The [`interview-journey`](https://github.com/amirbena/interview-journey/tree/main/) repository, through a normal PR ([`policies/git-workflow.md`](https://github.com/amirbena/interview-journey/blob/main/policies/git-workflow.md)) |
| Navigation, summaries, or links in this Wiki | The Wiki page itself |

Never change a canonical file to match the Wiki.

## Page conventions

- One line of purpose, then links. Do not restate methodology, scoring rules, enums, or operational instructions.
- Link canonical files by their path on `main`.
- Plain Markdown, predictable headings, tables for lists.
- Document only capabilities and workflows that exist in the repository.
- Keep it small. If a page needs updating for a wording change in a source file, it contains too much.

## Contributing to the repository itself

Start at [`AGENTS.md`](https://github.com/amirbena/interview-journey/blob/main/AGENTS.md), then [`docs/development.md`](https://github.com/amirbena/interview-journey/blob/main/docs/development.md) and [`policies/`](https://github.com/amirbena/interview-journey/tree/main/policies).
