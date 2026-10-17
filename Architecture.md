# Architecture

How Interview Journey is put together, in one page. The full description is [`docs/architecture.md`](https://github.com/amirbena/interview-journey/blob/main/docs/architecture.md); this page only orients you and links the files that own each part.

## The layering

```mermaid
flowchart TD
    M["<b>Methodology</b> (canonical, platform-independent)<br/>core · frameworks · workflows · schemas · outputs"]
    S["<b>The Skill</b><br/>skills/interview-journey<br/>used by Claude, Codex, Cursor, ChatGPT Plugin"]
    C["<b>claude/</b><br/>Project · external kit"]
    G["<b>chatgpt/</b><br/>Plugin sources · Custom GPT (deprecated)"]
    P["<b>scripts/</b><br/>package builds → dist/"]
    M --> S
    M --> C
    M --> G
    S --> P
    C --> P
    G --> P
```

Methodology lives once, in the repository. Packaging adapts it for each platform and never redefines rules, scoring, or enums.

## Parts and where to read about them

| Part | What it is | Canonical source |
| --- | --- | --- |
| Product definition and scope | What it is and is not | [`core/product-definition.md`](https://github.com/amirbena/interview-journey/blob/main/core/product-definition.md), [`core/scope-and-non-goals.md`](https://github.com/amirbena/interview-journey/blob/main/core/scope-and-non-goals.md) |
| Frameworks | 15 frameworks: 01–14 specialised modules, 15 the master orchestrator | [`frameworks/`](https://github.com/amirbena/interview-journey/tree/main/frameworks), [Framework 15](https://github.com/amirbena/interview-journey/blob/main/frameworks/15-interview-journey-intelligence-framework.md) |
| Routing | Which frameworks run for a request; Full, Focused, Resume modes | [`core/orchestration-policy.md`](https://github.com/amirbena/interview-journey/blob/main/core/orchestration-policy.md), [`core/workflow.md`](https://github.com/amirbena/interview-journey/blob/main/core/workflow.md), [`workflows/`](https://github.com/amirbena/interview-journey/tree/main/workflows) |
| State | A logical record carried through files and conversation; no backend or database | [`core/state-management.md`](https://github.com/amirbena/interview-journey/blob/main/core/state-management.md), [state schema](https://github.com/amirbena/interview-journey/blob/main/schemas/interview-journey-state.schema.md) |
| Schemas and outputs | Structured records and output templates | [`schemas/`](https://github.com/amirbena/interview-journey/tree/main/schemas), [`core/output-contracts.md`](https://github.com/amirbena/interview-journey/blob/main/core/output-contracts.md), [`outputs/`](https://github.com/amirbena/interview-journey/tree/main/outputs) |
| The Skill | One Skill, shared by Claude, Codex, ChatGPT, Cursor, and other agents | [`skills/interview-journey/`](https://github.com/amirbena/interview-journey/tree/main/skills/interview-journey) |
| Claude surfaces | Claude Project, Skill ZIP, external kit, plugin | [`claude/`](https://github.com/amirbena/interview-journey/tree/main/claude), [`.claude-plugin/`](https://github.com/amirbena/interview-journey/tree/main/.claude-plugin) |
| ChatGPT surfaces | ChatGPT Plugin and deprecated Custom GPT | [`chatgpt/`](https://github.com/amirbena/interview-journey/tree/main/chatgpt) |
| Packaging rules | How packages must be built and what they may contain | [`policies/packaging-rules.md`](https://github.com/amirbena/interview-journey/blob/main/policies/packaging-rules.md), [`docs/packaging.md`](https://github.com/amirbena/interview-journey/blob/main/docs/packaging.md) |

## Boundaries

No application backend, database, external API, ChatGPT Action, MCP server, or background automation; it works only from information you provide. See [`core/scope-and-non-goals.md`](https://github.com/amirbena/interview-journey/blob/main/core/scope-and-non-goals.md) and the Limitations and Privacy sections of [`docs/architecture.md`](https://github.com/amirbena/interview-journey/blob/main/docs/architecture.md).

## Related

- Repository layout and path stability: [`docs/architecture.md`](https://github.com/amirbena/interview-journey/blob/main/docs/architecture.md#repository-structure), [README repository map](https://github.com/amirbena/interview-journey/blob/main/README.md#5-repository-map)
- Find any concern's owning file: [Canonical source map](Canonical-Source-Map)
- Find a capability by stage: [Which capability do I need?](Which-Capability-Do-I-Need)
