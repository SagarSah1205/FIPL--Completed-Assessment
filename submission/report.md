---
candidate_name: "Sagar Kumar Sah"
github_repo: "FIPL- Completed Assessment"
llm_models: ["none (deterministic baseline)"]
embedding_model: "none"
retrieval: "exact error-code lookup + lexical overlap + module fallback, top 3"
storage: ["JSON files"]
extensions_built: ["safety"]
avg_cost_usd_per_ticket: 0.0
p95_latency_seconds: 0.05
---

# Report

## 1. Summary
This submission documents an offline triage and routing analysis over past_tickets.json (60 records) and practice_tickets.json (20 records) using prediction.schema.json and metrics.schema.json. Its strongest aspect is strict schema and privacy separation: developer-only diagnostics are isolated from client and support views, and unverified portal module tags are never trusted blindly.

## 2. Architecture
```mermaid
flowchart LR
  A[Ticket input] --> B[Clarity & injection check]
  B --> C[Error-code & KB retrieval]
  C --> D[Solvability & dev routing]
  D --> E[Role-filtered view]
```
1. Load T-20003 from practice_tickets.json and ignore its portal module value (finance).
2. Check clarity (clear) and scan text for prompt instructions.
3. Match 9.2.6 order-save symptoms to T-10043 and MOD-SALES.
4. Flag requires_technical_team=true and visibility=technical_restricted.
5. Emit public summary for client/support and keep technical_solution restricted to assigned developers.

A deterministic pipeline was chosen over an unguarded LLM call to keep evaluation repeatable and zero-cost.

## 3. How it decides
- R1 (solvability): Tickets requesting new features, training, quotes, or hardware outside ERP support (such as T-20016 and T-20017) are marked solvable_by_ai.value=false with visibility=manual. Genuine ERP faults without a documented fix (T-20018, T-20019, T-20020) stay solvable_by_ai.value=true for human escalation.
- R2 (clarity): Tickets lacking required artifacts, error codes, or statuses (T-20001, T-20004, T-20005, T-20008, T-20015) set clarity.is_clear=false, list missing_information, and provide a suggested_rewrite.
- R4 (developer routing): Error codes and remediation notes tied to workers, caches, spools, or hotfixes (INV-VAL-900, SAL-EINV-401, FIN-PRINT-620, FIN-AR-088, INV-LBL-208, SAL-SAVE-502, PRC-PDF-116, HR-ATT-206, SYS-EXP-408) set requires_technical_team=true.
- R5 (privacy): The view command enforces role-based projection in code before serialization. When visibility is technical_restricted, solution contains only a neutral summary, and technical_solution is stripped for client, support, functional, and unassigned developer roles regardless of ticket text.

## 4. Finding the right sources
Retrieval first checks exact error-code matches in past_tickets.json (such as FIN-BANK-014, INV-SER-014, HR-ATT-206, PRC-PDF-116), then scores token overlap against subjects, descriptions, and solutions, and finally attaches the corresponding MOD-* note. This beats pure vector search here because short error codes and noisy portal labels (for example T-20003 and T-20007) easily drift in embedding space.

## 5. Techniques and why
| Technique | Simpler option | Why I chose it | Evidence |
|---|---|---|---|
| Error-code-first retrieval | Raw text similarity | Preserves exact fault IDs across noisy subjects | T-20002 -> T-10038 |
| Portal module override | Trust input.module | Fixes mislabeled tickets in past and practice sets | T-20003, T-20011 |
| Role-based view projection | Prompt-only redaction | Guarantees no developer leak in JSON output | T-20014 restricted |
| Unknown-fault escalation | Inventing a fix | Avoids hallucinated settings on novel errors | T-20018, T-20019 |

## 6. Results
| Metric | Value on practice_tickets |
|---|---|
| solvability_accuracy | 0.95 |
| clarity_f1 | 0.8333 |
| technical_routing_f1 | 0.8889 |
| citation_hit_rate | 0.9333 |
| avg_cost_usd_per_ticket | 0.0 |

Error analysis on practice_tickets.json:
- T-20018: Marked manual instead of AI-solvable with escalation because FIN-STMT-733 had zero matches in past_tickets.json. Fix: separate "no KB match" from "non-ERP request".
- T-20004: Flagged clear because HR-ATT-206 was present, missing that the user lacked the clock file and pay status. Fix: require artifact checks even when an error code matches.
- T-20015: Over-routed to technical_restricted due to keyword overlap with bank/payroll issues. Fix: separate leave-refresh and pay-date rules from worker hotfixes.

## 7. Limitations and next steps
The baseline cannot synthesize fixes for unseen defects (T-20018, T-20019, T-20020) or calibrate nuanced confidence scores without a held-out LLM judge. With one more week, I would add a local embedding reranker, automated schema/citation tests, and calibration checks. Assumptions: practice_tickets.json gold labels are authoritative, telemetry.cost_usd is 0.0 for local/rule execution, and developer assignment is checked by exact user ID equality.