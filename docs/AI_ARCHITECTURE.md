# Instant Legal Help: AI architecture

This document describes the CourtBazaar AI legal assistant as it is implemented on `develop` (December 2026). Every module and function named here exists in `backend/`. Read it together with [API_REFERENCE.md](API_REFERENCE.md), [KB_VERIFICATION_SHEET.md](KB_VERIFICATION_SHEET.md) and [TESTING_CHECKLIST.md](TESTING_CHECKLIST.md).

## 1. What it does
- Answers questions on **Indian arbitration law** from a fixed, approved knowledge base:
  - the Arbitration and Conciliation Act, 1996;
  - DIAC, ICA, MCIA, SIAC, ICC and LCIA rules;
  - CourtBazaar's own SOP.
- Every legal point carries a citation to the provision it came from.
- Answers questions about **CourtBazaar** itself (courts, states, services, Proxy Counsel search) from live database data through tools.
- Answers **general legal** and **harmless general** questions briefly. It never presents these as CourtBazaar facts or as knowledge-base content.
- Works with **user uploads** (PDF/DOCX): summaries, Q&A, and "check it against the rules".
- Prepares **drafts** from fixed templates, with downloads.
- Offers two reader modes (**Layman / Lawyer**) and four answer-language settings (**Auto / English / Hindi / Hinglish**).

**Not implemented:** case law (the KB has no judgments), and analysis of documents that were not uploaded. See §9.

## 2. Components
```
frontend/src/components/legalHelp/
  InstantLegalHelpChat.jsx   chat page; mode toggle; settings; renders answers, citations, notices
  chatStream.js              POST /api/ai/chat/stream, parses SSE "data:" events
  ChatUploads.jsx            POST /api/ai/chats/{id}/uploads
  AnswerCard.jsx, ChatSources.jsx, ChatDraft.jsx, Matters.jsx, SettingsDialog.jsx
        │  HTTPS (nginx → uvicorn :8000)
        ▼
backend/server.py            /api/ai/* routes (see API_REFERENCE.md)
backend/ai_chat.py           orchestration: persistence, rate limits, routing, prompts, post-processing
backend/prompt_builder.py    Master Prompt + mode + language + task (intent) messages
backend/prompts/             master_prompt.md (18 sections); tasks/{qa,draft,case_research,document_analysis}.md
backend/llm_service.py       OpenAI calls, vector-store retrieval, structured "answer card", verifier, citations
backend/rag_provisions.py    rebuilds whole provisions (Section/Rule/Article) from retrieved chunks
backend/answer_guard.py      grounding checks, rule-attribution checks, prompt-leak/injection guard
backend/kb_registry.py       KB allowlist and metadata (kb/arbitration_kb_metadata.json)
backend/chat_uploads.py      upload parsing, chunking, embeddings (keyword fallback)
backend/chat_drafts.py       template drafts and DOCX/PDF download
backend/chat_matters.py      matters (folders) and their custom instructions
backend/chat_usage.py        daily usage / token caps
backend/court_bazaar_tools.py live CourtBazaar data tools (courts, states, services, counsel)
```

## 3. Knowledge base and ingestion
- **Source files:** `backend/ai_knowledge/`: 9 PDFs plus the SOP `.docx`.
- **Metadata:** `backend/kb/arbitration_kb_metadata.json` holds 12 records. One PDF can hold several rule sets, separated by `page_range`.
  - Fields: doc_id, title, institution, jurisdiction, status (`in_force` / `superseded`), effective_date, amendments, official_url and verification fields.
  - `kb_registry.py` validates it at import. **A bad metadata file disables only the chatbot**, not the rest of the server (`kb_registry.load_error()`).
- **Ingestion:** `python scripts/setup_ai_knowledge.py [--dry-run]`.
  - Uploads only files on the allowlist to the OpenAI vector store named by `OPENAI_VECTOR_STORE_ID`, with per-file attributes. It never uploads `.env` or other files.
  - It tops up missing files and never deletes. It refuses to proceed if the store holds a duplicate filename or indexing is incomplete.
- **Chunking and embeddings for the KB** are done by OpenAI File Search, which is hosted. The project does not run its own embedding store for the KB.
- **Uploads** are different. `chat_uploads.py` chunks user files itself and embeds them with `AI_EMBEDDING_MODEL` (default `text-embedding-3-small`), stored in Mongo `ai_upload_chunks`. If embedding fails it falls back to keyword search, and logs a warning.

## 4. Request flow: one chat turn
`POST /api/ai/chat/stream` → `ai_chat.handle_chat_message` → `_answer_turn`:

1. **Persistence and limits:**
   - load or create the conversation (`ai_conversations`);
   - rate limit (`CHAT_RATE_LIMIT_PER_MIN`);
   - daily usage cap (`chat_usage`);
   - bounded history (`CHAT_HISTORY_WINDOW`).
2. **Routing** (`route_message`). Keyword and regex rules decide one route:
   | Route | Meaning |
   |---|---|
   | `COURTBAZAAR_LIVE` | needs live CourtBazaar data, so a tool is called (`court_bazaar_tools`) |
   | `DOCUMENT_RAG` | answer from an approved KB document (`source` names the file, or none = all approved) |
   | `GENERAL_LEGAL` | general legal information, no KB document matched |
   | `GENERAL` | greeting, follow-up, or a harmless general question |
   | `CLARIFY` | too vague, so ask one question |
   | `UPLOAD` | answer from the chat's own uploaded files |
3. **Overrides, in order:**
   - **Drafts:** a draft request goes to `chat_drafts` (signed-in users only).
   - **Uploads:** an upload exists, so its text is used.
     - "check … against … rules" becomes `DOCUMENT_RAG` / `upload_rules_check`: the file goes to the model as `file_evidence`, and the rules are searched with the file's own words.
     - A turn that names a KB document and is about the file ("check my agreement against the DIAC rules", "analyse my contract under the SIAC rules") is a rules check against the named rules. The file goes in as `file_evidence`, and the search uses the file's clause plus the user's words. This is fix `7439a60`, pending merge; before it, such a turn ignored the file.
     - Anything else goes to `UPLOAD`.
   - **Document follow-ups:** a follow-up stays on the previous document.
   - **Unnamed legal questions:** these go to `llm_service.document_route`, a retrieval-score check, which may pick a document.
4. **Prompt.**
   - `DOCUMENT_RAG` turns (except the SOP) use `prompt_builder.build_legal_system_messages`, made up of:
     - the Master Prompt;
     - the role line;
     - the mode instruction (Layman or Lawyer);
     - the language instruction;
     - the task instruction from `detect_intent`: `qa`, `draft`, `case_research` or `document_analysis`.
   - The other routes use the product prompt `ai_chat.SYSTEM_PROMPT`, plus a route note (`_ROUTE_NOTES`).
   - A matter's custom instructions are added as user-role data.
5. **Generation** (`llm_service.generate_response`). Model: `AI_MODEL`, default `gpt-4o-mini`.
   - Retrieval from the vector store, filtered to the selected source or institution. **Superseded files are always filtered out** (`llm_service._in_force`), and mediation rules only answer mediation questions (`kb_registry.excluded`).
   - `rag_provisions` rebuilds the full text of each cited provision.
   - A structured **answer card** (summary plus points, each tied to a provision). Up to 2 attempts; each point must pass `answer_guard` evidence checks.
   - A **verifier** model (`AI_VERIFIER_MODEL`, default `gpt-4o`) checks the answer against the evidence.
   - If no point survives, it falls back to a plain answer. If there is no evidence at all, it returns the `no_context` error, never an answer from general knowledge.
   - Optional web search for `GENERAL_LEGAL` (`AI_WEB_SEARCH_ENABLED`, **off by default**). Official sources only, and a superseded-source check.
6. **Post-processing** (`ai_chat`):
   - citations (`build_citations`);
   - grounding state: `supported`, `partial` or `insufficient`;
   - the closing notes: verify note, partial note, coming-soon note;
   - user-facing term clean-up;
   - `answer_guard.check_output`, which replaces any reply that leaks the prompt or follows an injected instruction.
7. **Streaming:** status events ("Searching the rules…", "Reading…"), then the final answer event. Each event is a `data: {json}\n\n` line.

## 5. Fallbacks and errors
- **AI not configured:** `llm_service` error codes include `not_configured`. The route returns **HTTP 503**, so the feature is off.
- **Other errors become safe in-chat replies:** `timeout`, `rate_limited`, `provider_error`, `empty_response`, `malformed_response`, `unexpected`.
  - The replies come from `ai_chat`'s error-code map.
  - Error details go to server logs only.
- **No evidence in the KB:** the Master Prompt §2 sentence, verbatim (`DOCUMENT_NOT_FOUND_MESSAGE`), or the same sentence naming the searched document. Grounding is `insufficient`.
- **RAG not configured** (`rag_unavailable`): no OpenAI key or vector store ID. A safe reply, and no model call is made.
- **Live-data tool failure:** `LIVE_TOOL_FAILURE_MESSAGE`.
- **Upload embeddings fail:** keyword retrieval, logged.

## 6. Prompts
- `prompts/master_prompt.md`: the 18 sections. Identity; primary-source restriction; source hierarchy; research process; chronology; case-law rules; institutional rules; anti-hallucination; answer format; Lawyer/Layman; language; fact-specific questions; deadlines; drafting; data conflicts; no external knowledge; quality control; core principle.
- These prompts are **server-only**. `answer_guard` treats them as protected text, so a reply that reproduces them is replaced.
- Task prompts limit what the model may claim:
  - `case_research`: no cases in the KB, so never cite one.
  - `document_analysis`: no uploaded file, so no comment on it. When the file *is* given through a rules check, the `qa` task is used instead (fix `eeb3a38`).
  - `draft`: legal basis only, with placeholders.

## 7. Data (MongoDB collections used by the AI)
`ai_conversations` (chat, owner, mode, doc context, matter), `ai_chat_messages`, `ai_messages` (legacy), `ai_chat_uploads`, `ai_upload_chunks`, `ai_matters`, `ai_usage_daily`. User preferences are stored on `users` (`ai_preferences`). The other collections are listed in the README.

## 8. Configuration (AI)
| Variable | Default | Purpose |
|---|---|---|
| `AI_PROVIDER` | `openai` | `openai` (production). `groq` is still coded but its package is not installed in production. |
| `AI_MODEL` | `gpt-4o-mini` | answer model |
| `OPENAI_API_KEY` | — | required |
| `OPENAI_VECTOR_STORE_ID` | — | required for KB answers |
| `AI_VERIFIER_MODEL` | `gpt-4o` | verifier |
| `AI_EMBEDDING_MODEL` | `text-embedding-3-small` | upload embeddings |
| `AI_TIMEOUT_SECONDS` / `AI_VERIFIER_TIMEOUT_SECONDS` / `FILE_CHECK_DEADLINE_SECONDS` | 25 / 8 / 18 | time limits |
| `AI_MAX_OUTPUT_TOKENS` / `AI_RAG_MAX_OUTPUT_TOKENS` | 600 / 1200 | output caps |
| `AI_RAG_TEMPERATURE` | 0.2 | RAG temperature |
| `AI_RAG_SCORE_THRESHOLD`, `AI_RAG_ROUTE_SCORE`, `AI_RAG_ROUTE_TERM_SCORE`, `AI_RAG_ROUTE_TIMEOUT_SECONDS` | 0.25, 0.85, 0.40, 4 | retrieval and routing thresholds |
| `AI_RAG_DOC_CACHE_SECONDS` | 21600 | provision-text cache |
| `AI_WEB_SEARCH_ENABLED` / `AI_WEB_SEARCH_MODEL` | false / `gpt-5-mini` | optional official-source web search |
| `CHAT_HISTORY_WINDOW`, `CHAT_RATE_LIMIT_PER_MIN`, `AI_HISTORY_RATE_LIMIT`, `AI_PAID_DAILY_TOKEN_CAP`, `CHAT_TOOL_TIMEOUT_SECONDS` | see code | limits |
| `KB_METADATA_PATH`, `MASTER_PROMPT_PATH` | repo files | override paths (tests) |

## 9. Known limitations
- **KB not signed off:** 12/12 records are `pending`. See the verification sheet.
- **No case law:** Master Prompt §6 and the Lawyer-mode "case citations" cannot be met. The model is told not to cite cases.
- **Routing is rule-based** (regex and keywords). `prompt_builder` says so: "swap for a classifier if they misfire".
- **Hindi (Devanagari) and plain-language questions may not reach the KB.** The router and the score check (`document_route`: score ≥ 0.85, or the DIAC-only term rule) found no document for 2 Hindi Act questions and 1 layman question in the eval. Those answers were general-knowledge answers **without citations**. Hinglish questions that use English legal terms worked.
- **Institutions outside the KB can be answered with another institution's rules.** "HKIAC rules me emergency arbitrator kaise appoint hota hai?" was score-routed to the ICA rules, and the answer cited ICA Rule 57. No code recognises arbitral institutions that are not in the KB. The English HKIAC, SCC and CIETAC questions declined correctly.
- **Intermittent missing provision numbers:** retrieval and labelling are correct. When both answer-card attempts fail the evidence check, the plain fallback may name no rule. DIAC Internal Management Rule 10 lost its number in 2 of 4 repeat runs; ICC Appendix IV Art. 8 in 0 of 4. No safe local fix (see FINALIZATION_LOG, execution phase).
- **Fixed replies are English only**, whatever the language setting: not-found, errors, limits.
- **Uploads plus a named institution:** fixed by `7439a60` (pending merge). Until it is merged, a file is ignored when the question names the rules.
- **Superseded copies are never used, by design:** the 2019 Act text and the 2022 ICA rules are uploaded, but retrieval always filters them out. The metadata note "kept for historical questions" is not implemented, so a question about the pre-2021 law is answered from the current text.
- **Cost and dependency:** about 14–15k tokens per KB answer (eval average). OpenAI is a single provider with no failover.

## 10. Evaluation
- `python scripts/run_eval.py [--mode layman|lawyer] [--tag TAG]` runs `tests/eval/arbitration_eval.jsonl` through the real pipeline. It costs API calls and is not part of pytest.
- It reports right-document and right-provision rates, wrong-institution citations, superseded-source failures, tokens, and the answer-language check for cases that set `language`.
- Results are saved in `tests/eval/results/`.
- **Latest full run** (2026-12-22, 71 questions, `eval_all71_20261222.txt`): 94% right document, 92% right provision, 2 wrong-institution citations, answer language right 9/9, no superseded source cited. The misses are analysed in `eval_probe_failures_20261222.txt` and in [HANDOVER.md](HANDOVER.md).
