# AI Spec-Driven Workflow

Four AI skills that turn a rough idea into build-ready work: **intent, spec, features, stories**. Each stage is a separate skill, and a person approves every document before the next stage can run.

## The flow

```mermaid
flowchart LR
    N[Rough notes] --> I[create-intent]
    I --> I1[Intent]
    I1 -->|human approves| S[create-spec]
    S --> S1[Spec]
    S1 -->|human approves| F[create-features]
    F --> F1[Features]
    F1 -->|human approves| T[create-stories]
    T --> T1[Stories]
```

## Approval gate

Every document starts with a header:

```
status: draft
approved_by:
approved_date:
```

- A skill reads the document it is built from and **refuses to run** unless `status` is `approved` and `approved_by` is filled in.
- No skill ever approves anything. A person edits the header, saves, and then runs the next skill.
- Every document points back to its source (`source_intent`, `source_spec`, `source_feature`), so the chain can be traced.

## Traceability

`INT-001` → `SPEC-001` (REQ-n, NFR-n) → `FEAT-00n` → `STORY-00n`

Each skill ends with a self-check. For example, the features skill confirms that every requirement is covered by at least one feature, and the stories skill confirms that every acceptance criterion of the feature is covered by a story and that no scope was added.

## Folders

| Folder | Contents |
|---|---|
| `templates/` | The four base templates: intent, spec, feature, story |
| `skills/` | The four skills: `create-intent`, `create-spec`, `create-features`, `create-stories` |
| `example-onboarding-portal/` | One worked example, with the intent, spec, features and stories for a fictional customer onboarding portal |

Each new intent gets its own folder next to the example.

## How to run a skill

Name the skill and the input file in a plain sentence, for example:

> Run the create-spec skill on `02-requirements-and-delivery/ai-spec-driven-workflow/example-onboarding-portal/01-intent.md`

The skill reads the input, checks the approval gate, and writes the next document as a draft. Review it, edit it if needed, approve it by editing the header, and move to the next stage.

## About the example

The example is fictional. In it, the intent and spec are approved, six features exist, and two of them (FEAT-001 and FEAT-002) are approved and have stories. The other four features are deliberately left as drafts to show the gate: no stories are created until a person approves them.
