# Knowledge base verification sheet

**Prepared:** 2026-12-22, from `backend/kb/arbitration_kb_metadata.json` (12 records) and the files in `backend/ai_knowledge/`.

**This sheet is evidence for a human reviewer. It is not a sign-off.**
- Every record is still `verification_status: pending`, and that has **not** been changed.
- A record may move to `verified` only when a named person (Sir, or a qualified advocate) has compared the file with the official source and filled `verified_by` and `verified_on`.
- No URL, date or amendment here was assumed. Where an official page could not be read, the sheet says so.

## How to read the evidence columns
- **Official page**: what the publisher's own web page said when fetched on 2026-12-22, quoted.
- **Local file**: what the PDF actually ingested into the vector store says about itself (title page, commencement clause), quoted.
- **Gap**: what is still missing or unconfirmed.

Several publisher sites refused automated access: ICA (HTTP 403), SIAC (403), LCIA (525). India Code redirected to its new domain, indiacode.gov.in. Those records need a person to open the page in a browser.

---

## Statute

### 1. `act-ac-1996-2026` — Arbitration and Conciliation Act, 1996 (in force)
- **File:** `Arbitration-And-Conciliation-Act-1996-as-on-2026-06-01.pdf`, 53 pages.
- **Metadata:** effective 1996-08-22; amendments: Act 3 of 2016, Act 33 of 2019, Act 3 of 2021; `page_range` null; `official_url` India Code.
- **Local file:** "The Arbitration and Conciliation Act, 1996 (ACT NO. 26 OF 1996) [As on the 1st June, 2026] IndiaCode". Its "LIST OF AMENDING ACTS" names Act 3 of 2016, Act 33 of 2019 and Act 3 of 2021, which matches `amendments_reflected`.
- **Official page:** not read. `indiacode.nic.in/handle/123456789/1978` redirects (301) to `indiacode.gov.in`.
- **Gap:**
  - Confirm the Act's page on indiacode.gov.in and update `official_url` if the old link no longer resolves.
  - Confirm that no amending Act after Act 3 of 2021 is in force as of the verification date.
  - Optionally record `page_range` [1, 53] (null already means the whole file).
  - `source_url` is "TODO: R2 public URL".

### 2. `act-ac-1996-2019` — Arbitration and Conciliation Act, 1996 (superseded copy)
- **File:** `Arbitration-And-Conciliation-Act-1996.pdf`, 46 pages.
- **Metadata:** amendments: Act 3 of 2016, Act 33 of 2019. Kept for historical questions.
- **Local file:** the text contains "3 of 2016" (19 mentions) and "33 of 2019" (9), and **no** "3 of 2021". That is consistent with the metadata.
- **Gap:** same India Code check as record 1. `source_url` TODO.

## DIAC (Delhi): all three rule sets are in one OCR'd PDF

**File:** `DIAC Rules conclusive_UsingOCR.pdf`, 51 pages. **Official pages read:** `https://dhcdiac.nic.in/` and `https://dhcdiac.nic.in/diac-arbitration-proceedings-rules-2018/`. The site's "Rules" menu lists "DIAC (Arbitration Proceedings) Rules, 2023", "DIAC (Internal Management) Rules, 2012 (As Amended)" and "DIAC (Administrative Cost & Arbitrators' Fees) Rules, 2018", plus "– OLD" versions of each.

### 3. `diac-arb-proceedings-2023` — DIAC (Arbitration Proceedings) Rules, 2023 (pages 1–36)
- **Metadata:** `effective_date: TODO: verify`; no `official_url`.
- **Official page:** heading "DIAC (Arbitration Proceedings) Rules, 2023". Rule 1.4: "These Rules shall come into force with effect from such date as may be approved by the Chief Justice, High Court of Delhi." The page links the PDF `https://dhcdiac.nic.in/wp-content/uploads/2023/04/delhi-international-arbitration-centre-arbitration-proceedings-rules-2023-355106-xTTODsUG.pdf` and a "Consolidated Rules" PDF (`…/2026/04/Consolidated-Rules.pdf`).
- **Local file:** page 6 has the same "come into force with effect from such date as may be approved by the Chief Justice" wording.
- **Gap:**
  - Neither the page nor the file states the actual commencement date. It has to come from the Chief Justice's approval or notification. **Leave `effective_date` as TODO until that is found.**
  - Candidate `official_url`: the rules page above, confirmed.
  - The site posted rule PDFs dated April 2026. Compare them with the ingested OCR copy for later changes.

### 4. `diac-internal-mgmt-2012` — DIAC (Internal Management) Rules, 2012 (pages 37–44)
- **Local file, page 37:** "(Effective from 01.11.2012, as updated on 01.07.2018)"; Rule 1.1 "The Rules shall come into force on 01.07.2018."
- **Official page:** the menu lists "(As Amended)". The tool's summary mentioned a PDF dated 24-04-2026, but that was **not read verbatim**, so it is unconfirmed.
- **Gap:**
  - The metadata `effective_date` (TODO) could be filled from the file itself (2012-11-01, updated 2018-07-01), but only once a person confirms the 2018 text is still current.
  - The site may hold a newer amended version (April 2026). Check before relying on the ingested copy.

### 5. `diac-costs-fees-2018` — DIAC (Administrative Cost & Arbitrators' Fees) Rules, 2018 (pages 45–51)
- **Local file:** fee schedules marked "w.e.f. 01.12.2022" (pages 47–48).
- **Official page:** the menu title matches. The PDF dated 24-04-2026 was **not read verbatim**.
- **Gap:** confirm the fee schedules in force today match the 01.12.2022 schedules. `effective_date` stays TODO until confirmed.

## ICA (Delhi)

### 6. `ica-domestic-rules-2024` — ICA Rules of Domestic Commercial Arbitration (in force)
- **File:** `ICA-Rules-of-Domestic-Commercial-Arbitration-2024.pdf`, 44 pages. Metadata effective 2024-03-02; `page_range` null.
- **Local file:** "RULES OF DOMESTIC COMMERCIAL ARBITRATION (As amended on and with effect from 2nd March, 2024)". This matches the metadata date.
- **Official page:** `icaindia.co.in/pdf/…March_2024.pdf` returned **HTTP 403**, so it was not read.
- **Gap:** a person must open icaindia.co.in in a browser, confirm the 2 March 2024 edition is the latest, and confirm the URL. `page_range` [1, 44] is optional (null means the whole file).

### 7. `ica-domestic-rules-2022` — ICA Rules (superseded copy)
- **File:** `Rules of Arbitration and Conciliation_As amended on and with effect from 17 January 2022.pdf`, 60 pages.
- **Local file:** "(As amended on and with effect from 17 January, 2022)". This matches the metadata.
- **Gap:** the metadata note says a 1 Oct 2022 amendment also exists. That is not evidenced by any file here, so leave it as a note.

## Other institutions

### 8. `mcia-rules-2025` — MCIA Arbitration Rules, 3rd Edition (Mumbai)
- **File:** `MCIA-Rules-2025.pdf`, 31 pages. Metadata effective 2025-05-01.
- **Local file:** no commencement date or edition statement found in the text; it starts at "CONTENTS / INTRODUCTION".
- **Official page:** the PDF loaded, but its text could not be extracted by the fetch tool.
- **Gap:** **the 2025-05-01 date is not established by any evidence gathered.** A person must confirm it on mcia.org.in.

### 9. `siac-rules-2025` — SIAC Rules, 7th Edition (Singapore)
- **File:** `SIAC-Rules-7th-Edition_260907.pdf`, 110 pages.
- **Local file:** "SIAC Rules (7th Edition, 1 January 2025)". This matches the metadata.
- **Official page:** HTTP 403. **Gap:** browser check of siac.org.sg.

### 10. `icc-arbitration-rules-2026` — ICC Arbitration Rules (pages 1–86)
- **File:** `ICC_2026-Arbitration-Rules_2014-Mediation-Rules.pdf`, 106 pages.
- **Official page:** "The 2026 ICC Rules of Arbitration entered into force on 1 June 2026." Art. 1(2): the Rules apply to arbitrations "commenced on or after 1 June 2026, unless the parties have agreed to submit to the Rules in effect on an earlier date."
- **Local file:** "Arbitration Rules In force as from 1 June 2026".
- **Result:** title and effective date **confirmed by the official page**. This resolves audit item C3.

### 11. `icc-mediation-rules-2014` — ICC Mediation Rules (pages 87–106)
- **Official page:** "Current as 1 January 2014, the ICC Mediation Rules replaced the 2001 Amicable Dispute Resolution Rules". The costs appendix is "effective as of 1 January 2018".
- **Local file:** "Mediation Rules In force as from 1 January 2014".
- **Result:** effective date **confirmed**. Gap: `official_url` is empty. Candidate: `https://iccwbo.org/dispute-resolution/dispute-resolution-services/mediation/mediation-rules/` (page read).

### 12. `lcia-rules-2020` — LCIA Arbitration Rules (London)
- **File:** 33 pages. **Local file:** "ARBITRATION RULES EFFECTIVE 1 OCTOBER 2020 Including Schedule of Costs effective 1 December 2023". This matches the metadata.
- **Official page:** HTTP 525, not read. **Gap:** browser check of lcia.org.

---

## Summary
- **Confirmed by an official page (2):** ICC Arbitration Rules 2026; ICC Mediation Rules 2014.
- **Title confirmed by the official page, date not established (1):** DIAC Arbitration Proceedings Rules 2023.
- **Local file matches the metadata, official page not reachable by tool (6):** Act (both copies), ICA 2024, ICA 2022, SIAC, LCIA.
- **Date unsupported by any evidence (1):** MCIA, 2025-05-01.
- **Possible newer official version exists (2):** DIAC Internal Management and Costs & Fees. The site has PDFs dated April 2026, not compared.
- **All 12:** `source_url` is "TODO: R2 public URL". It is only used if the files are served from R2, so either fill it or remove the field once that decision is made.
- **Not in the KB at all:** judgments (Supreme Court and High Courts), the Mediation Act 2023, and the New York Convention text. The Master Prompt mentions these; listing them here does not add them.

## Proposed metadata edits (only after a human confirms, not applied)
1. Optional, records only: `act-ac-1996-2026.page_range` → [1, 53]; `ica-domestic-rules-2024.page_range` → [1, 44] (page counts measured from the files). For a single-record file, null already means "the whole file" (`kb_registry.rule_set_for_page`), so behaviour does not change.
2. `diac-arb-proceedings-2023.official_url` → the dhcdiac.nic.in rules page.
3. `icc-mediation-rules-2014.official_url` → the iccwbo.org mediation rules page.
4. `verification_status` / `verified_by` / `verified_on`: filled by the reviewer, per record.
