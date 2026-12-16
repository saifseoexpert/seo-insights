# SEO News Deep Dive: December 15, 2026

## When Bot-Blocking Looks Like a Penalty: The Fortinet Case, Google's 403 Warning, and What Counts as "Useful" Programmatic Content

**Date:** December 15, 2026 (newest sources I found are dated December 14)  
**Topics:** A Big Site Drops Out of Google (Technical Issue or Penalty?), Google's Search Console 403 Notification, Mueller on Programmatic Content, Smaller Updates, Core Update Status  
**Author:** Saif Ullah, SEO Expert & Digital Marketer

---

## TL;DR

A large public company lost about half its Google traffic when its homepage dropped out of the index, and some SEOs called it a penalty. Google's John Mueller then shared the kind of Search Console message Google sends when **a site accidentally blocks Googlebot with HTTP 403 errors**, and said people outside a company often mistake a technical problem for a penalty. The lesson for site owners and agencies: **before assuming a penalty, rule out your own firewall, CDN and bot-blocking rules.** Also today: Mueller on what **doesn't** count as useful programmatic content.

---

## 1. A big site drops out of Google: penalty or technical issue? (reported December 7)

Search Engine Roundtable ran a story on **December 7** about a **$130 billion public company** that appeared to have **dropped out of Google Search**. The headline originally suggested a penalty, and was later reworded to ask whether it was a **technical issue**. An SEO shared charts from **Sistrix** and **Ahrefs** showing the drop in visibility and estimated traffic. A separate news summary names the company as **Fortinet**, says it lost **about half of its Google traffic** as its **homepage dropped out of the index**, and says SEOs and Google were **split on the cause**.

Important caveats:
- **I only saw the headline and short excerpts**, not the full article.
- One SEO commenting on this publicly said they had **no access to the company's internal data or Search Console** and that the cause **had not been independently verified**.
- **Google has not confirmed a cause** in anything I read. I am **not** saying this site had a 403 problem.

Mueller's comment, on a LinkedIn post about sites accidentally serving Googlebot 403 errors, was that **people outside a company often mistake a technical problem for a penalty**.

## 2. Google's example Search Console message for 403 errors (December 7)

John Mueller shared the text of a **notification Google sends through Search Console** when a site blocks Googlebot with **HTTP 403** responses. In substance, the message says:
- Many of your site's **critical pages** are currently blocking Google from crawling them with a **403 error**.
- This **causes those pages to be dropped from Google's search results over time**.
- It may be **accidental crawler blocking**.

Mueller said he imagined it was **over-active bot-blocking**, and that some issues are easy to fix once you notice them.

**Why this matters:** A 403 means "access forbidden". Googlebot doesn't log in, so Google treats the page as an error and may eventually leave it out of the index.

**What to do (checklist):**
- [ ] Open **Search Console > Indexing > Pages** and look for the reason **"Blocked due to access forbidden (403)"** or other 4xx errors.
- [ ] Use **URL Inspection > Test live URL** on a page that dropped. Google's live test shows whether Google can fetch it.
- [ ] Check your **firewall, CDN, security plugin and bot-protection rules** (for example rate limits, country blocks and "block all bots" settings), especially **after any security change**, such as the emergency PHP patching I covered in October.
- [ ] Allow **verified Googlebot** rather than blocking everything that calls itself a bot. Google's documentation explains how to verify Googlebot. (This is general Google guidance, not from the article.)
- [ ] Don't rely on testing with a fake Googlebot user agent alone, since real Googlebot IP addresses may be treated differently by your security tools.
- [ ] Look at **server logs** for Googlebot hits returning 403 or 5xx.
- [ ] Make Search Console **email notifications** reach a person who will act on them.
- [ ] If a client says "we've been penalised", **check Manual Actions first**, then technical access, then content.

## 3. Mueller: what is not "genuinely useful programmatic content" (December 14)

In a LinkedIn comment, Stefano Galloni asked whether **genuinely useful programmatic content** can still be a sustainable strategy. John Mueller replied, in substance: **sure**, but it doesn't mean taking **three public web databases instead of two** and adding an **LLM interpretation on top of every page**. The thread came from Lily Ray's earlier comments about scaled AI content and programmatic SEO.

Context I covered earlier or found in related reporting:
- In September 2026, Mueller said programmatic SEO of the kind a user described "often leads to a site that's either spam, borderline spam, or low quality", and that fixing it "tends to take time & significant effort to show the value". Reports of that comment add that old low-value pages may still weigh on how Google judges a site, with no timeline given.
- Mueller did **not** say all programmatic SEO is spam. The concern is a **site-wide** pattern of many pages that don't help anyone.
- Google's scaled content abuse policy has been in effect since **March 2024** and applies **no matter how the content is created**.
- Glenn Gabe reported on December 7 that **Facebook Answers** (covered on November 6) had grown from about **6 million** indexed URLs to **over 12 million**, and that Google was still ranking the section well, "for now". That is an observation, not a Google decision.

**What to do:**
- [ ] List every **templated or programmatic page type** you have.
- [ ] For each type, ask: **what does this page offer that the source data alone doesn't?** (original data, real examples, editorial judgement, local knowledge, tools)
- [ ] Don't add **AI-generated filler** to every page. It makes pages longer, not more useful.
- [ ] **Merge, improve or remove** thin pages, and expect recovery to take time.
- [ ] Don't copy a large site's tactic because it ranks today.

## 4. Smaller items from December 14 (summary and headline level)

- **UGC Fresh Data Program:** Google updated the eligibility criteria for forum and Q&A platforms. Public **creator profile pages are now optional**, **peer-to-peer Q&A** discussions were added under content focus, and the structured data examples now include **QAPage** with **upvoteCount** and **answerCount**. This mostly affects platforms with user-generated content.
- **Hidden code in an AI Overview?** One SEO spotted an AI Overview that appeared to show normally hidden elements such as "multiple_users", "single_user" and "should_be_linked: True". Google hasn't explained them, so **don't draw conclusions**.
- **AI Mode** is testing a **speaker icon** that reads responses aloud. Google's Robby Stein also said using Search to create **custom interactive tools** is now available in all AI Mode languages, for free.
- **Merchant Center** will turn on **automatic image improvements**, and Google Free Listings now shows a **"Visit site" button** in the product grid (headlines only).
- Search Engine Roundtable also published a story on **Google job search spam and fraud** (headline only).
- **Google Ads** added AI feature performance breakdowns to Search Insights and announced healthcare advertising policy updates for 2027 (headlines only).
- **Google amended its lawsuit against SerpApi** again over scraping and anti-scraping protections.

## 5. Core update status

Google preannounced the **December 2026 core update** on November 24 and promised to confirm the start on the day. In the sources I read (through the evening of December 14), I found **no start announcement**, and a blog updated on December 13 said the same. A cached copy of Google's dashboard entry I could open still read "scheduled to be released in December 2026". I could not open the live Search Status Dashboard, so **check it before telling a client that an update has started**.

---

## Key takeaway

**Diagnose before you declare a penalty.** Many dramatic traffic drops come from something technical that is under your own control: a firewall, a CDN rule, a redirect or a misconfigured plugin. Check access first, content second.

## This week's checklist

- [ ] Review Page indexing for 403 or other 4xx errors on important pages
- [ ] Run URL Inspection live tests on a few key pages
- [ ] Review firewall, CDN and bot-protection rules, and allow verified Googlebot
- [ ] Make sure Search Console notifications reach someone who will act
- [ ] Audit programmatic page types for real, unique value
- [ ] Check Manual Actions before telling anyone they've been penalised
- [ ] Save a clean baseline and keep annotating known dates
- [ ] Check the Search Status Dashboard for the December core update start

---

## Sources

- Search Engine Roundtable, Report: $130 Billion Public Company Dropped Out Of Google Search Over Tech Issue? (Dec 7, 2026): https://seroundtable.com/billion-dollar-google-penalty-42701.html
- ShopiFreaks, Fortinet loses about half its Google traffic as its homepage drops out of the index, with SEOs and Google split on the cause: https://www.shopifreaks.com/fortinet-loses-about-half-its-google-traffic-as-its-homepage-drops-out-of-the-index-with-seos-and-google-split-on-the-cause/
- Search Engine Roundtable, Google Shares A Notification Over Blocking Googlebot With HTTP 403 (Dec 7, 2026): https://www.seroundtable.com/google-notification-blocking-googlebot-http-403-42705.html
- Web60, Blocked Due to Access Forbidden (403): When Bot Blocking Locks Google Out of Your Website: https://web60.ie/blog/blocked-access-forbidden-403-google
- Google Search Console Help, How HTTP status codes, and network and DNS errors affect Google Search: https://support.google.com/webmasters/answer/93641
- Search Engine Roundtable, Google's John Mueller On What's Not Genuinely Useful Programmatic Content (Dec 14, 2026): https://www.seroundtable.com/google-programmatic-content-42749.html
- Search Engine Roundtable, Google Can Lose Faith In Sites Based On Low Value Programmatic SEO (Sep 7, 2026): https://seroundtable.com/google-lose-faith-42032.html
- Search Engine Journal, Google Says Old Low-Value Pages May Affect Site Recovery: https://www.searchenginejournal.com/google-says-old-low-value-pages-may-affect-site-recovery/
- Search Engine Roundtable, Daily Search Forum Recap: December 14, 2026: https://www.seroundtable.com/recap-12-14-2026-42754.html
- Search Engine Roundtable, Daily Search Forum Recap: December 7 and 8, 2026: https://www.seroundtable.com/recap-12-07-2026-42698.html
- Google Search Status Dashboard, December 2026 core update (cached entry): https://status.search.google.com/incidents/AXrqxXXdtSjj3672ux7X

*Limitations: I did not read the full Search Engine Roundtable article on the large company, only its headline and excerpts plus a news summary, and the cause is unverified. The 403 notification text is paraphrased from Mueller's example. Checklist steps marked as general guidance are not from the articles. Section 4 is headline or summary level. Comments from named people are their own views. I did not verify the live status of the December core update.*

---

I help businesses grow organically through technical SEO, on-page optimization and data-driven content strategy.

- X: [@saifseoexpert](https://x.com/saifseoexpert)
- Portfolio: [behance.net/saifcreatives](https://behance.net/saifcreatives)
