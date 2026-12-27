# SEO Weekend Reading: December 27, 2026

## A Deleted Google Cloud Post, a New Research Paper on Source Relationships, and Holiday Search Tests

**Date:** December 27, 2026 (newest sources I found are dated December 25)  
**Topics:** Google's Deleted "Fewer Clicks" Post, Google Research on Disclosing Source Relationships in AI Answers, Search Console MCP, Holiday Tests, Weekend Checklist  
**Author:** Saif Ullah, SEO Expert & Digital Marketer

---

## TL;DR

It is a quiet holiday weekend. Search Engine Roundtable's Barry Schwartz said he **kept December 25 short and held most stories for Monday**, so I expect a busier news day on **December 28**. In the meantime, two items are worth your attention: Search Engine Roundtable's recap of the **Google blog post that was deleted** (it admitted fewer people click through from AI search), and a **Google research paper** about whether AI answers disclose **commercial or cause-based relationships** between sources and the things they write about.

---

## 1. The deleted Google blog post: "fewer people click through"

On December 23 I mentioned a Search Engine Roundtable story titled "Google Confirms: Far Fewer People Click Through To See The Source", and said I could not confirm where the text first appeared. Barry's December 25 video recap now says it came from the **blog post Google deleted**, and describes it as having **admitted that fewer people click through from AI search**. His recap title also refers to "Google's Broken Contract With The Web", which is **his framing**. (I read the recap's description, not the video.)

**What to take from it:**
- This agrees with what the data studies suggested this month (see my December 19 post): **AI features send some clicks, but not enough to replace the loss in regular clicks.**
- The post that was deleted came from a Google Cloud team that **sells AI infrastructure**, which is a different part of Google from the Search team. The two have given **conflicting advice** this month (see my December 22 post on llms.txt).

**What to do:**
- [ ] Plan for **lower click-through from informational searches**, and build other ways to reach people: email, social, direct visits and brand searches.
- [ ] Judge success by **leads, calls and sales**, not only traffic.

## 2. Google research: should AI answers disclose when a source has a stake?

Search Engine Journal covered a **research paper co-authored by two Google researchers** proposing a way to find AI-generated answers that leave out **important information about their sources**.

**The idea in plain terms**
- Some websites have **commercial or cause-based relationships** with the products, services or organisations they write about, such as affiliate partners or advocacy groups.
- If an AI answer relies on such a source, the **relationship may change how a claim should be read**.
- The paper proposes **auditing a "tuple"**: the **search query**, a **source** cited by the AI, and the **AI-generated answer**.
- It uses **four questions**: Is there evidence of a relationship between the publisher and the subject? Does the answer use a claim from that source? Does the relationship affect how the claim should be read? Does the answer disclose the relationship adequately? A rule called the **complete-case policy** requires a yes or no on all four before calling something an "omission of material context".
- It also proposes a **standard way to record the evidence** and to set **review priority**.
- One proposal is to **keep useful information from affiliated sources while adding context about the relationship**, rather than excluding those sources.

**Limits (important):**
- It is **research, not a ranking announcement**. Nothing I read says Google uses it in AI Overviews or AI Mode.
- The authors tested it with **81 synthetic tuples**, not real AI results, and the framework rejected **192 deliberately defective records**.
- The paper says it does **not** estimate how common omissions are, show better answers, or certify a publisher's trustworthiness.
- It does not cover **how to stop** problematic sources from influencing answers.

**What this suggests (my analysis):** AI systems may increasingly care about **who stands behind a claim**. That fits the "inauthentic mentions" warnings I covered on December 23.

**What to do:**
- [ ] **Disclose** affiliate links, sponsorships, ownership and conflicts of interest **clearly on the page**, not only in the footer.
- [ ] Add or improve an **About page, editorial policy and author pages**.
- [ ] Use **rel="sponsored"** or **nofollow** on paid and affiliate links.
- [ ] If you recommend products or services you profit from, **say so**, and show why you recommend them.

## 3. Search Console MCP: "not an official MCP server yet"

John Mueller said on December 24 that the Search Console MCP server is **"not an official MCP server yet"** and **"will be taken down again soon"** (Search Engine Roundtable). Use the **official Search Console API** for any automation, including AI click data (`scope=generativeAi`).

## 4. Holiday tests and headlines (summary or headline level)

I saw only headlines or short summaries for these:
- **Google Discover** is **asking users whether the feed is too salesy**, meaning too many products and services (survey).
- **Bing** is testing **dotted underlines on words in snippets**, **underlined descriptions on hover**, and a **"Continue exploring" box** on its home page that shows previous queries.
- **Google** is showing a **new results page sidebar** that asks users to update history settings, and **AI Mode is testing auto-suggestions as users type** (Search Engine Watch).
- The Verge reported on unredacted court filing quotes in a lawsuit between **Entrepreneur magazine and Meta**, saying **Meta employees knew AI answers might drive traffic away from publishers**. I did not read the filing.
- **RankThread** published a study titled "Should Small Businesses Block AI Crawlers? 111 Sites Checked". I haven't read it, but it fits the crawler policy question I raised on December 26.
- **Bloomberg** wrote that Google is betting on AI chips while **search revenue is under pressure**, and **Italy** opened an investigation into Google and Microsoft over limits on paid plans.

## 5. Weekend checklist

- [ ] Set up the **GA4 Generative AI report** and the **Search Console Generative AI report** if you haven't yet.
- [ ] Write a short **"2026 in review"** note for each site or client, using my December 26 recap as a template.
- [ ] Add **relationship disclosures** and review your **About and author pages**.
- [ ] Review which **AI crawlers** you allow in robots.txt, and check logs for what is actually visiting.
- [ ] Save a **baseline** (28 days of Search Console clicks by page) before the **January 2027 core update**.
- [ ] On Monday, check the **Search Status Dashboard** and Search Engine Roundtable for new stories.

---

## Key takeaway

When the news slows down, spend the time on **trust**: clear disclosures, honest authorship, accurate pages and a clean measurement setup. These are useful whichever way Google's AI features evolve.

---

## Sources

- Search Engine Roundtable, Daily Search Forum Recap: December 25, 2026: https://www.seroundtable.com/recap-12-25-2026-42858.html
- Search Engine Roundtable, Search News Buzz Video Recap (Dec 25, 2026): https://www.seroundtable.com/video-12-25-2026-42849.html
- Search Engine Roundtable, Google: The Search Console MCP To Be Taken Down (Dec 25, 2026): https://www.seroundtable.com/google-search-console-mcp-going-away-42854.html
- Search Engine Roundtable, Google Confirms: Far Fewer People Click Through To See The Source: https://www.seroundtable.com/google-far-fewer-people-click-through-to-see-the-source-42804.html
- Search Engine Journal, Google Research Uses Tuples To Evaluate Sources In AI Answers: https://searchenginejournal.com/google-research-uses-tuples-to-evaluate-sources-in-ai-answers/602992
- Archyde, Google researchers propose tuple framework to audit AI answers: https://www.archyde.com/google-researchers-propose-tuple-framework-audit-answers/
- Google Search Central, Attribution and factuality in Search generative AI features: https://developers.google.com/search/docs/fundamentals/gen-ai-attribution-factuality
- Search Engine Roundtable, Examples Of Sites Getting Hit By Google Search Holiday Updates (Dec 22, 2026): https://www.seroundtable.com/recap-12-22-2026-42820.html

*Limitations: I did not read the full research paper, only Search Engine Journal's excerpt and a summary. I did not watch the video recap, and the "fewer clicks" attribution to the deleted post comes from its description. Section 4 is headline level only. The research is not a Google announcement of how AI Overviews work. My checklist items are suggestions, not Google's.*

---

I help businesses grow organically through technical SEO, on-page optimization and data-driven content strategy.

- X: [@saifseoexpert](https://x.com/saifseoexpert)
- Portfolio: [behance.net/saifcreatives](https://behance.net/saifcreatives)
