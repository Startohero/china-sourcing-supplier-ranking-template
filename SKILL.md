---
name: supplier-search-ranking
version: 1.2.0
tier: free
description: Find suppliers on 1688 and Alibaba in the browser, rank the top suppliers, and write an immediate action note for Top 1; use when the user has a product/candidate that needs sourcing.
---

# Supplier Search & Ranking — Free

At minimum, the Free edition must answer: **where to buy, which supplier to contact first, why, and what data is still missing**. Do not stop at a product idea.

## Activate when
- The user has a product, photo, Alibaba/1688 link, or keyword that needs sourcing.
- 1688 suppliers need to be compared with Alibaba suppliers and ranked for outreach/sample testing.

## Browser sign-in
- Search publicly first. If 1688/Alibaba hides prices, MOQ, or supplier details behind sign-in, ask the user to **sign in directly in the browser** or use a saved sign-in.
- Never ask the user to send a password, OTP, or verification code through chat.
- After sign-in, continue with the exact keyword/product being searched; do not make the user describe it again from scratch.

## Required inputs
- Product name/keywords in Vietnamese, English, and Chinese where findable.
- Sample photo/link, minimum spec, expected quantity, and target market.
- Target selling price if there is one; if not, mark it `UNVERIFIED` — do not invent one.

## Workflow
1. **Normalize keywords:** translate the product name into Chinese for 1688 and English for Alibaba; keep 2–4 keyword variants close to the spec.
2. **Search 1688 first:** scan relevant listings/suppliers; 1688 + Alibaba combined must total at least 50. Record link, shop/company name, price by quantity tier, MOQ, location, years in operation, factory/workshop label if the platform shows one, and transactions/reviews if available.
3. **Search Alibaba for cross-checking:** keep scanning until the combined 1688 + Alibaba total reaches at least 50 suppliers/listings. Record Verified Supplier/Trade Assurance if shown, USD price, MOQ, lead time, and delivery terms if available.
4. **Deduplicate and remove spec mismatches:** multiple listings from the same supplier count once in the main ranking; listings with the wrong material/format/use are demoted or removed, with the reason recorded.
5. **Score Supplier Score out of 100:** price/MOQ 30, spec match 25, supplier reliability 20, transaction/review signals 15, contactability/lead time 10. If data is missing, do not award full marks for that criterion and mark it `UNVERIFIED`.
6. **Rank the Top 5:** rank them and state each supplier's strengths, risks, and missing data. Do not call a supplier an original factory unless the platform/evidence proves it.
7. **Top 1 action note, ready to execute:** directly below the ranking table, state why Top 1 leads, the first RFQ questions to send, the spec/documents to request, the quantity tiers to quote, and the conditions that would disqualify Top 1. Do not contact suppliers or place orders without user approval.

## Required output
- A Top 5 ranking table with platform, supplier, link, price, MOQ, lead time if available, Supplier Score, data labels, and risks.
- 1688 and Alibaba figures kept separate; do not convert prices without stating the exchange rate and conversion date.
- **Top 1 Action Note:** immediate actions, a short sample RFQ, data to verify, and the stop gate before buying samples.
- A list of missing data and the smallest next step.

## Factory Audit (Stage 2 core — separates real factories from trading companies)
1. **Pre-Audit Criteria:** set the filter before searching. Example: 15 direct manufacturers in Guangdong/Zhejiang, ISO/BSCI, 3+ years export experience, on-time delivery >95%, trading companies excluded; output a comparison table. Works with Accio Work connected to the user's own Alibaba account; the user signs in themselves.
2. **Supplier Scorecard & Red Flags:** is this product the factory's main product or side OEM work? Cross-check homepage claims vs spec sheet vs old buyer reviews. Exact review count first, never a vague label; mine 1–3 star review content to find recurring product flaws.
3. **Live Verification (RFQ trap questions):** raw material source, mold lead time, live production-line video with today's date on paper. Flag evasive or inconsistent answers as red flags.
4. **Evidence folder:** quotes, certificate PDFs, and spec sheets collected into one folder with a summary file.
- Expert-over-expert detail rule: exact review counts, 1–3 star review content, repeat-buy and on-time percentages, MOQ price tiers. Missing data is labelled `UNVERIFIED`. Platform price is never landed cost.

## Free / Pro boundaries (this repo line — matches README)
- Free: 50+ suppliers, Top 5 ranking, Top 1 Action Note, basic RFQ.
- Pro 1 ($6): deep RFQ, same-spec price comparison, factory verification.
- Pro 2 ($20): factory audit scorecard, red flags, evidence system — the full version of this repo.
- Funnel to the full system **R&D - From Star to Hero V10 - Eng** (Pro 1 VND 500,000 / Pro 2 VND 1,000,000): Segment, Competitor Ads CTR, P&L, R&D. Those live in V10 and in their own repos, not in this repo.

## Critical errors
- Returning only an idea, with no suppliers/links/ranking, when the user asked for sourcing.
- Fabricating prices, MOQ, lead times, reviews, Verified Supplier status, or factory labels.
- Treating a 1688/Alibaba price as landed cost.
- Asking for a password/OTP through chat.
- Contacting a supplier, sending a delivery address, confirming an order, or ordering samples without approval.

## Mandatory update 17/12/2026 — Sheet 2 is the source data; minimum 50 suppliers
- **Sheet 2 (Supplier Ranking 1688 + Alibaba) is the most important sheet and the source data for the entire report.** Later sheets (Segment, STP, Beachhead, Top 3 Competitors, Scorecard, Test) must be derived from Sheet 2 data: supplier price/MOQ/spec/rating/repeat-purchase rate determine the price range, feasible materials/formats, margins, and the verdict. When Sheet 2 changes (supplier, price, MOQ, rating, repeat-purchase rate, spec), update every dependent sheet in the same pass; never leave later sheets holding old numbers.
- **Minimum volume: scan 50 or more suppliers/listings** across 1688 + Alibaba combined, stating the true total scanned, split by 1688/Alibaba, plus the keywords and number of pages viewed. Never present the Top 5 as if it were the total search result.
- **All 50+ suppliers live together on Sheet 2** — no separate sub-sheets. The top of Sheet 2 shows the total supplier count plus overview information, immediately followed by **the 5 best suppliers at the top of the table**, with the rest ranked below by score.
- **Top 5 priority criteria:** shop rating around/from **4.8** if the platform uses that scale, **over 1,000 shop ratings/reviews**, **repeat-purchase rate (回头率) preferably over 55%**; only then spec match, price/MOQ, OEM/private label, and SDS/MSDS. If the platform does not show a metric, mark it `UNVERIFIED` and use the equivalent metric the platform does have (1688: 好评率/回头率/transactions; Alibaba: store rating/review count) — never fabricate a 4.8 rating or a repeat-purchase rate.
- Public 1688 search is viewable without sign-in (for example `s.1688.com/selloffer/offer_search.htm?keywords=...&beginPage=1`); only ask the user to sign in in the browser when the page genuinely blocks prices/details.
- This rule applies to both Free and Pro, and to both the English and bilingual VI-EN editions. Free does not lock Sheet 2.
- Top 5 filter labels (17/12/2026): shop review/rating count **over 1,000 = PASS**; if a rating of ≥4.8 and repeat-purchase rate over 55% cannot yet be verified from the shop/detail page, mark them **NEEDS CHECK - REVIEWING** — not a generic UNCHECKED — and keep checking for Top 5 candidates.
- **Input file before running (17/12/2026):** input conditions must be collected before running a report: (1) product name/reference link + exact match or similar + spec; (2) purchase price range + desired quantity; (3) search platform — 1 of 4 options: Alibaba+1688 / Shopee+TikTok / all 4 / other; (4) report language — the entire report follows the declared language, no automatic bilingual output; (5) require the user to be signed in to 1688 & Alibaba/the websites in the browser to get live information; never accept passwords/OTPs through chat. If a required item is missing, ask for it or provide the input file; do not run yet.
- **Red warning at the top of the report (sheet 1/00):** "The user must be signed in to 1688 & Alibaba / the necessary websites after loading the skill, to get the most truthful data. If they forget, remind them; never load sloppy data." This line is shown in red immediately after the Free/Pro scope introduction line.
- **Shop reviews show the real number:** the shop review/rating count column always shows the actual number obtained; **passing (>1,000) in green text, not passing (≤1,000) in orange text**; only mark NEEDS CHECK - REVIEWING when opening the shop/detail page still does not show the number. Ratings/repeat-purchase rates likewise show the real number when obtainable.

## Consolidated rules confirmed 17/12/2026 (final edition; takes precedence over older conflicting content)
1. **Input file before running:** product name/link + exact or similar; purchase price range + quantity; search platform chosen from 4 options (Alibaba+1688 / Shopee+TikTok / all 4 / other); report language; whether the user is signed in to 1688 & Alibaba/the websites. If a required item is missing, do not run yet.
2. **Language:** the entire report follows the language the user declares. If Vietnamese is declared, everything is in Vietnamese, not bilingual. Bilingual only when bilingual is declared.
3. **Sign-in for live data:** require the user to be signed in to 1688 & Alibaba/the necessary websites after loading the skill, to get the most truthful data. If they forget, remind them; never load sloppy data. This warning line is shown in red on the first sheet, immediately after the Free/Pro introduction line.
4. **Sheet 2 is the most important source data:** 1688 + Alibaba suppliers, open in both Free and Pro. Later sheets are derived from Sheet 2; when Sheet 2 changes, update dependent sheets in the same pass.
5. **Volume:** scan 50 or more suppliers/listings, state the true total split by platform, keep everything together on Sheet 2, with the 5 best suppliers at the top of the table.
6. **Top 5 priority:** shop rating ≥4.8, shop reviews over 1,000, repeat-purchase rate preferably over 55%, then spec/price/MOQ/OEM/SDS.
7. **Shop reviews show the real number:** passing >1,000 in green text, not passing ≤1,000 in orange text; only mark NEEDS CHECK - REVIEWING when opening the shop/detail page still does not show the number. Ratings/repeat-purchase rates likewise show the real number when obtainable; if unverified, mark NEEDS CHECK - REVIEWING.
8. **Anti-duplication lane (18/12/2026):** this repo covers Stage 2 Sourcing only — supplier search, ranking, factory audit, RFQ. It does NOT contain Segment/STP (Stage 1 repo), Competitor Ads CTR (Stage 3 repo), or full landed-cost/P&L (manufacturing landed-cost repo). For those, show a locked preview + CTA to the matching repo / V10 Pro, never the full content. Brand line placement: Free at the top, Pro at the bottom.
- **Versioned file naming:** every report/input-file update must be renamed V2, V3, ... so the user can see the new edition; never overwrite under the same old name.
- **File versions (17/12/2026):** every user-requested update produces a new file with an incremented version (V2, V3, V4, ...) in the file name, **without overwriting older versions**. Keep the old files for comparison; state the newest version clearly at handoff.

## Third-party factory audit — our difference
We are an independent third party, so our factory audit is impartial in a way Alibaba's own agents are not. We select factories by the buyer's criteria — best price for the required spec, best real quality, lowest risk — not by platform priority. Alibaba's agents tend to prioritize Verified Suppliers; Verified Supplier is a good signal and we do not deny its value, but verified does not automatically mean best price, best quality, or best fit for your product. Our scorecard weighs verified status as one signal among many: exact review count, repeat-buy rate, on-time delivery, main-product fit, spec consistency, 1–3 star review flaws, and live verification answers. A non-verified factory that wins on buyer criteria can outrank a verified supplier, and we show the evidence either way.
