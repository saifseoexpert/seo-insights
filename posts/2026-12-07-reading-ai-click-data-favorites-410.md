# SEO News Deep Dive: December 7, 2026

## How to Read Google's New AI Click Data Without Fooling Yourself

**Date:** December 7, 2026  
**Topics:** Why AI CTR Numbers Disagree, A Safe Way to Compare Your Own Data, Favorites (Preferred Sources + Discover Follows), 404 vs 410, December Core Update Status  
**Author:** Saif Ullah, SEO Expert & Digital Marketer

---

## TL;DR

Search Console has now shown AI Overviews and AI Mode clicks for about a week, and the early numbers contradict each other. One source says AI features beat normal search on CTR for half of all sites. Another found the opposite across ten sites. Both can be true, because they measure **different things**. This post explains how to read the figures properly, and covers three other practical updates: **Favorites**, **404 vs 410**, and the status of the **December core update**.

*My last published post was dated December 5. This one covers December 5-7.*

---

## 1. Why the AI CTR numbers disagree

As summarised by Search Engine Journal (December 5) and other sources:

| Claim | Source | What it actually measures |
|---|---|---|
| **50% of sites** with daily impressions in AI features see a **higher CTR from them than from Search overall** | Google | A **share of sites**, with each site counted once, big or small. Google has an interest in how its AI features look |
| **2.7% AI CTR vs 7.1% for web (text) search** | Nati Elimelech, 10 sites, ecommerce left out, Oct 30 to Nov 28 | A **combined, impression-weighted** average, so bigger sites count more |
| **0.09% to 4.74%** | Early posts by SEOs, summarised by a news digest | A **range across sites and queries** |
| **AI features drove 19.8% of her Google clicks in November 2026, up from 7.8% in June** | Marie Haynes (summarised second-hand) | The **share of one site's clicks** that came from AI features, not CTR |
| **24.5K clicks, 1.18M impressions, 2.1% CTR** | Google's own sample screenshot | An **illustrative example** |

So "50% of sites do better" and "AI CTR is lower overall" are **not in conflict**. One counts sites, the other weights by impressions.

**One more catch:** Elimelech's window (Oct 30 to Nov 28) includes **November 9-11**, when a **logging error lowered impressions** in the AI report. Google's anomaly note names only impressions, so the error would **raise** his AI CTR for those days. His real AI CTR could be a little lower than 2.7%. (SEJ makes this same point.)

## 2. A safe way to compare your own numbers

Following the reasoning in SEJ's article, with a few steps of my own:

- [ ] **Match the date range and search type** in both reports (AI report vs Search results), so you compare like with like.
- [ ] **Remove November 9-11** from any AI impression or CTR comparison.
- [ ] Remember your **total Search numbers already include AI data**, so you are comparing AI CTR against a **total that contains AI**, not against non-AI results alone.
- [ ] Look at **page-level** results. Pages like comparisons and "best of" lists tended to earn more AI clicks in early reports.
- [ ] Track **AI clicks as a share of total clicks**, month by month, as one line in your reports. A rising or falling share tells you more than a single CTR.
- [ ] Wait for **at least 28 days of clean data** before drawing conclusions, and annotate known events (the November core update, the December core update, Black Friday).
- [ ] Don't present AI CTR to a client as a goal. It is a **diagnostic**.

## 3. Preferred Sources and Discover follows become "Favorites"

Per Search Engine Journal, citing Google's documentation:

- Google is merging **Preferred Sources** (in Search) and **Discover follows** into one feature called **Favorites**. A reader's choice will apply across **Top Stories, Discover and AI features in Search**.
- **Existing selections and follows convert automatically.**
- For your site to show up as a **favorite in AI Mode and AI Overviews**, it must be **included through the Search generative AI control** in Search Console. In plain terms: if you have opted out of AI features, you can't appear as a favorite there.
- **JavaScript buttons that were not customised** will show the new branding without code changes. If you use **custom button designs or deeplinks with "Preferred Sources" wording**, Google recommends changing them to **"Add to favorites"**.
- Another summary says Google states favorited sites are **more likely to appear as a supporting link** in AI Mode and AI Overviews. I did not read that wording in Google's own page, so verify it.

**What to do:**
- [ ] If your site has "follow" or "preferred source" buttons, **update the wording and links**.
- [ ] Check that you have **not opted out** of Search generative AI features unless you chose to.
- [ ] Ask loyal readers and customers to **add you as a favorite**, where it fits your audience.

## 4. 404 vs 410: what Google now says

On November 27, Google moved its 404 guidance from the Search Console Help Center into its **crawling errors guide** and added a note, summarised by SEJ:

- A **410 (Gone)** on a removed page **"generally leads to less frequent crawling"**.
- For **indexing**, Google treats **404 and 410 the same**.
- The guide does **not** say how much less often 410 URLs are crawled.
- Already-crawled **404 URLs** listed in Search Console **"don't meaningfully consume crawl budget"**.
- Whichever you use, **remove those pages from your sitemaps** and **don't block them with robots.txt**.

**What to do:**
- [ ] For permanently removed pages (such as discontinued products), a **410** is a reasonable choice. A **404** is fine too.
- [ ] Remove removed URLs from **XML sitemaps**.
- [ ] Don't use robots.txt to hide removed pages, since Google must be able to crawl them to see the status code.
- [ ] Don't panic about 404 reports in Search Console.

## 5. How Google's AI features pick links: reminder

SEJ's weekly roundup points to two Google documents, both of which I summarised on November 25 and December 5: the page on how AI features **choose and link sources** (added November 24), and the **AI optimisation guide**, updated December 1 and 2. The guide tells sites to keep important information **accurate and up to date**, and to use the new Search Console data to study **pages with relatively high CTR** and check **impression share** for core topics.

**What to do:** if your impression share is low for a topic central to your business, **review the page for accuracy, freshness and clarity** first.

## 6. Report: Google's roadmap for an AI-driven Discover

Business Insider, as summarised by SEJ, reports Google's internal Search roadmap says it is "re-inventing" Discover to be driven by AI, even covering topics no one has written about. The roadmap reportedly also says publishers, creators and human perspectives remain a **core differentiator**. **Google declined to comment**, and the report gives **no timing**.

Use the **Discover generative AI report** in Search Console (which now has clicks and CTR) to see how your pages appear today.

## 7. Status check: the December core update

- Google preannounced it on **November 24** and said it is **scheduled for December 2026**.
- Trackers that checked the Search Status Dashboard reported **no start** as of **December 2** and **December 5**. Google says it will confirm the start on the day.
- **One tracker website lists it as "ongoing since November 24".** That looks like it is counting the preannouncement as a start, so treat it as **unverified** and check the dashboard yourself.
- For context from the same trackers, 2026 core updates ran about **12-14 days**, and a separate **February 2026 Discover core update** ran **February 5 to 27** (about 21 days, Discover only).

**What to do:** save a clean baseline, annotate the start date when Google confirms it, and wait a full week after completion before comparing, as I described on November 25.

## 8. Headline-level items

I saw only headlines or short summaries for these:
- **Google Ads confirms exact and phrase match keywords can now show ads inside AI Overviews and AI Mode** when intent is clear (Search Engine Roundtable, December 3).
- **Nectiv, using Similarweb data**: AI Mode was **6.8% of Google searches in October 2026**, up from **1.2%** a year earlier. Vendor data, so treat with caution.
- **Search Console average position dropped on November 28**, and SEJ suggests scrapers are the likely cause. I did not read the full article.
- SEJ also published a piece saying **Google, OpenAI and Microsoft now report AI visibility, and each counts something different**.
- Google's Rajan Patel confirmed the **AI Mode navigational site panel** for brand searches that I covered on December 5.

---

## Key takeaway

New data makes mistakes easier, not harder. **Match your date ranges, remove the known bad days, compare like with like, and treat AI CTR as a diagnostic**, not a goal.

## This week's checklist

- [ ] Compare AI CTR to total CTR on matching dates, excluding November 9-11
- [ ] Track AI clicks as a share of total clicks each month
- [ ] Update "follow" or "Preferred Sources" buttons to "Add to favorites"
- [ ] Confirm you have not opted out of Search generative AI features by accident
- [ ] Use 404 or 410 for removed pages, remove them from sitemaps, and don't block them in robots.txt
- [ ] Review pages with low impression share on your core topics
- [ ] Save a clean baseline before the December core update
- [ ] Check the Search Status Dashboard for the December start date

---

## Sources

- Search Engine Journal, Google Reveals AI Click Data & How It Picks Sources, SEO Pulse (Dec 5, 2026): https://www.searchenginejournal.com/seo-pulse-google-ai-click-data-how-it-picks-sources/600184/
- Search Engine Journal, Google's New AI Click Data: Early Numbers From Real Websites: https://www.searchenginejournal.com/google-ai-ctr-vs-web-search-10-site-check/599708/
- Search Engine Journal, Google Merges Preferred Sources & Discover Follows Into Favorites: https://www.searchenginejournal.com/google-merges-preferred-sources-discover-follows-favorites/599557/
- Search Engine Journal, Google Moves 404 Guidance To Search Central, Adds A 410 Crawl Note: https://www.searchenginejournal.com/google-404-guide-410-crawl-frequency/599287/
- Google Search Central, Deeper insights into your Search generative AI and property group performance (Dec 1, 2026): https://developers.google.com/search/blog/2026/12/search-generative-ai-insights
- Google Search Central, Favorites documentation: https://developers.google.com/search/docs/appearance/favorites
- Optimize for SEO, Google's December Core Update: How to Prepare (checked Dec 5): https://optimizeforseo.com/blog/google-december-core-update
- Digitalxacademy, Google December 2026 Core Update (core update history incl. Feb 2026 Discover update): https://digitalxacademy.com/google-december-2026-core-update-what-you-need-to-know/
- DevakaTalk, SEO News digest (Dec 7, 2026): https://devakatalk.com/seo-news/
- Keywords Everywhere, Marketing News (Dec 7, 2026): https://keywordseverywhere.com/news/

*Limitations: The AI CTR figures come from one SEJ article (which I read in full) and short summaries of other people's posts, and I did not verify them. Marie Haynes's figures are second-hand. The Favorites "supporting link" wording comes from a summary, not Google's own page. The February 2026 Discover update dates come from a third-party site. Section 8 is headline level only. Steps marked as mine are not from Google.*

---

I help businesses grow organically through technical SEO, on-page optimization and data-driven content strategy.

- X: [@saifseoexpert](https://x.com/saifseoexpert)
- Portfolio: [behance.net/saifcreatives](https://behance.net/saifcreatives)
