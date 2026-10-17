# Architecture: what the Skill does and how it works

A guided tour of Interview Journey from the inside. It explains the moving parts and how a request flows through them. It does not define any rule: every section links to the file that does, and where this page and a repository file differ, the repository file wins. Repository-level layout (directories, packaging) is in [`docs/architecture.md`](https://github.com/amirbena/interview-journey/blob/main/docs/architecture.md).

## What the Skill does

It turns **your target role, your real resume, and your current interview stage** into focused preparation: role and fit analysis, a preparation plan, likely questions, coding, system design and behavioral practice, mock interviews, answer coaching, post-interview debriefs, and offer and negotiation preparation. See [[Capabilities]].

Three properties shape the whole design:

- **Evidence first.** It works only from what you provide and never invents experience, recruiter statements, feedback, or process details.
- **Minimum necessary work.** Each request runs only the frameworks it needs and reuses valid earlier work.
- **No hidden infrastructure.** No backend, database, MCP server, or background automation. State lives in your conversation and files.

## One request, end to end

```mermaid
flowchart TD
    U["<b>Your request</b><br/>plus what you provided: JD, resume,<br/>notes, saved state"]
    C["<b>1. Read active context</b><br/>reuse what exists, never invent"]
    O["<b>2. Identify the objective</b><br/>master orchestrator, Framework 15"]
    M{"<b>3. Operating mode</b>"}
    F["Full journey<br/>ordered pipeline"]
    X["Focused task<br/>minimum frameworks"]
    R["Resume<br/>continue from valid state"]
    S["<b>4. Skip what is already done</b><br/>valid, non-stale outputs are reused"]
    L["<b>5. Load only needed references</b><br/>progressive loading"]
    E["<b>6. Run the frameworks</b><br/>claims labelled by evidence"]
    Q["<b>7. Quality gates</b>"]
    OUT["<b>8. Return only what you asked for</b><br/>Quick, Standard, or Professional depth"]
    U --> C --> O --> M
    M --> F
    M --> X
    M --> R
    F --> S
    X --> S
    R --> S
    S --> L --> E --> Q --> OUT
```

| Step | What happens | Defined in |
| --- | --- | --- |
| 1. Read active context | Uses the conversation, uploaded resume or JD, saved state, and your latest corrections. Does not claim context it was not given. | [`core/context-priority.md`](https://github.com/amirbena/interview-journey/blob/main/core/context-priority.md) |
| 2. Identify the objective | The orchestrator decides which frameworks run, in what order, what can be reused, and what is missing. | [Framework 15](https://github.com/amirbena/interview-journey/blob/main/frameworks/15-interview-journey-intelligence-framework.md), [`core/orchestration-policy.md`](https://github.com/amirbena/interview-journey/blob/main/core/orchestration-policy.md) |
| 3. Pick the mode | Full, Focused (the default), or Resume. | [`core/workflow.md`](https://github.com/amirbena/interview-journey/blob/main/core/workflow.md) |
| 4. Skip finished work | A stage whose valid output exists is reused, not redone. Ask a question only if the answer changes the preparation. | [`core/orchestration-policy.md`](https://github.com/amirbena/interview-journey/blob/main/core/orchestration-policy.md) |
| 5. Load references | The Skill loads only the reference files the request needs, not all of them. | [`SKILL.md`](https://github.com/amirbena/interview-journey/blob/main/skills/interview-journey/SKILL.md) |
| 6. Run frameworks | Applies each framework and keeps evidence states explicit. | [`frameworks/`](https://github.com/amirbena/interview-journey/tree/main/frameworks), [`core/evidence-policy.md`](https://github.com/amirbena/interview-journey/blob/main/core/evidence-policy.md) |
| 7. Quality gates | Checks each output against its framework's validation checklist. | [`core/quality-gates.md`](https://github.com/amirbena/interview-journey/blob/main/core/quality-gates.md) |
| 8. Return the output | Only the requested output, in its canonical shape. | [`core/output-contracts.md`](https://github.com/amirbena/interview-journey/blob/main/core/output-contracts.md), [`outputs/`](https://github.com/amirbena/interview-journey/tree/main/outputs) |

## Three operating modes

| Mode | When | What it does |
| --- | --- | --- |
| **Full Interview Journey** | You want an end-to-end preparation pass | Runs the ordered pipeline below, skipping any stage already satisfied |
| **Focused Task** (default) | Most requests: "analyze this role", "prep my system design round", "review this answer" | Enters only the frameworks that request needs |
| **Resume Interview Journey** | You return with saved state | Continues from the latest valid state in the active context; if none is visible it starts fresh instead of pretending to remember |

Sources: [`workflows/full-interview-journey.md`](https://github.com/amirbena/interview-journey/blob/main/workflows/full-interview-journey.md), [`workflows/focused-task-routing.md`](https://github.com/amirbena/interview-journey/blob/main/workflows/focused-task-routing.md), [`workflows/resume-interview-journey.md`](https://github.com/amirbena/interview-journey/blob/main/workflows/resume-interview-journey.md).

## The framework pipeline

Fifteen frameworks: 01–14 are specialised modules with one responsibility each, and 15 is the orchestrator that decides how they work together.

```mermaid
flowchart LR
    subgraph U["Understand"]
        F01["01 Role"] --> F02["02 Resume"] --> F03["03 Stage"]
    end
    subgraph A["Assess"]
        F04["04 Fit and gaps"] --> F05["05 Interview intelligence"]
    end
    subgraph P["Plan"]
        F06["06 Strategy"] --> F07["07 Questions"] --> F08["08 Hypotheses"]
    end
    subgraph X["Execute"]
        F09["09 Coding"]
        F10["10 System design"]
        F11["11 Behavioral"]
        F12["12 Mock interview"]
    end
    subgraph L["Coach and learn"]
        F13["13 Answer coaching"] --> F14["14 Debrief"]
    end
    U --> A --> P --> X --> L
    F14 -.->|"new evidence"| F05
```

A focused request takes a shortcut through this pipeline. For example, a coding round runs 01, 02, 03, 04, 06, then 09; answer review runs only 13; a debrief runs only 14. The full routing table is canonical in [`core/orchestration-policy.md`](https://github.com/amirbena/interview-journey/blob/main/core/orchestration-policy.md), and framework responsibilities are in the [Framework model](https://github.com/amirbena/interview-journey/blob/main/docs/architecture.md#framework-model). Offer and negotiation preparation is a focused workflow with its own contract: [`core/offer-negotiation-preparation.md`](https://github.com/amirbena/interview-journey/blob/main/core/offer-negotiation-preparation.md).

## Evidence and trust

Every material claim is one of: **confirmed** (from something you provided), a **reasonable inference**, **public research** (unverified or corroborated), **general interview guidance**, or **unknown**. Uncertainty stays visible where it matters, and unknown beats guessing. The Skill never invents candidate experience, recruiter statements, previous questions, interviewer details, or company facts.

When sources disagree, it follows a fixed priority, roughly: **your latest statement, then confirmed interview-specific evidence, then the current stage, then role analysis, then resume analysis, then corroborated public research, then unverified research, then general knowledge**. Contradictions are preserved, not silently resolved.

Sources: [`core/evidence-policy.md`](https://github.com/amirbena/interview-journey/blob/main/core/evidence-policy.md), [`core/context-priority.md`](https://github.com/amirbena/interview-journey/blob/main/core/context-priority.md), [`core/accuracy-policy.md`](https://github.com/amirbena/interview-journey/blob/main/core/accuracy-policy.md), [public research evidence schema](https://github.com/amirbena/interview-journey/blob/main/schemas/public-research-evidence.schema.md).

## State: a record, not storage

The Interview Journey State is a **logical record** of what is known so far: target role, role and resume analysis, current stage, fit and gaps, predictions, practice results, debrief findings, next actions, and freshness. It separates confirmed facts, your own observations, inferences, open questions, and outdated intelligence.

It lives only in your conversation or files. The Skill does not promise cross-chat memory and does not store anything itself. When new evidence changes an earlier conclusion, that conclusion is updated or marked stale, not silently kept.

Sources: [`core/state-management.md`](https://github.com/amirbena/interview-journey/blob/main/core/state-management.md), [`schemas/interview-journey-state.schema.md`](https://github.com/amirbena/interview-journey/blob/main/schemas/interview-journey-state.schema.md), [state template](https://github.com/amirbena/interview-journey/blob/main/outputs/interview-journey-state-template.md).

## Interview modes keep roles separate

The execution frameworks (coding, system design, behavioral, mock) run in one of five modes: **Guided Practice**, **Interview Simulation**, **Coaching Interview**, **Full Explanation**, or **Solution / Answer Review**. The Skill is never interviewer and tutor at the same time unless you pick Coaching Interview, and it does not reveal future mock-interview questions. **Natural Answer Mode** is separate: opt-in, off by default, and it changes only how an answer is worded, never its correctness or evidence rules.

Sources: [`core/workflow.md`](https://github.com/amirbena/interview-journey/blob/main/core/workflow.md#interview-mode-boundaries), [`docs/natural-answer-mode.md`](https://github.com/amirbena/interview-journey/blob/main/docs/natural-answer-mode.md).

## How the Skill is organised

```mermaid
flowchart TD
    M["<b>Methodology</b> (canonical, platform-independent)<br/>core · frameworks · workflows · schemas · outputs"]
    S["<b>The Skill</b><br/>SKILL.md = router<br/>references/ = adapted methodology<br/>templates/ = output shapes"]
    C["<b>claude/</b><br/>Project · external kit"]
    G["<b>chatgpt/</b><br/>Plugin sources · Custom GPT (deprecated)"]
    P["<b>scripts/</b><br/>package builds to dist/"]
    M --> S
    M --> C
    M --> G
    S --> P
    C --> P
    G --> P
```

- **`SKILL.md` is a router.** It defines what is in scope, how to pick references, and what the Skill must not do. Field lists, rules, and output shapes live in the references and templates, which adapt the canonical methodology and must not drift from it.
- **One Skill, many surfaces.** Claude, Codex, Cursor, and the ChatGPT Plugin consume the same Skill. Platform folders only package and adapt; they never redefine rules, scoring, or enums.
- **Self-contained.** Nothing else needs to be installed. Job discovery, recruiter outreach, and application tracking are out of scope.

Sources: [`skills/interview-journey/`](https://github.com/amirbena/interview-journey/tree/main/skills/interview-journey), [`policies/packaging-rules.md`](https://github.com/amirbena/interview-journey/blob/main/policies/packaging-rules.md), [`core/scope-and-non-goals.md`](https://github.com/amirbena/interview-journey/blob/main/core/scope-and-non-goals.md).

## What it will not do

It will not invent anything about you or the process, promise memory across chats, monitor recruiters or companies in the background, assume rejection reasons without evidence, or copy real candidate data into shared files. Full list: the "Explicit non-actions" section of [`SKILL.md`](https://github.com/amirbena/interview-journey/blob/main/skills/interview-journey/SKILL.md).

## Related

- Which capability fits your stage: [[Which capability do I need?|Which-Capability-Do-I-Need]]
- Every capability with its sources: [[Capabilities]]
- Owning file for any concern: [[Canonical source map|Canonical-Source-Map]]
