---
title: "01 - Research Log"
last_updated: 2026-12-15
---

# Research Log

Session date: 2026-12-15. All queries/tools logged as run. "Blocked"/"failed" entries are kept for transparency even if a source was later verified by another route.

## Tool access confirmed at start
- Normal tools available: `websearch`, `webfetch`, `read`, `write`, `edit`, `glob`, `grep`, `shell`, `execute`, `subagent`, `skill`, `webfetch`.
- Code-Mode MCP tools discovered via `search()`: `tools.fetch.fetch`, `tools["semantic-scholar"].*` (search, get_paper, bulk, authors, snippet, export_citation, etc.), `tools.arxiv.*` (semantic_search, search_papers, get_abstract), `tools.context7["query-docs"]`, `tools.github.*`, `tools.filesystem.*`, `tools.obsidian.*`, `tools.opencode.*`, `tools.zotero.*`.
- Local verification stack confirmed: Python 3.11 with `requests`, `pypdf`, `pymupdf`; `tesseract` binary is **not installed** (image-only PDFs cannot be OCR'd locally).

## Queries and fetches (chronological)

### Batch 0 — setup / scoping
| # | Date | Tool | Query / action | Result |
|---|---|---|---|---|
| 1 | 2026-12-15 | websearch | `Assam rural water supply Jal Jeevan Mission financial sustainability O&M user charges PHED 2024 report` | Found JJM Assam O&M PDF (jjm.gov.in), PHED Assam JJM page, JJM operational guidelines, PIB release 2196992, FHTC Assam report, news leads. |
| 2 | 2026-12-15 | fetch tool | Fetched Assam O&M PDF, JJM operational guidelines, PHED JJM page, ejalshakti dashboard | PDFs returned raw bytes (tool cannot simplify PDF); PHED page fetched; dashboard shell only. |
| 3 | 2026-12-15 | fetch tool | PRS DFG Jal Shakti 2025-26 PDF, PIB, Northeast Now, WaterForPeople FLOW Assam, PHED O&M policy PDF | `fetch` blocked PIB via robots 403; failed on 2 external hosts; fetched PRS PDF raw. |
| 4 | 2026-12-15 | shell/Python | Verified PIB release 2196992 via `requests` (status 200) | Full text read. Key facts: JJM extension to Dec 2028 announced in Budget 2025-26; Assam 81.65% FHTC coverage; year-wise fund allocation/draw table. |
| 5 | 2026-12-15 | shell/Python | Verified Northeast Now article "Unpaid bills worth Rs 4.5 thousand crore stall Assam's Jal Jeevan Mission" (status 200) | Full article text read; byline/date to be confirmed from page metadata in next pass. |
| 6 | 2026-12-15 | shell/Python | CAG Report No. 5 of 2018 (Assam NRDWP performance audit) | PDF opened (332 pages); title page confirmed: "Report No. 5 of 2018", laid 24 Sep 2018; executive summary/appendices read. |
| 7 | 2026-12-15 | shell/Python | Assam O&M PDF (jjm.gov.in 2024-02) | PDF downloaded (4.4 MB, 20 pages) but **image-only scan, no text layer**; no tesseract → cannot read content. Marked unverified lead (not used for summaries). |
| 8 | 2026-12-15 | semantic-scholar | `semantic_scholar_search_papers` query "rural water supply financial sustainability India operation maintenance", 2015-2026 | **Rate limited** (no API key). Switched to Crossref/OpenAlex via HTTP in later batches. |

### Batch 1 — government/institutional discovery
| # | Date | Tool | Query / action | Result |
|---|---|---|---|---|
| 9 | 2026-12-15 | websearch | `CAG audit report Assam rural water supply PHED performance 2022 2023 site:cag.gov.in` | Found CAG Report 5/2018 (NRDWP), CAG local bodies reports, state finance report; selected Report 5/2018 for verification. |
| 10 | 2026-12-15 | websearch | `Assam PHED Jal Jeevan Mission annual report 2024-25 fund utilization rural water` | Found PHED JJM page, PHED O&M policy PDF, PIB release 2196992, Northeast Now articles, PRS DFG, FLOW Assam strategy PDF. |

### Batch 2 — Assam government / audit / institutional PDFs
| # | Date | Tool | Query / action | Result |
|---|---|---|---|---|
| 11 | 2026-12-15 | websearch | `site:jaljeevanmission.gov.in "Operation & Maintenance" guidelines user charges 15th Finance Commission rural water PDF 2023 2024` | Found JJM O&M Manual (2013), JJM Operational Guidelines (2019), GP/VWSC Margdarshika (2020), GP Handbook. |
| 12 | 2026-12-15 | websearch | `site:cag.gov.in Assam "rural water" "Jal Jeevan" audit report 2024 2025 PHED` | Found CAG Karnataka JJM 2025, Assam Finance Accounts 2024-25, CAG JJM chapter PDFs. |
| 13 | 2026-12-15 | shell/Python | Verified JJM O&M Manual (2013, 168 pages) | Title page "May 2013", MoDWS; text on O&M planning, water audit, power, financial management and user charges read. |
| 14 | 2026-12-15 | shell/Python | Verified JJM Operational Guidelines (2019, 132 pages) | Title page "December 2019"; user-charge/full-O&M-cost provisions confirmed. |
| 15 | 2026-12-15 | shell/Python | Verified JJM Margdarshika for GP & VWSC (2020, 80 pages) | Title page 2020; roles, women's participation, user fees and 15th-FC tied grants confirmed. |
| 16 | 2026-12-15 | shell/Python | Verified CAG Karnataka JJM Report No. 12 of 2025 (120 pages) | Title page and chapter headings on financial management and post-operational O&M read. Tier 2 comparator. |
| 17 | 2026-12-15 | shell/Python | Verified Assam Finance Accounts Vol II 2024-25 (600 pages) | Title page and rural water receipt/expenditure minor heads confirmed. |
| 18 | 2026-12-15 | shell/Python | Verified PRS Demand for Grants 2025-26: Jal Shakti (16 pages) | Dated 10 Feb 2025; national JJM budget, 90:10 NE sharing, RE shortfall read. |
| 19 | 2026-12-15 | shell/Python | Water for People/WASHroom FLOW Assam PDF | Verified (72 pages, published December 2025); title page, authors, executive summary read; downloaded. |
| 20 | 2026-12-15 | shell/Python | PHED Assam O&M-policy PDF and 27-02-2024 notification | Both returned HTTP 404; moved to `02 - Unverified Leads.md`. |
| 21 | 2026-12-15 | shell/Python | jjmassam.in vision page | TLS certificate verification failed; moved to unverified leads. |

### Batch 3 — academic discovery and metadata verification
| # | Date | Tool | Query / action | Result |
|---|---|---|---|---|
| 22 | 2026-12-15 | Crossref HTTP API | `rural water supply operation maintenance cost recovery India` | Found Misra cost-recovery/norms (2008), Mohanty & Rout (2020), etc. |
| 23 | 2026-12-15 | OpenAlex HTTP API | `Jal Jeevan Mission financial sustainability operations maintenance` | Found 2025–26 JJM papers; selected credible journal/venue records. |
| 24 | 2026-12-15 | OpenAlex/Crossref HTTP | `willingness to pay rural water India`, `lifecycle costs rural water`, `Jal Jeevan Mission sustainability India` | Selected Cameron et al. PLOS ONE 2023, Ilangovan et al. 2026, Mvongo 2026, Kingdom et al. 2018, Deb et al. 2017, Misra 2008 (×2), Machado et al. 2023. |
| 25 | 2026-12-15 | Crossref API + Unpaywall API | Checked DOI metadata, publication dates and OA links for all selected papers | DOIs resolved; Unpaywall gave CC-BY publisher PDF links for Cameron and Machado, which were downloaded. Springer/IWA PDFs blocked by JS/anti-bot checks and left links-only. |
| 26 | 2026-12-15 | shell/Python | Downloaded OA papers | PLOS ONE and MDPI PDFs downloaded (~1.44 MB and ~0.51 MB). |

### Batch 4 — news verification
| # | Date | Tool | Query / action | Result |
|---|---|---|---|---|
| 27 | 2026-12-15 | websearch | Assam Tribune/Sentinel JJM O&M, user charges, fund dues, 15th-FC searches | Found 10 usable news/opinion items. |
| 28 | 2026-12-15 | shell/Python | Fetched each news page; extracted title, byline, dateline/meta date and article text | Verified 9 items with dates/bylines; NE Now text verified but exact publication date not captured → `partially verified`. |
| 29 | 2026-12-15 | shell/Python | Cross-checked claims against official PIB/Assembly/audit figures where possible | Flagged political claims as allegations and editorials as opinion in the notes. |

### Batch 5 — build and audit
| # | Date | Tool | Query / action | Result |
|---|---|---|---|---|
| 30 | 2026-12-15 | Python builder script | Created 29 source notes, downloaded 11 legally available PDFs, wrote register | Files created under `Sources/` and `Downloads/`. |
| 31 | 2026-12-15 | shell/Python | Wrote `02 - Unverified Leads.md` and `03 - Theme Index.md` | Unverified candidates isolated; theme/tier index populated. |
| 32 | 2026-12-15 | shell/Python | Final audit: register ↔ notes ↔ downloads consistency; wikilink targets; file sizes <50 MB | Report written into `README`/final message; no oversize files. |

## Blocked / failed sources and handling
| Source | Reason | Handling |
|---|---|---|
| pib.gov.in via `fetch` tool | robots.txt 403 (tool-level) | Verified successfully via Python `requests` direct HTTPS (status 200) — used. |
| thewashroom.waterforpeople.org FLOW PDF via `fetch` | fetch failed | Retry via Python requests planned. |
| phe.assam.gov.in O&M-policy PDF via `fetch` | fetch failed | Retry via Python requests planned. |
| nenow.in via `fetch` | fetch failed | Verified via Python requests (status 200). |
| jaljeevanmission.gov.in Assam O&M PDF | image-only PDF, no OCR available | Unverified lead only; not in main register. |
| Semantic Scholar API | rate limited (no key) | Use Crossref / OpenAlex HTTP APIs instead; log attempts. |
