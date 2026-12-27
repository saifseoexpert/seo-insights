# Guide: Setting Up and Reading Google's AI Performance Reports

## Search Console, the API and GA4, step by step (as of December 27, 2026)

**Date:** December 27, 2026  
**Type:** Evergreen how-to guide (not a news post)  
**Author:** Saif Ullah, SEO Expert & Digital Marketer

---

## Why this guide

There was no new Google announcement after my last post, so this is a practical guide that pulls together the facts I verified over December. It shows how to **set up and read the AI Overviews and AI Mode data** Google now provides, and how to **avoid common mistakes**. Facts come from Google's own announcements (December 1 and 9) and Search Engine Journal's report on GA4 (December 10). Anything I could not verify is marked.

---

## 1. What the AI performance data is (and is not)

- **Covers:** clicks, impressions and CTR from **generative AI features in Google Search** (AI Overviews and AI Mode, combined) and **generative AI features in Discover**.
- **Search types:** Web (text), Web multimodal and Discover.
- **History:** backfilled to **May 18, 2026**.
- **Does not include:** average position, individual queries (Google uses **query groups** instead), or a split between AI Overviews and AI Mode. Third-party guides say it also excludes the Gemini app.
- **Already inside your normal totals:** AI clicks were counted in your regular Search Performance report before December 1. The new report **isolates** them. **Do not add AI clicks on top of Web totals.**
- **Regular (non-AI) clicks = Web clicks minus AI clicks.** This is an **estimate**, not an official metric.

## 2. Step-by-step setup

### A. In Search Console (all verified properties)
1. Open **Performance > Search results** and find the **Generative AI** view (per third-party guides; the label may differ slightly).
2. Toggle **clicks, impressions and average CTR** above the chart.
3. Slice by **page, country, device and date**, as in the main report.
4. Open the **Insights** report and look for the **"Generative AI features" card** (query groups and impression share). It is **rolling out gradually**, so it may not be visible yet.
5. Check **Discover** separately.

### B. Platform properties and property groups (if you have social profiles)
1. Verified **Instagram, TikTok, X and YouTube** properties get their own generative AI reports.
2. **Property groups** are created **automatically** for accounts with **at least two related verified properties, including at least one platform property**. Rollout is gradual.
3. I have **not** read Google's help pages on how to verify platform properties, so follow those pages and don't assume your accounts qualify.

### C. Search Console API (December 9)
1. Add the optional **`scope` parameter** with the value **`generativeAi`** to your Search Analytics query.
2. It returns **clicks, impressions and CTR** only, with dimensions and filters that match the Search and Discover generative AI reports.
3. If a property has **no AI impressions**, the response returns **no rows**.
4. **Platform properties** work in the **Sites** and **Search Analytics APIs** and are included in the **BigQuery bulk export**. You can't add or remove them through the API.
5. Existing integrations **keep working** without changes.

### D. Google Analytics 4 (December 10)
1. **Link your GA4 web data stream to the Search Console property.**
2. The **Search Console collection is unpublished by default**. Open **Library**, then **publish** it.
3. Find the new report under **Reports > Search Console > Generative AI**.
4. It shows **impressions, clicks and CTR per page**, defined the same way as in Search Console, from May 18, 2026. Expect about a **48-hour delay**.

## 3. A simple monthly reporting template

For each site, record these once a month:

| Metric | Where to get it | Note |
|---|---|---|
| Web clicks | Search Console > Performance (Web) | Includes AI |
| AI clicks | Generative AI report | Part of Web clicks |
| Regular clicks (estimate) | Web minus AI | Label as an estimate |
| AI share of Web clicks | AI / Web | Track the trend |
| AI impressions | Generative AI report | Exclude Nov 9-11 |
| AI CTR | AI clicks / AI impressions | A diagnostic, not a target |
| Top 10 pages by AI clicks | Generative AI report by page | Look for patterns |
| Conversions from AI-referred sessions | GA4 | The number that matters |

**Compare periods of equal length**, annotate known events, and show **AI and Web separately**.

## 4. How to read it without fooling yourself

- **Use the same dates and search type** in both reports.
- **Remove November 9-11** from impression comparisons. Google confirmed a logging error that lowered impressions in the Generative AI report on those days.
- **Know the other data events:** the **branded query filter** changed on **December 5**; some sites reported **bot clicks** in the Performance report from about **October 31**; and **third-party rank trackers** were unreliable for part of the autumn.
- **Don't compare AI CTR with Web CTR as if they are the same thing.** An AI "impression" is not defined like a classic impression, and AI CTR is not directly comparable.
- **Weighted vs per-site numbers differ.** Google said about **50% of sites** with daily AI impressions saw higher CTR from AI than from Search overall (a count of sites), while a ten-site check found **2.7% AI CTR vs 7.1% for web search** (a weighted average). Both can be true.
- **Expect big differences by page type and device.** Early studies reported lists and comparisons earning more AI clicks, and homepages lower. One study summary reported higher AI CTR on mobile. Test this on your own data.
- **Wait for enough data.** Use **28 days or more**, and keep **core update dates** in your log (Nov 10-24, Dec 2-18, plus the January 2027 update when it comes).
- **Don't treat AI visibility as a replacement for lost traffic.** In one nine-site study, AI clicks offset only about **4%** of estimated regular click losses. That is a small sample, so check your own sites.

## 5. Common mistakes

1. **Adding AI clicks to Web clicks** (double counting).
2. **Comparing AI CTR to total CTR** and concluding AI is "better" or "worse" without context.
3. **Using impressions from November 9-11** in comparisons.
4. **Reporting one week of data** as a trend.
5. **Ignoring query groups** because individual queries are missing.
6. **Promising clients AI placement.** Nobody can guarantee it.
7. **Forgetting to publish the GA4 Search Console collection**, then wondering why the report is missing.
8. **Assuming every property has every feature** on day one. Several parts are rolling out gradually.

## 6. Quick FAQ

**Can I see which questions triggered AI answers?** No. Google shows **query groups**, not individual queries.

**Can I separate AI Overviews from AI Mode?** Not in these reports, per the sources I read.

**Does the Gemini app count?** Not according to third-party guides.

**Is the data in BigQuery?** The bulk export includes **platform properties**. I did not verify whether web property AI data is in the export, so check Google's documentation.

**Does it include other AI tools such as ChatGPT?** No. These reports cover **Google Search and Discover**. For ChatGPT, see the **Business Hub** analytics (mentions and clicks, where available) and your **GA4 referral data**.

## 7. A 30-minute setup checklist

- [ ] Open the Generative AI report for each property and save a screenshot with the date
- [ ] Export the **last 28 days by page** and the **first and last four weeks** since May 18
- [ ] Link **GA4 to Search Console** and publish the collection
- [ ] Add `scope=generativeAi` to any API or dashboard that reports Search data
- [ ] Create the **monthly template** above for each site
- [ ] Add **annotations**: Nov 9-11 (logging error), Dec 5 (branded filter), core update dates
- [ ] Check **platform property** options if you have social profiles
- [ ] Tell clients what the numbers **can and cannot** show

---

## Sources

- Google Search Central, Deeper insights into your Search generative AI and property group performance in Search Console (Dec 1, 2026): https://developers.google.com/search/blog/2026/12/search-generative-ai-insights
- Google Search Central, Generative AI performance data and platform properties in the Search Console API (Dec 9, 2026): https://developers.google.com/search/blog/2026/12/search-console-api-ai-platforms
- Search Engine Journal, Google Puts AI Overview & AI Mode Clicks In GA4 & Search Console API: https://www.searchenginejournal.com/google-ai-overview-ai-mode-clicks-ga4-search-console-api/601140/
- Search Engine Journal, Google Reveals AI Click Data & How It Picks Sources, SEO Pulse (Dec 5, 2026): https://www.searchenginejournal.com/seo-pulse-google-ai-click-data-how-it-picks-sources/600184/
- Searchable, Search Console now shows AI Overview and AI Mode clicks: what you get and what's still missing: https://www.searchable.com/blog/search-console-ai-overview-clicks
- iPullRank, Google finally put AI clicks in Search Console, but don't let them become your KPI: https://ipullrank.com/search-console-ai-clicks
- Kevin Indig, Growth Memo (Dec 7, 2026): https://www.growth-memo.com/p/everything-we-ever-wanted-to-know
- Search Engine Roundtable, Daily Search Forum Recap: December 7, 2026 (branded query filter, googsrc=ai-uk): https://www.seroundtable.com/recap-12-07-2026-42698.html

*Limitations: The menu labels in Search Console and GA4 come partly from third-party guides, so they may differ slightly in your account. I have not read Google's help pages on platform properties or checked whether web AI data is in the BigQuery export. The AI CTR and click-offset figures come from small early studies. This guide is accurate as of December 27, 2026 and may change as Google's rollout continues.*

---

I help businesses grow organically through technical SEO, on-page optimization and data-driven content strategy.

- X: [@saifseoexpert](https://x.com/saifseoexpert)
- Portfolio: [behance.net/saifcreatives](https://behance.net/saifcreatives)
