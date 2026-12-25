# Hong Kong Insurance Market Statistics, Participating Policy Regulations & Complaints Dataset (`HKOIU-DS-02+03` v1.0.0)

**English Title:** Hong Kong Insurance Market Statistics, Participating Policy Regulatory Framework (GL16 & Illustration Caps), and Policyholder Complaints Dataset (2021–2026)  
**繁體中文標題：** 香港保險業市場新造保費統計、分紅保單監管新規（GL16 與演示利率上限）與保戶客訴調解公開數據集（2021–2026）

**Publisher / 研究發表主體：** Prosperity Knowledge Hub Limited（傳富智庫有限公司） — https://hkoiu.com/  
**Lead Author / 研究主持：** Kuang Yuan Chen（ORCID: https://orcid.org/0009-0009-9627-0833 ）  
**Version / 版本：** `v1.0.0` (Released: `2026-12-25`)  
**License / 授權條款：** [CC BY 4.0](LICENSE)  
**DOI (Version 1.0.0):** *(Pending Zenodo minting upon `v1.0.0` GitHub Release — to be updated immediately after release)*  
**Concept DOI (All versions):** *(Pending Zenodo minting upon `v1.0.0` GitHub Release)*

---

## 1. Overview / 研究簡介

This open-access dataset compiles structured, verifiable market statistics, participating policy regulatory milestones, and policyholder complaint/adjudication records for the **Hong Kong insurance industry from 2021 to 2026**. Curated specifically for Traditional Chinese readers, researchers, and cross-border policyholders, it contains **three normalized UTF-8 CSV tables** tracing directly to Hong Kong official bodies:

- **Insurance Authority (IA)** (`https://www.ia.org.hk`) — market gross premiums, long-term new office premiums, QDAP metrics, and participating policy regulatory reforms.
- **Insurance Complaints Bureau (ICB)** (`https://www.icb.org.hk`) — 5-year complaint trends (2021–2025), compensation payouts, Complaints Panel rulings, HK$1.5 million jurisdiction limit, and non-Hong Kong resident eligibility.
- **Hong Kong e-Legislation (HKeL)** (`https://www.elegislation.gov.hk/hk/cap41`) & **DATA.GOV.HK** (`https://data.gov.hk/en-datasets/provider/ia`).

本開放數據集彙整 **2021 至 2026 年香港保險業**之官方市場統計、分紅保單監管新規與保戶客訴調解數據，提供繁體中文讀者、研究人員與跨境保戶客觀查證與學術引用。**本研究不推薦、不評比亦不招攬任何單一保險公司或特定保險商品。**

---

## 2. Key Regulatory & Data Milestones (2025–2026) / 核心監管與統計節點

- **2025-01-01 (ICB Jurisdiction Limit Raised):** Monetary limit for free dispute resolution raised from HK$1.2 million to **HK$1.5 million** (announced 2024-12-30, verified directly on `icb.org.hk`).
- **2025-07-01 (IA Illustration Rate Caps):** Caps on projected customer IRR in benefit illustrations for participating policies: **6.0% p.a.** (HKD) and **6.5% p.a.** (non-HKD). *Does not cap actual returns or bonuses paid.*
- **2025 Q1 onward (MCV Data Suspension):** IA suspended separate Mainland visitor (MCV) new-business figures pending a review of non-local policyholder data collection; **Taiwan visitor** data have never been separately reported.
- **2026-01-01 (IA Intermediary Remuneration Spreading):** Regular-premium participating life policies capped at **70% first-year commission**, with remaining at least 30% spread evenly over at least **5 years** (or shorter payment term).
- **2026-03-31 (Revised GL16) & 2026-06-30 (GL34 Section 4):** Strengthened Board/Controller/Appointed Actuary governance on participating funds and policyholders' reasonable expectations (PRE).
- **Statistical Basis Note:** IA distinguishes between *Provisional Statistics* (e.g., 2025 HK$827.0B, 2024 HK$637.8B) and *Annual Official Statistics* (e.g., 2025 HK$827.3B, 2024 HK$635.2B). Both are preserved separately in `stat_basis` rather than mixed.

---

## 3. Repository Structure & Data Dictionary / 檔案結構

| File | Description | Format |
| :--- | :--- | :--- |
| `table1_ia_market_premiums.csv` | Hong Kong insurance market gross premiums, long-term new office premiums, non-linked (participating/other), linked, and QDAP statistics (2021–H1 2026). | UTF-8 CSV |
| `table2_ia_participating_regulations.csv` | Legal basis (`Cap. 41`) and 4 key participating policy regulatory items (illustration rate caps, remuneration spreading, revised GL16, GL34 Section 4 linkage). | UTF-8 CSV |
| `table3_icb_complaints_stats.csv` | 5-year ICB complaints, compensation payouts, top dispute categories, Complaints Panel rulings, and eligibility/limit notes (2021–2025). | UTF-8 CSV |
| `CITATION.cff` | Machine-readable citation metadata for GitHub and Zenodo. | YAML |
| `.zenodo.json` | Zenodo release ingestion metadata (title, bilingual abstract, ORCID, license). | JSON |
| `LICENSE` | Creative Commons Attribution 4.0 International (CC BY 4.0). | Text |

### Verification Status Transparency / 查證透明度說明
Every row carries an explicit `verification_status` and `last_checked_date`:
- **`table3_icb_complaints_stats.csv` (all 5 rows)** and **`Cap. 41`** in `table2`: **Directly verified verbatim on official primary pages on 2026-12-25**.
- **IA rows in `table1` and `table2`**: On 2026-12-25, direct automated browser access to `www.ia.org.hk` encountered an HTTP 403 Cloudflare security verification challenge; values were compiled from `site:ia.org.hk` public search snippets and transparently marked **`待核對官方原文（ia.org.hk 遭安全驗證阻擋）`**. They will be upgraded to verbatim primary-page verification in `v1.0.1`.

---

## 4. Official Source Portals / 官方來源入口

- **Insurance Authority (IA):** https://www.ia.org.hk
- **Insurance Complaints Bureau (ICB):** https://www.icb.org.hk
  - 2021–2025 Media Releases: `mediarelease_20220426.html`, `mediarelease_20230321.html`, `mediarelease_20240322.html`, `mediarelease_20250327.html`, `mediarelease_20260414.html`
  - Jurisdiction limit increase (`HK$1.5M`, effective `2025-01-01`): https://www.icb.org.hk/en/mediarelease_20241230.html
  - Terms of Reference & FAQ: https://www.icb.org.hk/en/terms_of_reference.html | https://www.icb.org.hk/en/faq.html
- **Hong Kong e-Legislation (`Cap. 41 Insurance Ordinance`):** https://www.elegislation.gov.hk/hk/cap41
- **DATA.GOV.HK (IA Open Data — 245 datasets; ICB has 0 datasets on this portal):** https://data.gov.hk/en-datasets/provider/ia

---

## 5. Companion Guide & Citation / 中文導讀與引用格式

- **Companion Guide（香港保險通中文完整導讀頁）:** https://hkoiu.com/
- **Suggested Citation (to be updated with live Zenodo DOI after Release):**
  > Chen, K. Y., & Prosperity Knowledge Hub Limited. (2026). *Hong Kong Insurance Market Statistics, Participating Policy Regulatory Framework (GL16 & Illustration Caps), and Policyholder Complaints Dataset (2021–2026)* (Version 1.0.0) [Dataset]. GitHub / Zenodo. https://github.com/prosperity-knowledge-hub/hk-insurance-regulatory-data

---

## 6. Legal & Non-Solicitation Disclaimer / 免責與非招攬聲明

This dataset is compiled solely for regulatory research, market statistics education, and informational reference. It contains **no promotion, recommendation, comparison, or solicitation of any specific insurer or insurance product**, and does not constitute legal, tax, financial, or insurance advice. Official publications of the IA, ICB, and Hong Kong legislation always prevail.
