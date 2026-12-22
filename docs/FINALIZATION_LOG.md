# CourtBazaar finalization log

A running record of the internship finalization: decisions, changes, test results and open issues.
Newest entries first. Nothing here has been deployed to production.

---

## 2026-12-22 (execution phase) — PR coordination, missing rule-number investigation

### PR status (checked against `origin/develop` = `256f51c`)
- PRs 1–5 are pushed, but **none is merged into `develop`**. The PRs still need to be opened on GitHub.
- As agreed, the wrong-institution and routing fix branches will be created from `develop` only after PRs 1–3 are merged.

### Missing rule-number citations: investigated, no code change
- **Retrieval is correct.**
  - DIAC question: the context includes `Rule 10 | DIAC (Internal Management) Rules, 2012`.
  - ICC question: the context includes `Article 8 | ICC Arbitration Rules 2026, Appendix IV`, with the "requisite payment" sentence.
- **When the structured answer card passes,** both get the right citation: Internal Management Rule 10, Appendix IV Article 8.
- **Repeat runs** (the same question 4 times, plus 1 instrumented run each):
  - **DIAC Rule 10:** 2 of 4 runs lost the rule number. In those runs both card attempts failed the evidence check ("no point passed the evidence checks"), and the plain-text fallback described the panel without naming a rule. It also mixed in the 2023 Arbitration Proceedings text ("the Court or the Chairperson may appoint an Arbitrator who is not empaneled"), so the citation had only the document title.
  - **ICC Appendix IV Art. 8:** 4 of 4 runs cited Article 8, even through the fallback. One run's card timed out (33 s) and fell back. The earlier miss was intermittent.
- **Why no fix:** the cause is model variation plus the card evidence check, which correctly rejects mixed attributions. The only local change would be attaching a rule number to a fallback answer that does not state one, which would be an unverified attribution. **Not safe; not done.**
- **Better options** (non-local, need a decision): a third card attempt that tells the model why the last one was rejected, or a fallback prompt that asks for provision numbers. Both need eval measurement.
- Documented as an intermittent limitation, with the measured rate.

---

## 2026-12-22 (later) — 71-question eval, the three investigations, handover docs

### Changes
| Branch | Commit | Files | What |
|---|---|---|---|
| `fix/chat-upload-with-named-institution` | `7439a60`, stacked on `eeb3a38` | `backend/ai_chat.py`, `backend/tests/test_chat_uploads.py` | With a file uploaded, a named-document turn about the file ("check my agreement against the DIAC rules") is a rules check against the named rules, using both the file and the rules. 4 tests; the 2 upload tests fail without the fix. |
| `test/eval-expansion` | `3c33675` | `backend/scripts/run_eval.py`, `backend/tests/eval/arbitration_eval.jsonl`, 3 result files | 21 new cases (50 → 71). Per-case mode and language, plus an answer-script check. Runner mirrors production `document_route`. Separate row for general questions. Failed should-decline cases are printed. UTF-8 output. Scoring unchanged. |
| `docs/finalization` | `deb0225` | README, `docs/*` | AI architecture, API reference, testing checklist, demo script, HANDOVER.md, this log |

### Test results
| Run | Result |
|---|---|
| Backend full suite on `fix/chat-upload-with-named-institution` | 1532 passed |
| `tests/test_chat_uploads.py` with the fix / without it | 27 passed / 2 failed (the two new upload tests) |
| Backend full suite on `test/eval-expansion` (eval files are not imported by pytest) | 1526 passed |
| RAG eval, 21 new cases, before the runner mirrored `document_route` | 81% (kept as `eval_finalization_cases_20261222_no_score_route.txt` for the record) |
| **RAG eval, all 71 cases** (`eval_all71_20261222.txt`) | 94% right document, 92% right provision, 2 wrong institution, 9/9 language, no superseded source |
| Failure probe (`eval_probe_failures_20261222.txt`) | Routes, citations and texts for the 5 misses and all 8 should-decline cases |
| Live-backend tests, second analysis run (throwaway server and DB, dropped) | Same 36 / 12 / 87; each failure classified, none an application defect (HANDOVER.md §6) |

### Investigation results
1. **Superseded Act and ICA files are excluded from every search on purpose:**
   - `llm_service._in_force`, `kb_registry.files_for`, `test_multi_institution_routing.py` ("dropped by design");
   - the eval fails any superseded citation.
   - The "kept for historical questions" notes describe a path that was never built.
   - Recommendation: keep the exclusion and reword the two notes to "reference only". Needs Sir's OK, because it is a KB metadata edit.
2. **Upload ignored when an institution is named:** the explicit-document reasons were excluded from upload handling. Fixed in `7439a60`.
3. **Live-backend tests:** 92 failures are demo-account logins (seeding removed on purpose); 4 are the service-visibility change `ade9138`; 2 follow from the missing admin; 1 is a test-harness DB-name bug. No application defect.

### New open issues found by the eval
- **Hinglish HKIAC question answered with ICA Rule 57.** This is a wrong-institution answer: no code recognises institutions outside the KB.
- **Hindi Act questions (2) and one plain-language layman question did not reach the KB.** They got uncited general-knowledge answers.
- **DIAC Internal Management Rule 10 and ICC Appendix IV Art. 8:** right document, but no provision number in the citation.

### PR preparation
Open each PR against **`develop`** in this order. Never against `main`, because `main` deploys.

**PR 1: `fix/chat-not-found-master-prompt-wording` → `develop`**
- *Title:* fix(chat): use the Master Prompt §2 wording for "not found" replies
- *Description:*
  - The no-evidence replies now use the Master Prompt §2 sentence verbatim. The per-document version names the document searched.
  - A test checks the text is in `master_prompt.md`.
  - The out-of-scope refusal drafted alongside this change was not adopted: harmless general questions keep normal answers, per the 2026-09-29 product decision.
- *Testing:* `pytest`, 1527 passed. The affected chat tests (194) pass.

**PR 2: `fix/chat-upload-document-analysis-note` → `develop`**
- *Title:* fix(chat): no "analysis not available" task or note when the file is given
- *Description:*
  - With a file uploaded, "check my agreement against the rules" sent the file as evidence. It also told the model that uploaded-document analysis was unavailable, and labelled the answer "coming soon".
  - The turn now uses the `qa` task, with no note. Nothing changes without an upload.
- *Testing:* 2 new tests (the upload one fails without the fix); `pytest`, 1528 passed.

**PR 3: `fix/chat-upload-with-named-institution` → `develop`** (merge after PR 2; it contains `eeb3a38`)
- *Title:* fix(chat): with a file uploaded, check it against the rules the user names
- *Description:*
  - "Check my agreement against the DIAC rules" ignored the uploaded file. Named-document turns skipped uploads.
  - Such a turn now runs the upload rules check against the named document, with the file as evidence and the user's words added to the search.
  - Questions not about the file, and turns without an upload, are unchanged.
- *Testing:* 4 new tests (the two upload tests fail without the fix); `pytest`, 1532 passed.

**PR 4: `test/eval-expansion` → `develop`**
- *Title:* test(eval): 21 language, mode, general and not-in-KB cases; runner matches production routing
- *Description:* see commit `3c33675`. Eval-only: no production code changes.
- *Testing:* `python scripts/run_eval.py`. 71 questions: 94% right document, 92% right provision, 9/9 language, no superseded source. `pytest`, 1526 passed.

**PR 5: `docs/finalization` → `develop`**
- *Title:* docs: README, AI architecture, API reference, testing checklist, KB verification sheet, demo script, handover report
- *Description:*
  - Documentation only.
  - The API reference is generated from `server.app.routes`.
  - The KB sheet is evidence only: no record is marked verified.
- *Testing:* links checked; no code changes.

---

## 2026-12-22 — Audit follow-up, C1 decision, document-analysis fix

### Decisions (confirmed by Jaydeep)
- **C1 Part 1: kept.** The "not found" replies now use the Master Prompt §2 text verbatim.
- **C1 Part 2: reverted.** The uncommitted out-of-scope refusal for harmless general questions was not adopted.
  - The fixed refusal text did not appear in `master_prompt.md`.
  - It would have reversed the product decision recorded in `test_system_prompt_answers_harmless_general_questions` (commit `e1c2330`, 2026-09-29).
  - Harmless general questions get normal answers again. Greetings, follow-ups, CourtBazaar questions and legal queries are unchanged.
- **Document-analysis fix: approved**, as a separate change.

### Changes (each on its own branch off `develop`, pushed, not merged)
| Branch | Commit | Files | What |
|---|---|---|---|
| `fix/chat-not-found-master-prompt-wording` | `6792c48` | `backend/ai_chat.py`, `backend/tests/test_chat_fallbacks_and_numbering.py`, `backend/tests/test_chat_responses.py` | `DOCUMENT_NOT_FOUND_MESSAGE` = Master Prompt §2 verbatim; the per-document version names the document searched. A test checks the text appears in `master_prompt.md`. |
| `fix/chat-upload-document-analysis-note` | `eeb3a38` | `backend/ai_chat.py`, `backend/tests/test_chat_uploads.py` | When a rules check passes the uploaded file to the model (`file_evidence`), a `document_analysis` request uses the `qa` task. The "not available yet" task and the "Full document analysis is coming soon" note are dropped. Without an upload, nothing changes. |
| `docs/finalization` | — | `docs/FINALIZATION_LOG.md`, `backend/tests/eval/results/eval_final_20261222_layman.txt` | This log and the eval result. |

### How the document-analysis bug was traced
1. Frontend: `ChatUploads.jsx` sends `POST /api/ai/chats/{id}/uploads`, then `InstantLegalHelpChat.jsx` sends `POST /api/ai/chat/stream`.
2. Backend: `server.py` calls `ai_chat.handle_chat_message` → `_answer_turn`.
3. When an upload exists and the text matches `UPLOAD_RULES_CHECK_RE` ("check … against … rules"), the route becomes `ROUTE_DOCUMENT_RAG` / `upload_rules_check`, and the file text goes to `llm_service.generate_response` as `file_evidence`.
4. The same text matched `prompt_builder.detect_intent` → `document_analysis`. So the Master Prompt got `tasks/document_analysis.md` ("Uploaded-document analysis is not available yet … do not comment on a document you have not been given"), and the reply got `INTENT_COMING_SOON_NOTES["document_analysis"]`.
5. Checked phrasings, all of which hit the bug: "Check my agreement against the DIAC rules", "check this clause against the rules", "check the uploaded agreement against the rules".

### Test results
| Run | Result |
|---|---|
| Backend full suite, `develop` + uncommitted C1 (audit baseline) | 1530 passed |
| Frontend full suite, `yarn test` / craco (audit baseline) | 28 suites, 261 tests passed |
| Backend affected chat tests after Part 1 / Part 2 split | 194 passed |
| Backend full suite on `fix/chat-not-found-master-prompt-wording` | 1527 passed |
| New regression tests (upload and no-upload), on the fix branch | 2 passed; the upload test **fails without the fix** (verified with `git stash`) |
| Backend full suite on `fix/chat-upload-document-analysis-note` | 1528 passed |
| RAG eval, 50 questions, layman (`eval_final_20261222_layman.txt`) | 98% right document, 96% right provision, 1 wrong institution, no superseded source cited, about 14.6k tokens/question |
| Live-backend tests against a local server (throwaway DB, messaging/payment/AI keys blank) | 36 passed, 12 failed, 87 errors; see below |

The eval ran with the uncommitted C1 working tree. Part 2 only affects non-legal general questions, which are not in the eval set.

**Eval misses**
- "How does DIAC maintain its panel of arbitrators under its Internal Management Rules?" Expected Rule 10; the DIAC answer cited no rule number.
- "What can a party do if the other side fails to act under the agreed appointment procedure?" Expected Section 11(6); no citation, so the answer fell back.
- A wrong-institution citation on one `diac-costs-fees-2018` question. The same miss appears in the earlier `eval_a7f4b36` run.

**Live-backend tests: these are stale, not failures of the product**
- About 90 of the 99 failures and errors are logins to `advocate@demo.in`, `admin@courtbazaar.com` and `vendor@demo.in`. No code in the repository seeds these accounts any more; DEPLOYMENT.md requires test accounts to be removed.
- 4 failures expect 48 services; the catalogue now has 24.
- The OTP test reads the pytest database, not the server's. `conftest.py` renames `DB_NAME` for the test process, so the test and the server look at different databases.
- Making these tests useful needs a demo seed script and updated expectations. That is test-only work and has not been done; it is listed below.

### Open issues (carried forward)
- KB: all 12 records `verification_status: pending`; `source_url` is a `TODO`; the 3 DIAC records lack `effective_date` and `official_url`. A verification sheet is next.
- Eval set has no Hindi, Hinglish, Lawyer/Layman, out-of-scope or not-in-KB scenarios beyond the 3 existing not-in-KB items. Expansion is next.
- With an upload attached, a question that names an institution ("… against the DIAC rules") takes the explicit-document route, so the uploaded file is not used. This was observed in the routing code and not changed, because it is outside the approved fix.
- `test_courtbazaar_api.py` / `test_dpdp_token_fix.py` are stale (see above).
- Fixed replies, such as "not found", are English even when Hindi or Hinglish is selected. This is existing behaviour.
- PRs still need opening in GitHub: `gh` is not installed on this machine, so the branches were pushed only.
