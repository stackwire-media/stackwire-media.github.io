# Stackwire Media — SEO & Editorial Growth Plan
**Plan date:** 29 November 2026  
**Working branch:** `seo/december-growth-plan`  
**Production status:** Unchanged. This plan and proposed changes are isolated from the live site.

## Goal
Build sustainable organic search visibility for Stackwire's US-first, UK-second English audience by improving existing pages, strengthening topical connections, and adding genuinely useful original analysis. Do not chase article count or promise ranking outcomes.

## Baseline

### Google Search Console
**Reporting window:** 30 October–26 November 2026 (latest complete 28-day window returned during this review).

- 547 search impressions and 41 clicks across all page types.
- The 41 clicks include the homepage, About page and category pages; they are not 41 article clicks.
- The payment gateway vs payment processor page received 245 impressions, 1 click, average position 74.3.
- Stablecoin rules for US founders: 98 impressions, average position 45.1.
- AI agent payments safely: 36 impressions, average position 20.8.
- Pricing AI features in SaaS: 31 impressions, average position 23.9.
- Merchant account: 20 impressions, 2 clicks, average position 5.9.
- Claude Code vs Cursor: 3 impressions, 2 clicks, average position 7.3.

Promising query-level signals in the same period:
- “How are AI analytics features priced as an add-on to core hosting plans?” — 5 impressions, average position 2.8.
- “How can a business safely enable AI agents to make purchases or payments?” — 14 impressions, average position 4.1.

These are small samples and average positions, not guaranteed fixed rankings.

### Google Analytics
**Reporting window:** 1–28 November 2026 (GA4 property timezone: America/Los_Angeles).

- 14 organic search sessions.
- 4 active users and 10 engaged sessions.
- No key events or transactions recorded in this report.
- No previous-period comparison was available in the returned data.

### Technical/indexing checks
- Google URL Inspection returned “Submitted and indexed” for the checked AI agent payments, AI feature pricing, RAG vs fine-tuning and Claude Code vs Cursor URLs.
- The checked pages were allowed to be crawled and indexed.
- The USDC payments page is indexed, but its declared canonical and Google's selected canonical differed in the inspection result. Recheck the live page and current repository source before changing anything.
- Keep the existing clean URLs, redirects, sitemap, DNS, hosting, GTM, GA4 and Search Console configuration unchanged unless a separate verified issue requires a proposed fix and approval.

## Strategy and priorities

### Priority 1 — Improve pages with early search traction
1. **AI agent payments safely** — strengthen the practical decision framework: permissions, approval thresholds, supplier-change verification, exceptions and audit trail. Add relevant internal links to AI cost and pricing guides where contextually useful.
2. **Pricing AI features in SaaS** — make the unit-economics explanation more actionable: cost per successful task, included allowance, overage logic, gross-margin sensitivity and transparent assumptions. Link to the AI API cost and AI agent cost guides.
3. **Payment gateway vs payment processor** — do not create another page targeting the same query. Review the existing page's intent match, opening answer, transaction explanation, provider-role distinctions and useful diagrams. Its impressions are real, but its average position is weak; changes must add value rather than merely repeat the keyword.

### Priority 2 — Add original value, not filler
For each priority article, look for at least one defensible improvement:
- A transparent worked calculation with assumptions.
- A practical comparison or decision table.
- A reproducible workflow or checklist.
- A clearly labelled editorial test, only if the test was actually performed.
- A sourced update explaining what changed and when.

Never invent survey results, benchmarks, customer stories, hands-on tests or performance claims. Clearly label illustrative examples.

### Priority 3 — Build connected topic clusters
- **SaaS & AI:** AI agent payments, AI agent cost per task, AI API costs, AI feature pricing, RAG vs fine-tuning and coding-tool comparisons.
- **Finance & Fintech:** merchant accounts, processor selection, gateway fees and payment architecture.
- **Crypto & Web3:** expand selectively around business stablecoin payments, custody, treasury and settlement only after keyword and SERP validation.

The current article inventory is recorded separately and must be checked before any new topic is approved. Avoid duplicate pages and overlapping search intent.

### Priority 4 — Strengthen trust and editorial clarity
- Make author/editorial responsibility clear and consistent.
- Keep the editorial policy and contact information easy to find.
- Cite primary sources for regulatory, product and pricing claims.
- Add publication/update dates only when a substantive review has occurred.
- Explain assumptions, limitations and geographic availability.

## 30-day execution sequence

| Sequence | Work | Completion evidence |
|---|---|---|
| 1 | Verify live canonical/indexing behaviour against repository clean-URL pages | URL Inspection plus live HTML checks; no redirect or DNS changes |
| 2 | Improve AI agent payments article and add contextual internal links | Reviewed diff; all links resolve; facts and sources checked |
| 3 | Improve AI feature pricing article with transparent unit-economics examples | Formula and assumptions checked; calculator behaviour tested if changed |
| 4 | Review payment gateway comparison against actual query intent and SERP | SERP notes and a page-specific edit brief |
| 5 | Map internal links across existing clusters | Link map; no orphan or duplicate-target pages introduced |
| 6 | Research new Crypto & Web3 opportunities | Country-specific keyword metrics and SERP intent reviewed before drafting |

## Measurement

Review every 28 days using the same date window and property:
- Search Console clicks and impressions by page and query.
- Query position trends for the two promising AI queries.
- Article-page clicks and CTR, not just sitewide totals.
- US and UK performance separately.
- GA4 organic sessions and engaged sessions.
- Indexed status and canonical consistency for changed URLs.

Success means a sustained improvement in relevant non-branded impressions, clicks, article engagement and target-query positions. Do not judge the work from one-day movements or a single average-position figure.

## Guardrails
- Work on this branch only until reviewed.
- Do not deploy, merge or publish without explicit approval.
- Do not alter DNS, Cloudflare, Vercel project settings, redirects, analytics, GTM, Search Console or existing URL structure as part of routine content optimization.
- Preserve existing article URLs and useful content.
- Validate every factual update against reliable sources.
- Do not claim an SEO change caused a ranking increase without evidence.

## Initial implementation review (29 November 2026)
The first code review found that the priority articles already contain contextual internal links:
- AI agent payments links to AI agent cost per task and payment gateway vs processor.
- AI feature pricing links to AI API costs, AI agent cost per task and RAG vs fine-tuning.
- Payment gateway vs processor links to payment gateway fees, merchant accounts and processor selection.

Therefore, do not add duplicate “related articles” blocks. The internal-link work should be a quality audit: verify anchor context, destination relevance, reciprocal paths where useful, and whether any important pages are still isolated.

The payment gateway comparison has already been expanded with a responsibility map and contract/integration warning signs. Its weak average position should not trigger a generic rewrite. First compare its search queries and live US SERP against the page's actual sections, then make only evidence-led changes.

**Technical recheck:** USDC payments remains indexed. Google's last recorded crawl is 19 November 2026 and selected the www clean URL, while the inspected user canonical from that crawl was the apex clean URL. The current repository page declares the www clean URL. This is a stale-crawl discrepancy, not enough evidence for a code or redirect change; recheck after Google recrawls. The payment gateway comparison is indexed with matching www clean canonical and was last crawled 25 November 2026.

**Search-query diagnosis:** the payment gateway page's main query family is consistently around positions 60–96, including 109 impressions for the exact head term at average position 81. This indicates a ranking/competition and authority problem more than a snippet CTR problem. Avoid changing title/meta alone or adding another overlapping article. Next, compare the live US SERP and competing page types before selecting a content change.

No production code or technical settings have been changed. The plan document is the first committed implementation on this isolated branch.


## Master content inventory

The full editorial source of truth is now maintained in [Stackwire Media — Master Content Inventory & Editorial Roadmap](./stackwire-content-master-plan.md). It records all 12 existing articles, their current coverage and performance, one-time improvement requirements, the recovered keyword backlog, new Finance & Fintech opportunities, publishing workflow and article-freeze policy. Update that master file when content status or keyword decisions change; do not maintain a separate competing article list here.
