# Canonical source map

Every rule has one home in the [`interview-journey`](https://github.com/amirbena/interview-journey/tree/main/) repository. This page answers: **"I want to know or change X. Where is the canonical file?"** The Wiki never owns any of these.

## Ownership

| Concern | Canonical home | Owns |
| --- | --- | --- |
| Product definition, scope, non-goals | [`core/`](https://github.com/amirbena/interview-journey/tree/main/core): [`product-definition.md`](https://github.com/amirbena/interview-journey/blob/main/core/product-definition.md), [`scope-and-non-goals.md`](https://github.com/amirbena/interview-journey/blob/main/core/scope-and-non-goals.md) | What the product is and is not |
| Methodology (the 15 frameworks) | [`frameworks/`](https://github.com/amirbena/interview-journey/tree/main/frameworks); Framework 15 is the orchestrator | Rules, scoring, enums |
| Routing, state, and quality policies | [`core/`](https://github.com/amirbena/interview-journey/tree/main/core): [`orchestration-policy.md`](https://github.com/amirbena/interview-journey/blob/main/core/orchestration-policy.md), [`workflow.md`](https://github.com/amirbena/interview-journey/blob/main/core/workflow.md), [`state-management.md`](https://github.com/amirbena/interview-journey/blob/main/core/state-management.md), [`context-priority.md`](https://github.com/amirbena/interview-journey/blob/main/core/context-priority.md), [`accuracy-policy.md`](https://github.com/amirbena/interview-journey/blob/main/core/accuracy-policy.md), [`evidence-policy.md`](https://github.com/amirbena/interview-journey/blob/main/core/evidence-policy.md), [`quality-gates.md`](https://github.com/amirbena/interview-journey/blob/main/core/quality-gates.md), [`terminology.md`](https://github.com/amirbena/interview-journey/blob/main/core/terminology.md) | Cross-cutting behavior |
| Workflows | [`workflows/`](https://github.com/amirbena/interview-journey/tree/main/workflows) | How each task is run |
| Schemas | [`schemas/`](https://github.com/amirbena/interview-journey/tree/main/schemas) | Structured records per framework |
| Output contracts | [`core/output-contracts.md`](https://github.com/amirbena/interview-journey/blob/main/core/output-contracts.md) | What each output must contain |
| Output templates | [`outputs/`](https://github.com/amirbena/interview-journey/tree/main/outputs) | The canonical templates |
| Worked example | [`examples/`](https://github.com/amirbena/interview-journey/tree/main/examples) | A fully fictional candidate |
| The Skill | [`skills/interview-journey/`](https://github.com/amirbena/interview-journey/tree/main/skills/interview-journey): [`SKILL.md`](https://github.com/amirbena/interview-journey/blob/main/skills/interview-journey/SKILL.md), `references/`, `templates/` | Skill adaptation; copies, never redefines, canonical values |
| Claude packaging | [`claude/`](https://github.com/amirbena/interview-journey/tree/main/claude), [`.claude-plugin/`](https://github.com/amirbena/interview-journey/tree/main/.claude-plugin) | Claude Project, Skill ZIP, external kit, plugin manifests |
| ChatGPT packaging | [`chatgpt/`](https://github.com/amirbena/interview-journey/tree/main/chatgpt) | ChatGPT Plugin sources, deprecated Custom GPT |
| Rules for changing the repository | [`AGENTS.md`](https://github.com/amirbena/interview-journey/blob/main/AGENTS.md), [`policies/`](https://github.com/amirbena/interview-journey/tree/main/policies): [`git-workflow.md`](https://github.com/amirbena/interview-journey/blob/main/policies/git-workflow.md), [`packaging-rules.md`](https://github.com/amirbena/interview-journey/blob/main/policies/packaging-rules.md), [`release-and-changelog.md`](https://github.com/amirbena/interview-journey/blob/main/policies/release-and-changelog.md) | Contribution and release rules |
| Validation and packaging scripts | [`tests/`](https://github.com/amirbena/interview-journey/tree/main/tests), [`scripts/`](https://github.com/amirbena/interview-journey/tree/main/scripts) | Checks and build scripts |
| Human guides | [`docs/`](https://github.com/amirbena/interview-journey/tree/main/docs): [features](https://github.com/amirbena/interview-journey/blob/main/docs/features.md), [installation](https://github.com/amirbena/interview-journey/blob/main/docs/installation.md), [architecture](https://github.com/amirbena/interview-journey/blob/main/docs/architecture.md), [packaging](https://github.com/amirbena/interview-journey/blob/main/docs/packaging.md), [development](https://github.com/amirbena/interview-journey/blob/main/docs/development.md) | Explanation, not rules |

## Canonical vs. explanatory

- **Canonical** (defines behavior): `frameworks/`, `core/`, `schemas/`, `workflows/`, `outputs/`, `policies/`, `AGENTS.md`, and the Skill.
- **Explanatory** (describes and navigates): `README.md`, `docs/`, and this Wiki.

If a Wiki page disagrees with a canonical file, the canonical file is correct and the Wiki page should be fixed. See [[Contributing to the Wiki|Contributing-to-the-Wiki]].

## Common questions

| I want to… | Go to |
| --- | --- |
| Change how a framework behaves | The framework in [`frameworks/`](https://github.com/amirbena/interview-journey/tree/main/frameworks); routing changes go in [Framework 15](https://github.com/amirbena/interview-journey/blob/main/frameworks/15-interview-journey-intelligence-framework.md) and [`core/orchestration-policy.md`](https://github.com/amirbena/interview-journey/blob/main/core/orchestration-policy.md) |
| Change an output's shape | [`core/output-contracts.md`](https://github.com/amirbena/interview-journey/blob/main/core/output-contracts.md) and the template in [`outputs/`](https://github.com/amirbena/interview-journey/tree/main/outputs) |
| Change the Skill or a platform package | [`policies/packaging-rules.md`](https://github.com/amirbena/interview-journey/blob/main/policies/packaging-rules.md) first |
| Branch, PR, or merge | [`policies/git-workflow.md`](https://github.com/amirbena/interview-journey/blob/main/policies/git-workflow.md) |
| Release or changelog | [`policies/release-and-changelog.md`](https://github.com/amirbena/interview-journey/blob/main/policies/release-and-changelog.md) |
| Find a capability by interview stage | [[Which capability do I need?|Which-Capability-Do-I-Need]] |
