# CLARITY — FDA Review Skills (v3.0.0)

Per-domain Claude skills. Agent loads **orchestrator + one domain at a time** — small context, less hallucination.

## New in v3.0.0
- **Cumulative phase flow:** data flows Pre-clinical → P1 → P2 → P3 → **P4** (as applicable); each phase carries forward prior findings and adds only what's new.
- **Phase 4** post-marketing rows added (marked `Not applicable` when absent).
- **References inline** at the bottom of the same output table (no separate sheet).
- **Evalbench step:** computes a dataset-level **Overall Confidence (95% CI)**.
- **Token-efficient** compact skill files.

## Use
1. Load `00_orchestrator/SKILL.md`. 2. Provide Asset · Phase · Domain(s).
3. Loop: orchestrator + one domain → run phase flow → collect → unload → next.
4. After all domains, run **evalbench** for the overall CI.

## Two-signal confidence
Each element: `Finding · Source(s) [clickable] · Evidence Directness 10–100% · Inference Strength 10–100% · Rationale`. Signals never merged (e.g., "approval implies validation" → Directness ~30% / Inference ~85%).

## Evalbench (overall CI)
Per element `c = Directness × Inference`; dataset **95% CI = c̄ ± 1.96·s/√n** (clamped 0–100%), excluding `Not found`/`Do not generate`; returns a reliability verdict vs. the held-out benchmark.

## Sources (Paperclip MCP)
| Data | Sources |
|---|---|
| Pre-clinical | PubMed, arXiv |
| Clinical (P1–4) | clinicaltrials.gov, intl registries, FDA + PubMed, arXiv |

## Phase × Domain activation (cumulative)
✅ = produces output · — = `Do not generate`

| Domain | Pre-clin | P1 | P2 | P3 | P4 |
|---|:--:|:--:|:--:|:--:|:--:|
| Disease Context & Mechanism | ✅ | ✅ | ✅ | ✅ | ✅ |
| Trial Design | — | ✅ | ✅ | ✅ | ✅ |
| Acute Safety & Tolerability | ✅ | ✅ | ✅ | ✅ | ✅ |
| Long-Term Genetic Risk | — | — | ✅ | ✅ | ✅ |
| Biodistribution & Pharmacology | — | ✅ | ✅ | ✅ | ✅ |
| Immunogenicity & Special Populations | — | ✅ | ✅ | ✅ | ✅ |
| Product Quality & CMC | ✅ | ✅ | ✅ | ✅ | ✅ |
| Trial Integrity, Governance & Operational Infrastructure | — | ✅ | ✅ | ✅ | ✅ |
| Benefit–Risk & Postmarketing Controls | — | — | — | ✅ | ✅ |

## Guardrails
No hallucination · cumulative phase flow · two signals never collapsed · Paperclip-only · public-only · clickable sources mandatory · one asset at a time · no cross-domain bleed · evalbench CI last.

---
CLARITY · Track A "AI Scientist" · Track B meta-analysis · v3.0.0
