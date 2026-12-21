# AF-ARAG-AICO

**AgentFlow Adaptive RAG for the AI Conflict Observatory**

Adaptive construction of evidence-linked retrieval-augmented generation (RAG) corpora for AI conflictology using multi-agent technologies.

AF-ARAG-AICO is a research-stage, prompt-driven specialization of AF-ARAG (AgentFlow Adaptive RAG), building on the AgentFlow and HAAG methodologies. It iteratively improves both a domain-specific corpus and the master prompt that constructs it.
![AF-ARAG-AICO 1.0 — Framework overview](PIC/ris1.png)

## Repository contents

| File | Purpose |
|---|---|
| [FRAMEWORK.md](FRAMEWORK.md) | Methodological specification, ontology, formal change metrics, agent roles, quality gates, checkpoints and pilot results |
| [MASTER_PROMPT.md](MASTER_PROMPT.md) | Self-contained English operational prompt, with default AICO query, search plan, source catalog, data contract, orchestration and prompt evolution |
| [RESULT_UA.md](RESULT_UA.md) | Ukrainian-language pilot corpus: 84 case profiles and 143 source records |
| [AICO_CORPUS_EN.md](AICO_CORPUS_EN.md) | English-language pilot corpus: 105 source-linked records |

## Research Results

[Ukrainian-language corpus of documents on AI conflictology](RESULT_UA.md) — a collection of 84 case profiles and 143 source records, compiled using the AF-ARAG-AICO framework.

[English-language extended corpus on AI conflictology](AICO_CORPUS_EN.md) — 105 source-linked records, compiled using the AF-ARAG-AICO framework.

## Quick start

1. Read the framework and provide the master prompt to an LLM or multi-agent environment with authorized search tools.
2. Set the date window, execution budget, languages and baseline package, if available. Keep the publication cutoff fixed during a stability experiment.
3. Execute INITIAL (no baseline) or HYBRID (existing baseline with gaps), using the agent roles and HAAG checkpoints.
4. Preserve the complete corpus and report. Review the proposed patch before the next iteration.
5. Repeat until two complete consecutive stable rounds on the same prompt version, including a reserved control search, meet the configured quality gates and the default threshold of five changed records.
6. Freeze the tested prompt; monitor future publications separately and reopen on justified changes.

The default primary query is:

> Collect online news reports concerning AI conflictology, specifically wars between AI systems, AI–AI conflicts, self-initiated AI–human conflicts, and competition among different AI systems.

The search also uses academic and official records for verification and context. The Ukrainian source contour includes UKR.NET and original publishers. A consolidated discovery record is not treated as a new evidence family.

## Architecture

```mermaid
flowchart LR
    A["User query + baseline"] --> B["Search agents"]
    B --> C["Verify and reconcile"]
    C --> D["Versioned corpus"]
    D --> E["Quality and delta"]
    E --> F{"Stable?"}
    F -->|No| G["Meta-agent patch"]
    G --> B
    F -->|Yes, control passed| H["Freeze prompt"]
```

The stabilization metric is the maximum of the volume and composition changes for active documents and accepted core cases. Composition change includes additions, removals and substantive revisions of shared stable IDs. Coverage, provenance, integrity and quality gates prevent false convergence caused by inadequate search.

## Multi-agent architecture

![AF-ARAG-AICO 1.0 — Agent interaction architecture](PIC/ris2.png)

## Preliminary evidence

Earlier AICO pilot registries (20 December 2026):

| Registry | AICO 1.0 | AICO 1.1 |
|---|---:|---:|
| Case profiles, all statuses | 42 | 84 |
| Sources | 72 | 143 |
| Claims | 84 | 178 |
| Chunks | 198 | 321 |

The working source registry changed by at least 71 IDs. Stabilization was not achieved or demonstrated. The second run did not complete its full planned query budget. These counts do not establish independent verification, controlled performance improvement or an exact active-set delta.

## Execution and reproducibility

This repository contains a methodology and instructions, not an executable standalone software service. Web research requires actual authorized tools; true agent orchestration, structured storage, indexing and metric calculation require corresponding runtime capabilities. The prompt explicitly forbids inventing these actions or their results.

The derived pilot corpus outputs, [RESULT_UA.md](RESULT_UA.md) and [AICO_CORPUS_EN.md](AICO_CORPUS_EN.md), are included in this package. Other raw pilot data, personal records, third-party full texts and vector indexes are not included. Use the output contract in the master prompt for new runs. Preserve sources and prior versions; use lawful summaries and links.

## Version and research status

- Framework: 1.0, English consolidated operational draft.
- Master prompt: 1.0 under the new AF-ARAG-AICO designation, inheriting AICO 1.1 and the proposed adaptive stabilization extension.
- Date: 2026-12-20.
- Status: preliminary research methodology; further independent and controlled evaluation required.

© 2026 Dmytro Lande.
