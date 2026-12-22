# CourtBazaar finalization log

A running record of the internship finalization: decisions, changes, test results and open issues.
Newest entries first. Nothing here has been deployed to production.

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
