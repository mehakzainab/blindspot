# Blind Spot AI — Live Evaluation

**Date:** 29 December 2026 (Pakistan time)  
**Deployment:** https://blindspot-bay.vercel.app  
**Backend:** https://blindspot-production-976372fa.up.railway.app  
**Model:** `openai/gpt-oss-120b` via Groq (verified in deployed analysis metadata)  
**Dataset:** `Blindspot_AI_Test_Proposal.txt`, a fictional 90-day workplace wellness proposal with intentional gaps in budget, privacy, measurement, inclusion and implementation. The document contains 4,311 extracted characters. Keep the test fixture alongside this evaluation when submitting it.

## Observed test cases

The checks below are observations from live testing across the deployment troubleshooting and the final RAG-enabled run. Expected outputs are assessed against the provided fictional proposal or the relevant UI behavior. Several cases use different assertions from the same analysis or debate, not separate model calls. No fabricated test results are included.

| ID | Test case | Expected output / acceptance criterion | Actual result | Result |
|---|---|---|---|---|
| T01 | Backend health endpoint | API reachable and reports healthy status | Returned `{"status":"ok"}` during deployment testing | PASS |
| T02 | Open production frontend | Loads without login or deployment error | Vercel document intake screen displayed | PASS |
| T03 | Upload valid TXT proposal | Document accepted and marked processed | Uploaded successfully; generated a document ID | PASS |
| T04 | Text extraction | Full sample normalized into one block, 4,311 characters | UI showed one content block and 4,311 characters | PASS |
| T05 | Open existing document by ID | Previously processed document loads | After Vercel configuration fix, existing test document displayed correctly | PASS |
| T06 | Run single-pass analysis | Structured findings rather than a generic summary | Analysis completed; risks, assumptions and other review categories shown | PASS |
| T07 | RAG configuration | Analysis indicates RAG grounding | UI displayed `RAG grounded` | PASS |
| T08 | Unsupported benefit assumptions | Identify unvalidated 20% absenteeism and 15% productivity projections | Analysis flagged the projections as unvalidated and recommended independent validation | PASS |
| T09 | Data privacy | Identify absent retention/access/deletion policies and security review | Analysis flagged inadequate privacy safeguards as critical | PASS |
| T10 | Missing budget cost categories | Identify taxes, equipment maintenance, staff time and renewal costs omitted | Analysis explicitly identified all four omitted cost categories | PASS |
| T11 | Weak evaluation design | Flag absence of a baseline, control group and productivity metric | Analysis identified missing baseline/control group and recommended rigorous measures | PASS |
| T12 | Six-agent debate | Optimist, Skeptic, Security, Financial, Ethics and Legal all return results | All six specialist statuses were `succeeded`; no rate-limit error displayed | PASS |
| T13 | Moderator synthesis | Reconcile panel agreement, disagreement and final blind spots | Moderator displayed agreements, disagreements and final blind spots; debate completed in roughly 2 minutes | PASS |
| T14 | Knowledge graph | Render typed findings and source-related relationships | Graph displayed 146 nodes and 224 relationships for the test document | PASS |
| T15 | Version history | Current document appears as version 1 | Versions displayed V1 and the correct document ID | PASS |
| T16 | Grounded chat: “How many days is the proposed wellness pilot intended to last?” | Answer 90 days with a document source | “The pilot is intended to run for 90 days.” Source: Text 1 | PASS |
| T17 | Grounded chat: “What is the stated total budget, what is the sum of the five listed cost items, and is there a discrepancy? Please cite the document evidence.” | Stated PKR 950,000; line items total PKR 1,050,000 (600,000 + 180,000 + 120,000 + 80,000 + 70,000); discrepancy PKR 100,000; cite document | App displayed “The AI service returned an invalid response. Please try again.” No answer returned | FAIL |

## Summary

- Passed: **16** / 17
- Failed: **1** / 17
- Observed check pass rate: **94.1%** (16 ÷ 17), not an estimated general model accuracy rate.
- Rate-limit errors observed during the final debate: none. This does not establish that many concurrent users or repeated daily runs will remain within quota.
- Primary issue: structured AI response reliability for a complex numerical follow-up. The simpler grounded question succeeded afterward. Next: inspect backend logs, add safe structured recovery and deterministic arithmetic checks.

## Additional cases to test (not yet executed)

| Test | Expected result | Status |
|---|---|---|
| Upload explicitly revised V2 with a corrected budget | Linked V2 and semantic comparison of addressed/new risks | NOT RUN |
| Ask about a fact absent from the document | State insufficient evidence instead of inventing an answer | NOT RUN |
| Upload unsupported file extension or oversized file | Safe validation error | NOT RUN |
| Upload representative PDF, DOCX, PPTX and image | Correct extraction or explicit supported vision configuration | NOT RUN |
| Multiple users, simultaneous requests and quota exhaustion | Appropriate access boundaries and rate/usage protection | NOT RUN; app lacks authentication |
| Backend and frontend automated suites | Pytest and Vitest suites complete without failures | NOT RUN in this live evaluation |

## Reproduction

1. Open the deployed frontend or run the project locally per the README.
2. Upload the fictional `Blindspot_AI_Test_Proposal.txt` (do not upload confidential data).
3. Confirm processed status and document content.
4. Run analysis once, then one agent debate; allow roughly two minutes for the sequential debate.
5. Open Graph and Versions; examine the results.
6. Ask the two chat questions above. Record your own observed answers or failures; LLM output can change across runs.

Keep screenshots of key results for the submission and do not expose API credentials. Recorded results describe one project's observed test runs, not exhaustive validation or a guarantee of deterministic LLM quality.
