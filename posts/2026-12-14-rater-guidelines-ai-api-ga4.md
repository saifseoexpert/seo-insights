# SEO News Deep Dive: December 14, 2026

## Rater Guidelines Add "Multi-Part Queries", AI Data Reaches the Search Console API and GA4, and the Core Update Is Still Pending

**Date:** December 14, 2026 (newest sources I found are dated December 13)  
**Topics:** Google's Quality Rater Guidelines Update, Multi-Part Queries, Outdated and Misleading Content, Search Console API and GA4 AI Data, Core Update Status  
**Author:** Saif Ullah, SEO Expert & Digital Marketer

---

## TL;DR

Three things since my December 11 post. (1) Google updated its **Search Quality Rater Guidelines** for the first time in about 15 months, adding guidance on **multi-part queries** and on **outdated and misleading content**. (2) The new **AI click data** is now available through the **Search Console API and Google Analytics 4**. (3) The preannounced **December core update still had not started** as of the latest sources I found.

---

## 1. Google updates the Search Quality Rater Guidelines (December 10)

Google published a new version of the guidelines for its human quality raters on **December 10, 2026**. Per Search Engine Land and Search Engine Roundtable:

- It is the **first update in about 15 months**. A third-party write-up says the document grew from **182 to 189 pages**.
- Google called it a **"minor update"** that clarifies query interpretation and adds guidance for multi-part queries, and told Search Engine Roundtable it **makes no change to its rating guidance**.
- Google's own change log lists three items:
  1. Clarified guidance on **query interpretation and intent**, new **Needs Met** rating guidance for **multi-part queries**, and simplified sections of the Needs Met guideline.
  2. New **Page Quality** guidance on **outdated content** and **mildly misleading content**.
  3. Minor changes throughout (refreshed language, removed outdated examples).

What third-party write-ups say about the new sections (I did not read the full PDF myself):
- **Multi-part queries** (section 12.7.6) are searches that combine several ideas. Raters are told such queries usually have **one interpretation and one intent**, and that the best result satisfies **all or most parts together**. Google's example is a quiet comfort food restaurant for dinner tonight where you can bring your dog.
- A new **"Highly Meets+"** rating is described for results that almost fully satisfy a query that has two strong intents.
- **Outdated content** guidance, which commentators say covers pages that look fresh through **fake dates**, and a new **Low rating for mildly misleading main content** (section 5.2.3).
- Commentators connect this to the **December core update**, which Google described as improving how it ranks **longer and more complex questions**. Glenn Gabe noted the guidelines landed right before the core update. That link is **speculation**, not a Google statement.

**Important:** Rater guidelines are instructions for the people who **evaluate** search results. They are **not a list of ranking factors**, and raters' ratings don't directly change the ranking of a page.

**What to do (my suggestions, based on the changes):**
- [ ] For your key pages, ask: **does this page answer every part** of what a customer would ask in one search (location, price, requirement, timing, restriction)? Add the missing parts, clearly.
- [ ] **Update outdated pages properly.** Change the facts first. Only change the **date** when the content really changed. Don't use fake freshness.
- [ ] Check **claims** about products, results and expertise. Remove overstatements, and add evidence or sources.
- [ ] Show **who wrote** the content and why they are qualified.
- [ ] Don't treat the guidelines as a checklist to "optimise" for. Use them to review quality honestly.

## 2. AI performance data now reaches the Search Console API and GA4

In my December 5 post, a third-party guide said AI data was not yet in the Search Console API. **That has now changed.**

**Search Console API (December 9, per Google's announcement):**
- A new optional **`scope` parameter** set to **`generativeAi`** returns **clicks, impressions and CTR** from generative AI features (AI Overviews and AI Mode in Search, and generative AI features in Discover).
- Available for **Web (text), Web multimodal and Discover** search types.
- **Historical data goes back to May 18, 2026.**
- As in Search Console, **no average position and no query-level breakdowns**. Supported dimensions and filters match the Search and Discover generative AI reports.
- If a property has **no AI impressions** in the period, the response returns **no rows**.
- **Platform properties** (verified Instagram, TikTok, X and YouTube) are now supported in the **Sites API and Search Analytics API**, and are included in the **bulk data export to BigQuery**. Historical data starts from the date you verified the property. You **cannot add or remove** platform properties through the API.
- Existing integrations **keep working without changes**.

**Google Analytics 4 (December 10, per Search Engine Journal):**
- GA4 now has a **Generative AI report** showing **impressions, clicks and CTR** from AI Overviews and AI Mode **for each page**. Data comes from a **linked Search Console property**, defined the same way as in Search Console, and starts no earlier than **May 18, 2026**.
- The report appears once a **GA4 web data stream is linked** to a Search Console property. The Search Console collection starts **unpublished**, and you publish it from **Library**. It then appears under **Reports > Search Console > Generative AI**.
- Search Console data reaches GA4 about **48 hours** after Search Console collects it.

**Limits (from third-party summaries):** the data **can't separate AI Overviews from AI Mode**, doesn't show **what the AI answer said** about you, and doesn't show **which questions triggered it**.

**What to do:**
- [ ] If you use dashboards (Looker Studio, scripts, BigQuery), add `scope=generativeAi` to pull **AI clicks, impressions and CTR by page**.
- [ ] In GA4, **link your Search Console property** and publish the Search Console collection so AI metrics sit next to your sessions and conversions.
- [ ] Remember the earlier data warnings: **exclude November 9-11** from impression comparisons, and treat **AI CTR as a diagnostic**, not a goal.
- [ ] If you manage a brand with social profiles, **check platform property eligibility** and verification in Search Console. I haven't read those help pages.

## 3. Core update status: still not started

- Google preannounced the **December 2026 core update** on November 24 and said it would announce the start **on the day**.
- Search Engine Roundtable reported heavy **volatility on December 10-11**, which Google had not linked to any update, after the **December 8-9 spam update**.
- As of **December 11-13**, third-party trackers and blogs that checked the Search Status Dashboard reported the core update **still had not started**. One blog updated on December 13 says the dashboard shows only the November 24 notice. I could **not open the live dashboard myself**, so check it before telling a client that the update has started.
- Some tracker websites list it as "active" because the dashboard briefly showed the pre-announcement entry as active. Google told Search Engine Roundtable three times that it was **not live**.
- One commentator notes that in March 2026 Google started a core update **two days after a spam update ended**, so Google does not need a long gap.
- Small signal: Google **removed its Seasonal Holidays Doodle** on December 13, which normally stays up all month. No link to any update has been suggested.

**A calm plan:**
- [ ] Keep **annotating** known dates: December 5 (branded filter change), December 8-9 (spam update), December 10-11 (volatility).
- [ ] Hold large site changes until the core update starts and finishes.
- [ ] When Google confirms the start, **annotate that date**, then wait a **full week after completion** before comparing.
- [ ] Save a clean **28-day baseline** now.

## 4. Headline-level items

I saw only headlines or short summaries for these:
- **Chrome is testing routing some AI Mode queries to Google Search** (Search Engine Watch).
- A LinkedIn post by Luca Senatore says **ChatGPT is building its own review platform for local businesses**. I could not verify this, and OpenAI has not announced it in anything I read. Treat it as **unconfirmed**.
- Google posted its **2026 year-end Search trends** (Search Engine Roundtable video recap, December 11).
- Google's **Demand Gen** December updates and the continued rollout of **ChatGPT Ads** features (agent chats, business agent links) were covered by Search Engine Land and Search Engine Roundtable.

---

## Key takeaway

Google is giving us **better measurement** (AI clicks everywhere you work) and **clearer hints about quality** (multi-part questions, honest freshness, no exaggeration). The best response is not a trick, it is to make your most important pages **complete, accurate, current and clearly authored**, and to measure with care.

## This week's checklist

- [ ] Review your top pages for multi-part questions customers actually ask
- [ ] Fix outdated facts and avoid changing dates without changing content
- [ ] Link GA4 to Search Console and publish the Generative AI report
- [ ] Pull `scope=generativeAi` data through the API if you build dashboards
- [ ] Exclude November 9-11 from AI impression comparisons
- [ ] Check the Search Status Dashboard daily for the core update start
- [ ] Save a clean baseline and keep annotating known dates
- [ ] Verify business ownership in ChatGPT Business Hub if it is available to you

---

## Sources

- Search Engine Land, Google search quality raters guidelines updated for multipart queries (Dec 10, 2026): https://searchengineland.com/google-updates-search-quality-raters-guidelines-updated-for-multipart-queries-504142
- Relevant Audience, Google rater guidelines add outdated content and fake date rules: https://www.relevantaudience.com/seo/google-rater-guidelines-outdated-content-fake-dates/
- SEO Kreativ, Quality rater guidelines December 2026: https://www.seo-kreativ.de/en/blog/google-quality-raters-update_9-25/
- Search Agency, What Google's December 2026 rater guidelines update means for your website: https://search.agency/blog/google-quality-rater-guidelines-december-2026
- Grixhub, Google Quality Rater Guidelines update December 2026: https://grixhub.com/google-quality-rater-guidelines-december-2026/
- Google Search Central, Generative AI performance data and platform properties in the Search Console API (Dec 9, 2026): https://developers.google.com/search/blog/2026/12/search-console-api-ai-platforms
- Search Engine Roundtable, Google Search Console API access for AI performance data and platform properties: https://www.seroundtable.com/google-sc-ai-api-access-42726.html
- Search Engine Journal, Google Puts AI Overview & AI Mode Clicks In GA4 & Search Console API: https://www.searchenginejournal.com/google-ai-overview-ai-mode-clicks-ga4-search-console-api/601140/
- Semrush, Google Search Console API adds AI performance data: https://semrush.com/blog/search-console-api-ai-performance-data
- Search Engine Roundtable, Daily Search Forum Recap: December 11, 2026: https://www.seroundtable.com/recap-12-11-2026-42745.html
- Search Engine Roundtable, Google Pre-Core Update Search Volatility Hits Hard (Dec 11, 2026): https://www.seroundtable.com/google-pre-core-update-volatility-42744.html
- Nazmul Nikhil, December 2026 core update: how to prepare (updated Dec 13): https://nazmulnikhil.com/blog/google-december-2026-core-update/

*Limitations: Google's quality rater guideline details come from news reports and third-party write-ups, and I did not read the PDF. The API details come from Google's announcement and third-party summaries. The core update status comes from trackers and blogs, since I could not open the live Search Status Dashboard. The ChatGPT review platform claim is unverified. Comments from named people are their own views. My suggestions are not Google's.*

---

I help businesses grow organically through technical SEO, on-page optimization and data-driven content strategy.

- X: [@saifseoexpert](https://x.com/saifseoexpert)
- Portfolio: [behance.net/saifcreatives](https://behance.net/saifcreatives)
