# SEO News Deep Dive: December 25, 2026

## OpenAI Explains How ChatGPT Search Ranks Results, Plus 2026's Google Update Calendar

**Date:** December 25, 2026 (newest sources I found are dated December 24)  
**Topics:** How ChatGPT Search Ranks and Personalises Results, What That Means for "AI Visibility", Search Console MCP Taken Down, 2026 Update Calendar, Smaller Updates  
**Author:** Saif Ullah, SEO Expert & Digital Marketer

---

## TL;DR

On the night of December 23, OpenAI published a help page explaining, for the first time in this detail, **how ChatGPT Search decides which web results to show and how prominently**, and how **Memory** can change them. The main factors are **relevance, recency and intent**, and results can be **personalised**, so the answer you see may not match what a customer sees. Also today: Google is taking down the leaked Search Console MCP, and a year-end table of **Google's 2026 confirmed updates**.

---

## 1. What OpenAI says about ranking in ChatGPT Search

The page is titled **"ChatGPT search recommendation, ranking, and personalization"** in OpenAI's Help Center. According to Search Engine Roundtable and Search Engine Journal:

**How a search starts**
- ChatGPT Search uses your **prompt, the context of the conversation, your location** and, when enabled, **Memory** to work out what you want.
- It may **turn one request into several search queries** (fan-out queries).

**What can influence which results appear and how prominently**
- **Relevance:** how closely a page matches the subject of the search. OpenAI's example: a page specifically about seasonal allergies may outrank a general page on respiratory conditions.
- **Recency:** how current the page's information is. It may matter more for things like train delays or election results.
- **Intent:** what the person is trying to achieve.
- When **third-party search providers** supply results, **their own ranking systems can influence the order of the sidebar sources**.

**Personalisation**
- With **Memory on**, ChatGPT can use remembered information to decide **what to look up** and how to present the answer. OpenAI's example: asking what to cook tonight might trigger a search for vegetarian recipes if ChatGPT remembers that preference.
- Settings vary by **account, region and workspace**.
- There is an **"Unpersonalized" option** where available. It disables custom instructions and plugins, but **location and the messages in that chat may still affect results**.
- OpenAI's main search page says it uses various factors to try to return relevant, reliable information, and that **placement in results cannot be guaranteed**.

**What this means (my analysis):**
- The same question can produce **different sources for different people**. Checking your own account only tells you what **you** would see.
- The three named factors line up with long-standing content advice: **match the topic, keep it current, and match the user's goal**.
- There is **no secret formula** in the page. It does not say how much each factor weighs, and it does not describe technical signals.

**What to do:**
- [ ] When testing visibility in ChatGPT, use **Memory off or "Unpersonalized"**, and note the **date, location and exact prompt**.
- [ ] Make pages **specific to one topic and intent** (for example, separate pages for "pricing" and "how it works" if people ask those separately).
- [ ] Keep key pages **updated with real changes**, not fake dates.
- [ ] Put the **direct answer near the top** of the page, in plain language.
- [ ] Track **actual outcomes** with the tools you have: GA4 referrals and, if available to you, the **ChatGPT Business Hub** analytics (see my November 13 and December 11 posts).
- [ ] Don't pay for guaranteed ChatGPT placement. OpenAI says it can't promise it.

## 2. Related research: what ChatGPT cites vs. what Google ranks

A research blog from the National University of Singapore (a **small study**, written up in 2026) sampled **80 queries** across four intents and two languages, and ran them about **4,200 times** against several ChatGPT Web settings between **late March and late July 2026**. Its reported findings:
- **Responses API candidates** gave the broadest coverage and their citations matched ChatGPT Web's most closely.
- **Google results alone recovered under 10% of the URLs ChatGPT cited.**
- Its advice: **appearing in search results is a precondition for being cited, not a guarantee**, so don't treat search rank as the final objective.

This matches the point I made on October 21 and 28: **trackers based on proxies are approximations**. I read only an excerpt of this study, and its sample is small.

## 3. Google says the Search Console MCP will be taken down (December 24)

On December 23 I mentioned a **leaked Search Console MCP** (a way for AI tools to connect to Search Console). On December 24, John Mueller confirmed on Bluesky that the **Search Console MCP server will be taken down**, according to Search Engine Roundtable. Barry Schwartz reminded readers that Google **just added click data to the Search Console API**.

**What to do:**
- [ ] Don't build anything around the leaked MCP.
- [ ] If you automate reporting, use the **official Search Console API**, including the `scope=generativeAi` parameter for AI clicks, impressions and CTR (covered December 14).

## 4. Google's 2026 ranking update calendar (my tally)

Based on Google's Search Status Dashboard entries as reported by Search Engine Roundtable, Search Engine Journal and PPC Land, and the posts I have published this year. Check Google's dashboard for exact times.

| Update | Dates | Length |
|---|---|---|
| Discover core update | Feb 5-27 | about 21 days (Discover only; date from a third-party site) |
| March core update | Mar 27 to Apr 8 | about 12 days |
| March spam update | Mar 24-25 | about 1 day |
| May core update | May 21 to Jun 2 | about 12 days |
| June spam update | Jun 24-26 | about 2 days |
| August spam update | Aug 18-21 | about 3 days |
| September spam update | Sep 24 to Oct 8 | about 14 days |
| **November core update** | Nov 10-24 | about 14 days |
| **December core update** | Dec 2-18 (announced Dec 16) | 16 days |
| December spam update | Dec 8-9 | about 1 day |

**Next:** a **January 2027 core update** was preannounced on December 16 (freshness and longer, complex queries), with **no date**.

**Year-end advice:**
- [ ] Save your **annual and quarterly** Search Console exports before the year ends.
- [ ] Compare the **December update** after about **December 25**, as Google recommends, using clicks, with year-on-year context for holidays.
- [ ] Write a short **"2026 in review"** note for each site or client: updates, data issues, big wins and losses, and lessons.

## 5. Other items from December 24 (headline or summary level)

I saw only headlines or short summaries for these:
- **Google Ads** in AI Overviews now show **more detailed ad descriptions**.
- **Google Business Profile** added **faster phone and email verification** options.
- **Merchant Center** posted more detail on the **image improvements** it is rolling out.
- **Google** now adds Search queries to **AI Mode history** after "Show more" clicks (Search Engine Watch).
- **Google Ads** will replace **Smart campaigns with Performance Max** for new campaigns, and Google is testing **new AI ad formats** (Search Engine Land headlines).
- **SearchPilot** published "Six SEO Test Results That Stood Out in 2026", and Search Engine Land published pieces on **AI citation churn**, **AI search trends for 2027**, and why **keyword rankings are a poor KPI**. I haven't read them, but they look relevant for year-end planning.
- Bing added an interactive **Christmas snow globe**, and Google Ads' web console now supports **dark mode**.

---

## Key takeaway

OpenAI's page gives a simple and familiar message: **be relevant, be current, match the user's intent**, and expect results to vary by person. It is another reason to measure AI visibility with **your own data**, not one person's test search.

## This week's checklist

- [ ] Test ChatGPT visibility with Memory off and note date, location and prompt
- [ ] Make key pages specific to one intent each, with answers near the top
- [ ] Update key pages with real changes ahead of the January core update
- [ ] Use the official Search Console API, not the leaked MCP
- [ ] Compare the December core update after about Dec 25
- [ ] Save year-end Search Console exports
- [ ] Check the Search Status Dashboard for the January update date

---

## Sources

- OpenAI Help Center, ChatGPT search recommendation, ranking, and personalization: https://help.openai.com/en/articles/20001763-chatgpt-search-recommendation-ranking-and-personalization
- Search Engine Roundtable, OpenAI On How ChatGPT Search Ranks Web Results With Personalization (Dec 24, 2026): https://www.seroundtable.com/openai-chatgpt-search-ranks-web-results-42844.html
- Search Engine Journal, OpenAI Explains How ChatGPT Search Ranks Web Results: https://www.searchenginejournal.com/openai-explains-how-chatgpt-search-ranks-web-results/603007/
- National University of Singapore (blog), ChatGPT citations study: https://www.comp.nus.edu.sg/~s-zhang/blog/chatgpt-citations.html
- Search Engine Roundtable, Google: The Search Console MCP To Be Taken Down (Dec 24, 2026): https://www.seroundtable.com/google-search-console-mcp-going-away-42854.html
- Search Engine Roundtable, Daily Search Forum Recap: December 24, 2026: https://www.seroundtable.com/recap-12-24-2026-42846.html
- Search Engine Roundtable, Daily Search Forum Recap: December 23, 2026: https://www.seroundtable.com/recap-12-23-2026-42841.html
- Search Engine Roundtable, Google December 2026 Core Update Has Completed Rolling Out: https://www.seroundtable.com/google-december-2026-core-update-done-42784.html
- PPC Land, Google Search Status Dashboard explainer: https://ppc.land/search-status-dashboard/

*Limitations: Section 1 is based on Search Engine Roundtable and Search Engine Journal summaries and a partial view of OpenAI's page, and I did not read the whole page. The NUS study is a small blog write-up, and I read only an excerpt. The update calendar is my own tally from reports of Google's dashboard, and the Discover update dates come from a third-party site. Section 5 is headline level only. Checklist steps are my suggestions, not OpenAI's or Google's.*

---

I help businesses grow organically through technical SEO, on-page optimization and data-driven content strategy.

- X: [@saifseoexpert](https://x.com/saifseoexpert)
- Portfolio: [behance.net/saifcreatives](https://behance.net/saifcreatives)
