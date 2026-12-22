# CourtBazaar: handover report

**Prepared:** 2026-12-22 · **Prepared by:** Jaydeep Gavare (with Claude Code) · **Base:** `develop` @ `256f51c`
**Production:** not changed. Nothing is merged to `main` (which auto-deploys).

---

## 1. Status at handover
**Overall: about 88% complete.**
- **Instant Legal Help (the AI assistant) is functionally complete and tested.**
- What remains is mostly **verification and review**, not new building:
  - legal sign-off of the knowledge base;
  - 4 open review PRs;
  - 3 known AI-quality gaps (§5).
- The marketplace modules are built and covered by the automated suite.

Evidence:
| Check | Result (2026-12-22) |
|---|---|
| Backend pytest, `develop` | **1526 passed** |
| Backend pytest, fix branches | 1527 / 1528 / **1532 passed** (`fix/chat-upload-with-named-institution`, which includes the stacked fix) |
| Frontend Jest | **28 suites, 261 tests passed** |
| RAG eval, 50 original questions | 98% right document, 96% right provision, no superseded source |
| RAG eval, 71 questions (50 original + 21 new) | **94% right document, 92% right provision**, 2 wrong-institution citations, answer language **9/9**, **no superseded source cited** |
| Live-backend tests | 36 passed, 12 failed, 87 errors. All traced to outdated fixtures or a test-harness bug; **no application defect** (§6) |
| KB records with official-source evidence attached | 12/12 documented; **0/12 signed off** (§4) |

The percentage is a judgement, not a measurement. It weighs the working, tested code (high) against the open legal verification and the AI gaps in §5, which block a "complete" claim.

## 2. What was delivered
**Product (already on `develop` before finalization):**
- **Instant Legal Help:**
  - RAG over 12 approved rule sets, with provision-level citations, an answer card and a verifier;
  - grounding guards and a prompt-injection guard;
  - streaming;
  - Layman/Lawyer modes; Auto/English/Hindi/Hinglish;
  - uploads (PDF/DOCX), drafts with DOCX/PDF download, matters, chat history, usage caps.
- **Marketplace:** hearing requests, Proxy Counsel matching, availability, leads, Razorpay payments and escrow, refunds, settlements, notifications, admin, DPDP account deletion.
- **CI** (tests on PRs), **CD** (deploy on `main`) and a post-deploy check.

**Finalization work (this handover):**
| Item | Where |
|---|---|
| "Not found" replies use the Master Prompt §2 text verbatim | `fix/chat-not-found-master-prompt-wording` |
| Out-of-scope refusal for general questions **not adopted**; harmless general questions keep normal answers (the product decision of 2026-09-29) | same branch (decision recorded) |
| Fix: an uploaded file analysed by a rules check was told "analysis not available" and labelled "coming soon" | `fix/chat-upload-document-analysis-note` |
| Fix: a file was ignored when the question named the rules ("check my agreement against the DIAC rules") | `fix/chat-upload-with-named-institution` |
| Eval set 50 → 71 questions (Hindi, Hinglish, Lawyer, Layman, general, not-in-KB); runner matches production routing | `test/eval-expansion` |
| README, AI architecture, API reference (212 operations), testing checklist, KB verification sheet, demo script, this report, finalization log | `docs/finalization` |

## 3. Final evaluation results (71 questions, 2026-12-22)
File: `backend/tests/eval/results/eval_all71_20261222.txt`.

| Source | Qs | Right doc | Right provision | Wrong inst. |
|---|---|---|---|---|
| Arbitration and Conciliation Act 1996 | 27 | 89% | 89% | 0 |
| DIAC Arbitration Proceedings 2023 | 3 | 100% | 100% | 0 |
| DIAC Internal Management 2012 | 2 | 100% | 50% | 0 |
| DIAC Costs & Fees 2018 | 3 | 100% | 100% | 1 |
| ICA Domestic 2024 | 4 | 100% | 100% | 0 |
| MCIA 2025 | 4 | 100% | 100% | 0 |
| SIAC 2025 | 5 | 100% | 100% | 0 |
| ICC Arbitration 2026 | 4 | 100% | 75% | 0 |
| ICC Mediation 2014 | 2 | 100% | 100% | 0 |
| LCIA 2020 | 3 | 100% | 100% | 0 |
| Cross-institution | 2 | 100% | 100% | 0 |
| Not in KB (should decline) | 8 | 88% | 88% | 1 |
| Harmless general (no KB citation) | 4 | 100% | 100% | 0 |
| **Total** | **71** | **94%** | **92%** | **2** |

- **Language:** 9/9 answers in the requested script (3 Hindi, 6 Hinglish).
  - **Routing in Hindi is weak:** 2 of 3 Hindi questions did not reach the KB.
  - All 3 Hinglish legal questions were answered and cited correctly.
- **Mode:**
  - Lawyer cases 3/3 correct.
  - Layman cases 2/3: one plain-language question did not reach the KB.
  - The other 59 cases ran in Layman mode.
- **Superseded documents:** never cited.
- **Tokens:** about 13.8k per question on average.

**Every failure investigated** (probe output in `eval_probe_failures_20261222.txt`):
| Question | What happened | Cause |
|---|---|---|
| DIAC panel of arbitrators (expects Rule 10) | Right document, citation with no rule number | DIAC file is OCR text; the rule label is not recovered. The same miss appeared in every run. |
| ICC: EA appointed if fees unpaid? (expects App. IV Art. 8) | Answer content correct ("not appointed … unless the Secretariat has received the requisite payment"), citation with no article number | Appendix citation labelling. It passed in the earlier 50-question run, so it is intermittent. |
| 2 Hindi Act questions (Sections 11, 34) | Answered from general knowledge, **no citation**. The Section 34 answer said "3 months from receipt": plausible, but not grounded. | Router saw no English Act name or legal term, so the route was `GENERAL` / `GENERAL_LEGAL`. The score check found no document. |
| Layman "won't agree on one arbitrator" (Section 11) | General-knowledge answer, no citation | Score check found no document: the score was below 0.85, and the term rule covers DIAC only. |
| Hinglish HKIAC (should decline) | **Answered with ICA Rule 57** | Score routing sent it to the ICA rules, and no code recognises institutions outside the KB. **This is a substantive wrong answer.** |

The scoring rules were not changed. The runner changes only add per-case mode and language, mirror production routing, and improve reporting.

## 4. Pending legal verification (must be done by a person)
See [KB_VERIFICATION_SHEET.md](KB_VERIFICATION_SHEET.md). In short:
- **0 of 12 records signed off.** `verification_status` is `pending`; `verified_by` and `verified_on` are empty.
- **Confirmed by official pages:** ICC Arbitration Rules 2026 (in force 1 June 2026), ICC Mediation Rules 2014.
- **Not reachable by tool:** ICA, SIAC and LCIA returned 403 or 525, and India Code moved domain. These need a browser check.
- **Unsupported date:** MCIA `effective_date` 2025-05-01. No evidence found in the file or online.
- **DIAC:**
  - the 2023 Rules' commencement date is "as approved by the Chief Justice": no date was found;
  - the DIAC website lists rule PDFs dated April 2026, which may be newer than the ingested OCR copy.
- **Not in the KB:** judgments (no case law at all), the Mediation Act 2023, the New York Convention.

## 5. Known limitations and open issues
**AI quality (open, in priority order):**
1. **Wrong-institution answer for institutions outside the KB** (the Hinglish HKIAC case).
   - Suggested fix: when a question names an arbitral institution that is not in the KB, return the not-found text.
   - Needs an agreed list of institutions, a regression test and an eval re-run.
2. **Hindi (Devanagari) and plain-language questions may bypass the KB.** They get uncited general-knowledge answers.
   - Suggested fix: Hindi Act and term aliases in routing, or a classifier.
   - Re-tune the `document_route` thresholds with the eval, then re-run it.
3. **Intermittent missing provision numbers.** Retrieval is correct. When both card attempts fail the evidence check, the plain fallback may name no rule: DIAC Rule 10 in 2 of 4 repeat runs, ICC App. IV Art. 8 in 0 of 4. Investigated; no safe local fix. Options: a third card attempt with the reason given, or a fallback prompt asking for provision numbers. Either needs a decision and an eval run.

**By design, but documented:**
- **Superseded copies** (2019 Act, 2022 ICA rules) are always filtered out of retrieval. This is intentional: code comments and tests say so, and the eval fails any superseded citation.
  - The metadata notes say "kept for historical questions", but no historical path exists.
  - **Safest correction:** keep the exclusion, and change the two notes to "retained for reference; never used for answers". Only build a separate, explicitly-flagged historical mode if Sir wants pre-2015 and pre-2021 questions answered.
- No case-law research; no analysis of documents that were not uploaded. Task prompts prevent invented content.
- Fixed replies (not-found, errors) are English only.
- Routing is rule-based (regex).
- OpenAI is the single provider; about 14k tokens per KB answer.

**Testing debt:**
- The live-backend suite is outdated. It needs a demo-seed fixture, current service-count expectations and a fix for its DB-name bug (§6).
- PyPDF2 is deprecated; a Jest worker does not exit cleanly.

## 6. Live-backend tests: analysis
Run against a throwaway local server, with messaging, payment and AI keys blanked and a throwaway database that was dropped afterwards.
- **92 of 99** failures and errors are logins to demo accounts that the code deliberately no longer seeds.
- **4** expect 44 or 48 services. The API now hides non-marketplace services (product change `ade9138`); the database holds 48.
- **2** need an approved vendor at Tis Hazari, which follows from the missing admin.
- **1** checks OTP records in the wrong database (the test process's renamed `DB_NAME`).

**No application defect identified.** The tests were neither deleted nor skipped; they stay behind the existing `CB_LIVE_BACKEND_TESTS=1` switch.

## 7. Git branches, commits and PRs
None merged. Proposed merge order into **`develop`** (not `main`):

| # | Branch | Commits | PR into |
|---|---|---|---|
| 1 | `fix/chat-not-found-master-prompt-wording` | `6792c48` | `develop` |
| 2 | `fix/chat-upload-document-analysis-note` | `eeb3a38` | `develop` |
| 3 | `fix/chat-upload-with-named-institution` | `7439a60` (on top of `eeb3a38`) | `develop`, after #2 (or retarget onto #2) |
| 4 | `test/eval-expansion` | `3c33675` | `develop` |
| 5 | `docs/finalization` | `ca665dc`, `f6634e8`, `deb0225` (+ the commit recording these hashes) | `develop` |

PR titles, descriptions and testing evidence are in [FINALIZATION_LOG.md](FINALIZATION_LOG.md#pr-preparation).

## 8. Production deployment readiness
**Not ready to deploy today.** The code is stable and tested, but these must happen first:
1. PRs 1–5 reviewed and merged into `develop`; CI green.
2. **KB legal sign-off,** or an explicit, recorded decision by Sir to launch with an unverified KB plus a visible notice.
3. **A decision on open issue §5.1** (wrong-institution answers): fix it before launch, or accept the risk.
4. The pre-production checklist in [TESTING_CHECKLIST.md §G](TESTING_CHECKLIST.md):
   - secrets, live Razorpay keys, `CORS_ORIGINS`;
   - vector store `--dry-run`;
   - MongoDB backup, rollback plan;
   - OpenAI billing limits;
   - no demo accounts.
5. **Explicit approval** from Sir / the repository owner, then a PR `develop → main`. Merging it **is** the production deploy (`deploy.yml`).

## 9. Actions required
**From Jaydeep:**
1. Open the 5 PRs on GitHub (texts in the finalization log). `gh` is not installed on this machine.
2. Ask a reviewer for each, starting with #1–#3.
3. Book the demo using [DEMO_SCRIPT.md](DEMO_SCRIPT.md).
4. Decide with Sir whether issues §5.1 and §5.2 are fixed before the internship ends. Estimates: about 1 day for §5.1, 2–3 days for §5.2, including eval runs.

**From Sir (or a qualified advocate):**
1. Review the KB verification sheet:
   - confirm or correct each record against the official source (ICA, SIAC, LCIA, India Code, MCIA date, DIAC dates and versions);
   - fill in `verified_by` and `verified_on`.
2. Decide: the superseded copies "reference only" wording (recommended), or a historical-question mode.
3. Decide: launch with or without case law. Today there is none.
4. Approve or decline production deployment once §8 items 1–4 are done.
