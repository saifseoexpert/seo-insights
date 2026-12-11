# SEO News Deep Dive: December 11, 2026

## A One-Day Spam Update, Pre-Core-Update Volatility, Bots in Search Console, and Easier ChatGPT Business Hub Access

**Date:** December 11, 2026  
**Topics:** December 2026 Spam Update, Unannounced Volatility Before the Core Update, Search Console Data Traps, ChatGPT Business Hub Verification, AI Overview Link Tracking, Discover and AI Slop  
**Author:** Saif Ullah, SEO Expert & Digital Marketer

---

## TL;DR

A lot happened since my December 7 post. Google ran a **spam update on December 8-9**, finished it in about a day, and the **preannounced December core update has still not been announced as started**, even though trackers and SEOs saw heavy volatility on December 10-11. Meanwhile, two **Search Console data problems** are muddying the numbers, and **OpenAI opened the ChatGPT Business Hub to more businesses** with easier verification. Take it calmly: record, rule out, then wait.

*My last published post was dated December 7, so this one covers roughly December 7-11.*

---

## 1. The December 2026 spam update (December 8-9)

From Google's Search Status Dashboard wording as reported by Search Engine Roundtable:

| Item | Detail |
|---|---|
| Started | **Tuesday, December 8, 2026**, around 3:00-3:30 am ET |
| Completed | **December 9, 2026, 7:43 am ET**, about one day |
| Scope | **Global, all languages**. Google had said the rollout "may take up to a week" |
| Targets | Sites violating some of Google's **search spam policies**. Not a link spam update, and not every policy |
| Impact | Google would not say what share of queries or searches it affected |
| Recovery | Review Google's spam policies. Google says it **refreshes spam updates periodically** and recovery **can take months** |
| Guidance changes | The spam guidance page did not change, except for a **feedback link added around December 1** |

**2026's confirmed spam updates:** March 24-25, June 24-26, August 18-21, September 24 to October 8, and now December 8-9. The September one took about 14 days, and December's took about one.

**What forum members said** (anecdotal, not proof of cause): some reported sharp drops, with several saying a drop was **not a manual action**, while others reported shuffling and "strange" results. Several experienced members advised **not to change anything immediately** and to check Search Console by page and query first.

**What to do:**
- [ ] Check **Search Console > Security & Manual Actions** to rule out a manual action.
- [ ] Compare **clicks by page and query** for December 1-7 against December 10 onward.
- [ ] If you lost traffic, review Google's **spam policies** against your site (scaled content, expired domain abuse, site reputation abuse, cloaking, hidden text and similar).
- [ ] Don't expect a quick bounce back. Improvements may only be recognised **over months**.

## 2. Volatility on December 10-11, before any core update announcement

On December 11, Barry Schwartz reported **significant volatility** in third-party tools and a **spike in SEO chatter**, and said Google had **not posted anything** about the December core update. He listed possibilities, all unproven: Google may be **testing the update in the wild**, may have **released it without announcing it yet**, this may be **residual impact from the spam update**, or it may be something Google will never announce.

What forum members described (anecdotal): traffic collapsing for some sites, odd desktop results dominated by news and social posts, and numbers changing on refresh. One member said they went from about **45,000 clicks a day to zero** and confirmed it was not a manual action.

**Important:** Google preannounced the core update on November 24 and said it would **confirm the start on the day**. As I write, I **did not see a start confirmation** in the sources I read. Check the Search Status Dashboard and Google's ranking hub.

**A calm plan for the next two weeks:**
- [ ] **Annotate three dates** in Search Console and analytics: December 8-9 (spam update), December 10-11 (unexplained volatility), and the **core update start** once Google confirms it.
- [ ] **Don't make big content or technical changes** while things are moving, or you won't know what caused what.
- [ ] Look at **patterns**: which page types, topics and devices moved.
- [ ] Rule out **technical causes**: indexing, server errors, accidental `noindex`, plugin or hosting changes, and tracking changes.
- [ ] Remember Google's guidance for core updates: **wait a full week after completion** before comparing.

## 3. Two Search Console data traps

**a) Bots may be inflating clicks since about October 31.** On December 10, Search Engine Roundtable covered data from **Morningscore** (posted by Cornel Manu):
- On one group of **28 pages**, Search Console reported **2,106 clicks**, while analytics recorded only **95 visits**.
- Queries that had **0 to 4 clicks a day** for ten months jumped to **38 clicks on October 31** and **139 two days later**, with no ranking change or campaign.
- The affected pages were **competitor comparison pages, free tools and courses**, the kind of pages a person monitoring a market might check.
- Strange patterns included an **11% CTR at position 44** and a **Danish page clicked from Spain at a 95% CTR**.
- On other pages, Search Console and analytics matched about **99%**.
- Marie Haynes thinks it is related to the **average position drops** many people noticed in November. Her guess is that non-US proxies are harder for Google's bot filters to strip out.
- Google's John Mueller said back in **2021** that Search Console **does not filter out all bot traffic**.

This is a **single company's analysis plus opinions**, and **Google has not commented** in the sources I read. It does fit the odd click spikes I covered on November 4.

**b) Branded query filter changed on December 5.** Google notes that, because of **"precision improvements in branded query classification"**, you may see **lower clicks and impressions** when filtering to branded queries from **December 5, 2026**. Google says the change is **internal to Search Console and doesn't affect Search**. An annotation was added the next day.

**What to do:**
- [ ] **Cross-check clicks against analytics** for the pages that matter, especially unusual high-CTR spikes.
- [ ] **Don't compare the branded queries filter** before and after December 5 without noting the change.
- [ ] Keep notes on known data issues (November 9-11 AI report logging error, bots from October 31, branded filter on December 5) in a shared log.
- [ ] Report **business outcomes** (leads, calls, sales) next to Search Console numbers.

## 4. ChatGPT Business Hub is open to more businesses, with easier verification

Per Search Engine Roundtable (December 11), based on an updated OpenAI help document:

- The help page used to say **"Eligible ecommerce and online service"** businesses and now says only **"Eligible businesses"**. A line saying a **new local listing is generally unavailable** was removed.
- Ethan Lazuk reported he could **verify a service business** quickly after the change.
- **New verification methods** listed by OpenAI:
  - **DNS record:** add the TXT record shown in ChatGPT to your domain's DNS settings. DNS changes can take time.
  - **HTML meta tag:** add the tag to your **homepage**, publish, then verify.
  - **HTML file upload:** upload the verification file to the location shown in Business Hub.
  - **Cloudflare:** if offered, authorise the connection so ChatGPT can add the DNS record.
  - If the TXT record name or value is missing, **leave your DNS records alone** and contact OpenAI Support with your hostname, profile link, any error, and the time and time zone. **Keep the verification value private.**
- A separate headline says the Business Hub **Insights** page now has a **custom date range selector**. I did not read the details.

**What to do:**
- [ ] Check whether **your business and country** can access the Business Hub. Earlier reports said access began in the U.S., and I don't know if it covers Pakistan.
- [ ] If you can verify, the **HTML meta tag or file** methods are the easiest if you don't control DNS.
- [ ] Verify only **your own** domains, and keep verification values private.
- [ ] After verifying, **record mentions and clicks weekly**, and compare them against your analytics.

## 5. AI Overview external links: one tracker's numbers swing wildly

On December 11, Barry Schwartz re-ran a story from September about AI Overviews showing more external links. Peec AI's David Konitzny re-checked the data: the share of AI Overview responses with **external links hit about 71%**, then **fell back to 15.0% on December 11**. Barry wondered whether it was a **tracking issue on the tool's side** or Google changing something, though he had heard AI Overviews weren't as affected by the "poisoned results" problem. He also disclosed that he holds a **small investment in Peec AI**.

This is a **different measure** from the Peec AI figure I reported on November 25, which was about where the first inline link sits in an AI Overview.

**What to do:** don't build strategy on one tracker's daily chart. Use your own **Search Console AI report**, and look at **clicks and brand searches**.

## 6. Discover and "AI slop" (reported December 7 from the December 4 Zurich event)

Slides photographed at Search Central Live Zurich and covered by Search Engine Roundtable and Search Engine Journal say:
- Discover has **"aligned to Search signals that precisely target AI slop"**.
- An **"Eligibility Gate"** filters content before it can appear in Discover. Slides described it covering **policy compliance, quality (labelled EEAT) and safety/trust**, and attendees noted **image quality for thumbnails** also matters. Example cards on the slide were tagged for problems including **misleading content, low-value templated pages and deceptive generated product images**.
- **This came from slides, not an official announcement.** Google's public Discover documentation did **not** describe this gate as of December 4, and it didn't use the term E-E-A-T.

**What to do (if Discover matters to you):**
- [ ] Use **original, high-quality images** and avoid misleading thumbnails.
- [ ] Avoid templated, scaled or AI-generated pages with little real value.
- [ ] Check **Discover** separately in Search Console.

## 7. Headline-level items

I saw only headlines or short summaries for these:
- **Google Analytics now has Search Console generative AI metrics** (December 10).
- **Search Console AI clicks parameter:** Search Engine Roundtable's December 7 recap says you can see the **`googsrc=ai-uk`** parameter in referrer traffic since **December 1**. This confirms the parameter name I flagged with caution on December 5.
- Search Engine Land reports a study finding **Google AI clicks up 1% while traditional search clicks fell 14%**. I did not read the study.
- **Google AI Mode** is testing URLs on sponsored results, showing **"where to learn more" cards**, and timestamps under queries.
- **Google Search stock charts** now link to **AI-generated financial research** (December 10).
- **Mueller** shared an example Search Console **notification for blocking Googlebot with HTTP 403** (December 7).
- **ChatGPT Ads** added business agent link sharing, new agent ad layouts and product feed updates (December 10).

---

## Key takeaway

This week's pattern: **updates, data errors and tracker swings all arrive at once.** The safest approach is boring but effective: keep a log of known data issues, annotate every date, change nothing in haste, and judge performance by business results.

## Weekend checklist

- [ ] Check Manual Actions and Security Issues in Search Console
- [ ] Annotate Dec 5 (branded filter), Dec 8-9 (spam update), Dec 10-11 (volatility)
- [ ] Cross-check unusual Search Console clicks against analytics
- [ ] Pause large site changes until the core update is confirmed and finished
- [ ] Check the Search Status Dashboard daily for the core update start
- [ ] Try verifying your business in ChatGPT Business Hub (if available), using the method that fits your access
- [ ] Save a clean baseline before the core update
- [ ] Review pages for spam-policy risks

---

## Sources

- Search Engine Roundtable, Google December 2026 Spam Update Has Finished Rolling Out (Dec 9, 2026): https://www.seroundtable.com/google-december-2026-spam-update-done-42721.html
- Search Engine Roundtable, Google Pre-Core Update Search Volatility Hits Hard (Dec 11, 2026): https://www.seroundtable.com/google-pre-core-update-volatility-42744.html
- Search Engine Roundtable, Bots Impacting Google Search Console Performance Reports (Dec 10, 2026): https://www.seroundtable.com/google-search-console-performance-reports-bots-42730.html
- Morningscore, Google Search Console has been counting bot clicks since October 31, 2026: https://morningscore.io/google-search-console-has-been-counting-bot-clicks-since-october-31-2026/
- Search Engine Roundtable, Google Search Console Precision Improvements In Branded Query Classification (Dec 7, 2026): https://www.seroundtable.com/google-search-console-improvements-in-branded-query-classification-42704.html
- Search Engine Roundtable, ChatGPT Business Hub Open To More Businesses & Adds Verification Methods (Dec 11, 2026): https://www.seroundtable.com/chatgpt-business-hub-open-to-more-businesses-and-adds-verification-methods-42741.html
- OpenAI Help, Setting up your business on ChatGPT: https://help.openai.com/en/articles/20001635-setting-up-your-business-on-chatgpt
- Search Engine Roundtable, Google AI Overviews External Links Drops To 15% After Reaching 70% (Dec 11, 2026): https://www.seroundtable.com/google-ai-overviews-external-links-drop-42743.html
- Search Engine Roundtable, Google Discover Combats AI Slop & Eligibility Gate (Dec 7, 2026): https://seroundtable.com/google-discover-ai-slop-eligibility-gate-42689.html
- Search Engine Journal, Google Brings Search's AI Slop Signals To Discover: https://searchenginejournal.com/google-brings-search-ai-slop-signals-to-discover/600238
- Search Engine Roundtable, Daily Search Forum Recap: December 7, 2026: https://www.seroundtable.com/recap-12-07-2026-42698.html
- Google Search Status Dashboard, December 2026 spam update: https://status.search.google.com/incidents/heo3hA3QQ3rnMjqxFW5z

*Limitations: Sections 1, 2, 3 and 4 are based on Search Engine Roundtable articles I read in full. The Discover section relies on excerpts and slides reported by others, and the gate is not described in Google's documentation. The bot analysis comes from one company plus opinions. Forum comments are anecdotal. The AI Overview link figures are one vendor's data, and Barry Schwartz disclosed a small investment in that vendor. Section 7 is headline level only. I did not confirm that the December core update has started.*

---

I help businesses grow organically through technical SEO, on-page optimization and data-driven content strategy.

- X: [@saifseoexpert](https://x.com/saifseoexpert)
- Portfolio: [behance.net/saifcreatives](https://behance.net/saifcreatives)
