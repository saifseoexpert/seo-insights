# SEO News Deep Dive: December 5, 2026

## AI Clicks Arrive in Search Console, Plus This Week's Technical and Search Feature Updates

**Date:** December 5, 2026  
**Topics:** AI Clicks and CTR in Search Console, AI Query Groups, Reports for Social Profiles, Property Groups, Early CTR Data, AI Mode Navigational Card, robots.txt Documentation Fix, Domain History, Search Live, Favorites  
**Author:** Saif Ullah, SEO Expert & Digital Marketer

---

## TL;DR

The big story is measurement. On **Tuesday, December 1**, Google started showing **clicks and click-through rate (CTR) from AI Overviews and AI Mode in Search Console**, plus AI reports for **Instagram, TikTok, X and YouTube** profiles and a combined **property group** view. Early CTR numbers posted online vary wildly, so read them with care. This post also covers the smaller but practical updates from **December 3-4**: a new AI Mode navigational card, a corrected robots.txt help page, and Mueller on domain history.

*My last published post was dated November 26, so this one covers roughly November 27 to December 4.*

---

## 1. What Google launched on December 1 (from Google's own announcement)

Google's Search Central post lists **four updates**:

| Update | What it does | Availability (per Google) |
|---|---|---|
| **AI clicks and CTR** | Adds **clicks and average CTR** next to impressions in the generative AI performance reports for **Search** (AI Overviews and AI Mode) and **Discover** | Starting December 1 |
| **AI query groups and impression share** | A new **"Generative AI features" card** in the Insights report groups similar queries into top, trending up and trending down groups, with impressions and impression share | **Gradual rollout** to a global subset of properties first |
| **AI reports for platform properties** | Verified **YouTube, Instagram, TikTok and X** properties get the generative AI reports (clicks, impressions, CTR) for Search and Discover. Query groups follow as the Insights update rolls out | Starting December 1 |
| **Property groups** | A unified overview of total Google Search traffic and generative AI performance across **related website and social/video properties** | **Gradual rollout** to an initial subset of users |

Details worth knowing:
- **Why no individual queries:** Google says AI-driven queries are longer, more conversational and often unique to one person, so it cannot show individual queries under its privacy standards. That is why it uses **query groups**.
- **Impression share** is the percentage of AI responses for a query group that included **at least one link to your property**, shown as a **5-step range** (0-20% up to 80-100%) for groups with more than **100 impressions**.
- You can toggle **total clicks, total impressions and average CTR** above the chart and slice data by dimensions, as in the main Performance report.
- **Property groups** are created **automatically** for accounts with **at least two related verified properties, including at least one platform property**. The overview shows total clicks and impressions across Search, Discover and Google News, plus a generative AI section with a **per-property breakdown**.
- Google also updated its **AI optimisation guide** with tips on spotting consistently visible pages, finding high-CTR pages and checking impression share, and consolidated some of its AI documentation on December 3.
- According to third-party write-ups, the AI report **combines AI Overviews and AI Mode** and cannot split them, and it does not include the Gemini app. One guide I read says AI features are **not listed in the Search Console API or bulk export** yet, so check before building automations.
- Where to find it (per third-party guides): **Performance > Search results > Generative AI**.

**A key point about your existing numbers:** AI clicks were **already counted in your normal Performance report totals**. What changes now is that the AI share can be **isolated**. Don't add AI clicks on top of your totals. Total clicks minus AI clicks gives a classic-search baseline.

**Why now:** Google's announcement does not mention regulators, but Search Engine Journal and others note the UK **Competition and Markets Authority** required Google to provide impressions, clicks and CTR for AI features by **December 3, 2026**. Google released the data **worldwide**. Search Engine Roundtable also noted a **UK-only URL parameter** added when UK users click links in AI features, and a third-party post by Gerry White about tracking AI Mode traffic in GA4 refers to a parameter beginning "googsrc=ai-uk" (I saw only the headline, so verify the exact details). A month earlier, on November 2, Gary Illyes had said there was nothing to announce yet.

## 2. What the early numbers say (treat with caution)

SEO professionals posted screenshots within hours, and the picture is mixed. As reported by Search Engine Roundtable and a summary of it:

- Barry Schwartz collected figures from **more than 10 sites with about 165 million AI impressions** and found a **weighted AI CTR of roughly 0.15%** (I saw only a short excerpt). His weekly video recap says the CTR "isn't necessarily bad".
- Others on X reported much higher numbers: **3-5% on all of one SEO's sites** (over **400,000 AI clicks in 28 days**), about **3x organic CTR** for another, **roughly 2x classic CTR** for another, and a **3.4%** CTR for a drainage products site.
- **Local sites** were lower, with one SEO reporting around **1% or less**.
- Lily Ray reviewed **30+ sites** and noted that the pages earning the most AI clicks were **"best of" lists and comparisons**, while **homepages** were lower (her assumption is that brand searchers still click the organic link or ad).

**Why the numbers differ so much (my analysis):**
- Different sites, niches and page types behave differently.
- An AI "impression" and a classic search "impression" are **not defined the same way**, so AI CTR is **not directly comparable** to classic CTR. Check Google's definitions.
- Posted screenshots are **self-selected**.
- iPullRank warns against making AI clicks your main KPI, since they are only one slice of total search traffic.

Compare this with the **0.9% estimate** from Cyrus Shepard's small experiment that I covered on November 2. First-party data now shows that **one number does not fit every site**.

## 3. What to do about the new reports

**For everyone:**
- [ ] Open **Search Console > Performance > Search results > Generative AI** and review **clicks, impressions and CTR** by page, country and date.
- [ ] **Exclude November 9-11** from impression comparisons, because of the logging error I corrected on November 22.
- [ ] Identify your **top pages for AI clicks** and ask why they win: comparisons, lists, how-to answers or tools?
- [ ] Express AI clicks as a **share of each page's total Search clicks**, not only as a raw number.
- [ ] Add a cautious **"AI clicks" line** to reports, with notes about definitions and rollout.
- [ ] Check whether the **query groups** card has reached your properties, and check back, since it is rolling out gradually.

**If you manage a brand with social profiles:**
- [ ] Read Google's help pages on **platform properties** and check **eligibility and verification** for Instagram, TikTok, X and YouTube. I have not read those pages, so don't assume your accounts qualify.
- [ ] If your website and social properties are verified, look for a **property group** at the top of your Search Console property selector.
- [ ] Keep **names, bios and links consistent** across your website and profiles.

## 4. New this week: AI Mode navigational site card (December 4)

Search Engine Roundtable reported that Google rolled out a **new AI Mode navigational site feature**: a **website navigation card** that looks like the first search result listing in web search, **with site links**. In some cases it shows **only the card**, and in others it shows an **AI response below the card**.

**What this means (my analysis):** For brand and navigation searches, a strong, clear brand presence matters even more, since the card may be all the user sees.

**What to do:**
- [ ] Search your **brand name** in AI Mode and note whether a card appears, and which links it shows.
- [ ] Make sure your **site structure, page titles and main pages** (services, contact, about, pricing) are clear and easy for Google to understand.

## 5. Mueller: a domain's spammy history can linger (December 3)

Google's John Mueller confirmed again that the **previous spammy history of a domain** can be **problematic for a while**, even after the spam was removed or after a **new owner builds a brand new site** on it.

**What to do:**
- [ ] Before buying a **used or expired domain**, check its history (for example, web archive snapshots and backlink profile) and treat it as a risk.
- [ ] If you inherited such a domain, expect **recovery to take time**, and focus on high-quality, original content.
- [ ] Don't rely on a quick fix.

## 6. Google corrects its robots.txt interpretation page (December 3)

Google updated the "Handling of errors and HTTP status codes" section of its robots.txt help document. According to Google's change note quoted by Search Engine Roundtable, the update:
- adds **429** alongside **5xx** errors,
- **corrects how uncached 5xx errors are handled**,
- removes the note about **503 retry frequency**,
- generalises the period a robots.txt file can be **unreachable**, and
- clarifies how **DNS and network errors** are handled.

**What to do:**
- [ ] Read the updated section on Google's page, since I only saw the change summary.
- [ ] Make sure your robots.txt file loads **reliably** and is not rate-limited or blocked by security tools. (My suggestion, since 429 and 5xx responses on robots.txt are now spelled out.)
- [ ] Check server logs for robots.txt errors.

## 7. Search features and ecommerce notes

- **Gemini 4 powers Google Search Live (December 3).** Google says Gemini 4 Live adds **multimodal output to voice conversations**, rolling out globally over the coming weeks.
- **Discover "Favorites" (December 3-4).** Discover now shows **"add to favorites"** instead of **"follow"**. Search Engine Roundtable says Search Profile followers appear lost during the change but should **return**, as the migration is still underway. Google updated its Favorites button documentation with more customisation options.
- **Ecosystem carousel in AI Mode.** Google's help page says the European ecosystem carousel is now also available in AI Mode. Separately, Search Engine Roundtable spotted a carousel in AI Overviews that links to follow-up queries in AI Mode, which it described as rare.
- **Italy:** Google is **temporarily removing Shopping Ads in Italy on December 16** because of an interim injunction, according to notices sent to advertisers.
- **Hotel Center:** Google changed how it **counts some free booking link impressions** to avoid duplicates during real-time price updates. It says this is a **reporting change, not a change in clicks**.

## 8. Headline-level items

I saw only headlines or short summaries for these:
- **Google AI Mode usage up 478%**, driven by AI Overviews (Search Engine Land, citing Nectiv Digital's data). Nectiv is a vendor, so treat the figure cautiously.
- **Lily Ray** posted new data on X suggesting Google and ChatGPT are largely ignoring **self-promotional listicles** when forming AI answers. Check her post before relying on this.
- A New York Times piece asked who actually used **AI agents to shop over Black Friday**, and the headline answer was "hardly anyone".
- Search Engine Journal covered how **Google's AI distillation reports** add context to **SERP poisoning** (the rank tracker data problems I covered in October).
- **Google Ads exact and phrase match** are now eligible for AI Overviews and AI Mode ads, and **Merchant Center** can generate a shipping policy using AI (December 4).
- **Bing** moved its **AI Mode tab to the first position** in search, and Microsoft said it will fix **AI Mode ad targeting issues**.
- Google held **Search Central Live** in Zurich on December 4. Barry Schwartz collected posts from attendees. I haven't read them.

## 9. Status: December core update

Google preannounced a **December 2026 core update** on November 24 with no start date, and promised to confirm the start on the day. In the sources I read (through December 4) I found **no start announcement**. Check the Search Status Dashboard and Google's ranking hub.

---

## Key takeaway

We finally have **first-party AI click data**. It is a big step for measurement, but it is **not a KPI by itself**. Use it to learn which pages AI features send people to, report it alongside total search results, and don't let other sites' screenshots set your expectations.

## Weekend checklist

- [ ] Review Generative AI clicks, impressions and CTR by page in Search Console
- [ ] Exclude November 9-11 from AI impression comparisons
- [ ] Check platform property eligibility and property groups for your brand
- [ ] Search your brand in AI Mode and note any navigational card
- [ ] Verify robots.txt loads reliably and review Google's updated section
- [ ] Check domain history before buying any used domain
- [ ] Save a clean baseline before the December core update
- [ ] Check the Search Status Dashboard for the December start date

---

## Sources

- Google Search Central, Deeper insights into your Search generative AI and property group performance in Search Console (Dec 1, 2026): https://developers.google.com/search/blog/2026/12/search-generative-ai-insights
- Search Engine Roundtable, Google Search Console Generative AI Click, Query & Impression Share Data (Dec 1, 2026): https://www.seroundtable.com/google-search-console-generative-ai-data-42650.html
- Search Engine Roundtable, Google AI Mode & AI Overview CTR reactions (Dec 1-2, 2026): https://www.seroundtable.com/google-ai-mode-ai-overview-ctr-42658.html
- Search Engine Roundtable, Click Data Coming To Google Search Console Generative AI Report (Nov 29, updated Dec 1): https://www.seroundtable.com/google-search-console-to-add-click-data-for-generative-al-features-report-42639.html
- Search Engine Roundtable, Daily Search Forum Recap: December 3, 2026 (Mueller on domain history, robots.txt update, Gemini 4 Live, Italy Shopping Ads, ecosystem carousel): https://www.seroundtable.com/recap-12-03-2026-42674.html
- Search Engine Roundtable, Daily Search Forum Recap: December 4, 2026 (Favorites, navigational card, Search Central Live): https://www.seroundtable.com/recap-12-04-2026-42684.html
- Search Engine Roundtable, December 2026 Google Webmaster Report: https://www.seroundtable.com/december-2026-google-webmaster-report-42657.html
- PPC Land, Google now shows websites how many clicks its AI answers send: https://ppc.land/google-now-shows-websites-how-many-clicks-its-ai-answers-send/
- Searchable, Search Console now shows AI Overview and AI Mode clicks: what you get and what's still missing: https://www.searchable.com/blog/search-console-ai-overview-clicks
- iPullRank, Google finally put AI clicks in Search Console, but don't let them become your KPI: https://ipullrank.com/search-console-ai-clicks

*Limitations: Section 1 is based on Google's own announcement, which I read in full, and section 7 on a recap I read in full. Section 2 uses numbers posted by individual SEOs and a short excerpt of a summary of Search Engine Roundtable's collection, and I did not verify them. I have not read Google's help pages on platform properties or property groups. Some details (API availability, where to click) come from third-party guides. Section 4 is based on a short summary. Section 8 is headline level only. Comments from named SEOs are their own views.*

---

I help businesses grow organically through technical SEO, on-page optimization and data-driven content strategy.

- X: [@saifseoexpert](https://x.com/saifseoexpert)
- Portfolio: [behance.net/saifcreatives](https://behance.net/saifcreatives)
