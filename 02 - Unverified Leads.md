---
title: "02 - Unverified Leads"
last_updated: 2026-12-15
---

# 02 — Unverified Leads

Items found during discovery that did **not** pass the verification checklist and are therefore excluded from `00 - Source Register.md`. Do not cite these until verified.

| Lead | Why not verified | URL / search clue | Action needed |
|---|---|---|---|
| JJM Assam "Assam O&M.pdf" hosted on jaljeevanmission.gov.in (URL dated 2024-02) | PDF opened (20 pages, 4.4 MB) but contains **no text layer** (image-only scan); no local OCR (`tesseract` not installed), so title/date/authors and content could not be read from the source itself. | `https://jaljeevanmission.gov.in/sites/default/files/2024-02/Assam%20O%26M.pdf` | Download and OCR with a local tool or read manually; then verify date/issuer and add to register. |
| PHED Assam "O&M policy for water supply schemes under JJM Assam" (compressed PDF) linked in a web search snippet | Direct fetch returned HTTP 404 "Page not found" on phe.assam.gov.in. | `https://phe.assam.gov.in/sites/default/files/swf_utility_folder/departments/phed_medhassu_in_oid_3/menu/document/om_policy_for_water_supply_schemes_under_jjm_assam_compressed.pdf` | Search PHED Assam "Documents & Downloads" / Wayback Machine for the current URL. |
| PHED Assam notification on handing over operational pwss (27-02-2024) found in a web search snippet | Direct fetch returned HTTP 404; snippet alone is not sufficient evidence. | `https://phe.assam.gov.in/sites/default/files/swf_utility_folder/departments/phed_medhassu_in_oid_3/menu/document/notification_handing_over_op_pwss_27-02-2024.pdf` | Locate on PHED site or archive; verify date and contents. |
| jjmassam.in "Vision Mission & Objective" page | TLS certificate verification failed (`CERTIFICATE_VERIFY_FAILED`) when fetched from this environment. | `https://jjmassam.in/index.php/main/pg/Vision%20Mission%20and%20Objective` | Try browser/manual access or archive; verify host legitimacy. |
| The Washroom / Water for People FLOW Assam PDF via the `fetch` MCP tool | Tool-level fetch failed; **subsequently verified and downloaded via Python requests**, so this is a tool failure only — not an unverified source. | See `2025_JJM-Assam_FLOW-Financing-Strategy` in register. | No action; retained for transparency. |
| Springer "Systematic review of rural drinking water interventions under JJM" full text | Publisher's PDF returned a JavaScript "Client Challenge"; DOI metadata and abstract-level record were verified via Crossref/OpenAlex, so the entry is in the register but its detailed results were not read here. | `https://doi.org/10.1007/s44274-026-00676-6` | Manually open the publisher PDF if detailed findings are needed. |
| IWA "Economic costs of handpump corrosion in Cameroon" full text | Publisher PDF returned an anti-bot "Just a moment..." challenge; abstract verified via Crossref, so the entry is in the register with `summary_basis: abstract`. | `https://doi.org/10.2166/washdev.2026.008` | Manual access if full-text figures need checking. |
| Semantic Scholar searches for this topic | API returned "Rate limited. Get a free API key"; no results obtained from that tool. | — | Use Crossref/OpenAlex or add a Semantic Scholar API key. |
| Google Scholar / ResearchGate / CORE / Shodhganga | Not accessed in this session; no candidates catalogued from them. | — | Search manually if extra theses/grey literature are needed. |
