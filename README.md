# LEAP AI Execution System

Compile natural-language requests into reusable XML, then run the saved file in a fresh Codex chat on Linux or Windows.

Inspired by **Chris Mercer’s [LEAP design pattern](https://github.com/tomi-mercer/leap-design-pattern)** (Logically Engineered Automatable Prompts).

**Who it helps**

People who repeat a task across chats or share a reviewed set of instructions with a teammate.

## Why it matters

Retyping a request can lose a correction, change who does the work or turn a suggestion into a requirement.

LEAP asks about material gaps and uses independent AI sessions to check the instructions against your intent. You can inspect the XML before you authorize a run.

## Quick start

Use Python 3.10 or later and the Codex CLI signed in to your own account. Codex needs permission to run local Python, write files and reach the model.

1. Open [AGENTS.md](LEAP/AGENTS.md) and select **Download raw file**. Save it in a folder named `LEAP`. Keep the filename unchanged.
2. Open that folder in Codex. Enter `Compile: Write a two-line library sign. First line exactly 'Quiet upstairs' and second line exactly 'Calls downstairs'. No heading. Do not publish.`
3. Answer any clarification questions. When LEAP reports `COMPILE_RELEASED`, save the XML file.
4. Open a fresh Codex chat in the same folder, attach the saved XML and type `Run`. Repeat this step to reuse it.

**Expected result**

Compile stops after releasing the portable XML. Run creates a text file with the two requested lines and a separate receipt. Each successful run saves a new result.

```text
Quiet upstairs
Calls downstairs
```

## Limits

The XML preserves the specification. Open-ended wording can vary. Integrity checks detect changes but cannot prove who created a file. Review unfamiliar XML before running it.

## Help

See the [quick start](QUICK_START.md) for file locations, verification and help with a held run.

## Earlier builds and evidence

The [single-file folder build](LEAP/) combines Compile and Run in Codex. The historical projects below used separate runtimes and receipts. Their evidence covers those versions only.

- [Compiler Final Build (2026-11-02)](archive/compiler/final-2026-11-02/README.md) · [Runner source](archive/runner/source/) · [Architecture](archive/docs/ARCHITECTURE.md) · [Project setup](archive/docs/SETUP.md)
- [Verified Cases 1–3](archive/evidence/cases-1-3/README.md) · [Verification limits](archive/docs/VERIFICATION.md). The grant example illustrates an approval requirement. It authorizes no payments.
- [Case 4 reconciliation API](archive/case4/README.md) · [release HOLD](archive/case4/reconciliation-api/evidence/RELEASE_READINESS.md) · [CI results](https://github.com/jpet121/LEAP-AI-Execution-System/actions/workflows/case4-reconciliation-api.yml)

The earlier offline wheelhouse and original runtime archives are **not stored in this Git tree**. See [release availability](archive/releases/README.md) and [project settings limitations](archive/docs/PROJECT_SETTINGS_GAP.md).

## Origins

LEAP is the portfolio-facing name; the runtime is internally called **Prompt Forge**. Chris Mercer originated the [L.E.A.P. design pattern](https://github.com/tomi-mercer/leap-design-pattern) and the NITWYT ecosystem inspired this project. This is an independently developed Compiler/Runner engineering system, **not an official upstream LEAP or NITWYT release**. The owner directed design and testing and used AI-assisted coding/review. Attribution is not a claim that the upstream code was copied or that this project carries upstream endorsement.

**License:** Source-visible portfolio without a general first-party open-source license; see [licensing notice](LICENSE-NOTE.md) and [third-party notices](archive/THIRD_PARTY_NOTICES.md). Third-party bundled wheels carry their own terms. Do not mistake repository visibility for permission to reuse code.
