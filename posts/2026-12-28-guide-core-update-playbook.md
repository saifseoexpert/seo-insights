# Guide: A Core Update Playbook

## What to do before, during and after a Google update (with an update log and client message templates)

**Date:** December 28, 2026  
**Type:** Evergreen how-to guide (not a news post)  
**Author:** Saif Ullah, SEO Expert & Digital Marketer

---

## Why this guide

There were no new Google announcements after my last post, and Google's **January 2027 core update** is still ahead, with **no date**. 2026 showed that updates can arrive **without notice** (the December core update started on December 2 and was only announced on December 16) and can **overlap** with spam updates and data glitches. This playbook turns what I verified this year into a **repeatable routine**.

It rests on Google's published guidance that I covered earlier: **wait at least one full week after an update finishes**, then **compare the week after completion with the week before it started**.

---

## Part 1: Before an update (do this now)

**Goal:** have clean data and a calm plan, so you can read the result later.

- [ ] **Save a baseline.** Export Search Console performance for the **last 28 days by page and by query**, plus the **same period last year**. Include **clicks** (the most reliable metric) and keep impressions and position as secondary.
- [ ] **Save AI data separately** from the Generative AI report, API (`scope=generativeAi`) or GA4, so you can track AI clicks as a share of total.
- [ ] **Record conversions.** Export leads, calls, sales and revenue by landing page from GA4 or your CRM. Rankings matter only because of these.
- [ ] **Set up the log** (template below) and add known past events.
- [ ] **Check technical health:** crawl errors, indexing, server errors, robots.txt, redirects, Core Web Vitals, security patches, and any firewall or CDN rules that might block verified Googlebot.
- [ ] **Audit content** for the patterns reported in this year's losses: thin or templated pages, topic drift, self-ranking listicles, faked freshness (year labels with no real updates), missing authorship.
- [ ] **Agree on a change freeze** with your team or client during the rollout, except for urgent fixes.
- [ ] **Tell clients early.** Send the pre-update note below.

## Part 2: During an update

**Goal:** avoid reacting to partial data.

- [ ] **Confirm the update is real.** Check Google's **Search Status Dashboard** and the Search Central **ranking hub**. In 2026, trackers disagreed with Google, and Google's late notice meant forum chatter came first. Treat tracker volatility as a **hint**, not proof.
- [ ] **Log the start date** Google states, even if it differs from when you first noticed movement.
- [ ] **Rule out your own changes:** deployments, plugin or theme updates, redirects, hosting or CDN changes, tracking changes, promotions, seasonality and holidays.
- [ ] **Rule out data problems:** known Search Console issues (for example the November 9-11 AI report logging error, the December 5 branded query filter change, reported bot clicks), and rank tracker limits (the sign-in wall past page 3 means many tools only see the top 30).
- [ ] **Look at patterns, not totals:** page types, folders, topics, devices, countries, Search vs Discover vs News.
- [ ] **Don't make big edits.** Fix real bugs, but save content rewrites and structural changes for after the rollout.
- [ ] **Don't claim cause.** "Traffic moved during the update" is accurate. "The update punished X" is a guess until you have evidence.

## Part 3: After an update (wait, then compare)

**Timing:** Wait **at least 7 days after Google marks it complete**. Because 2026 updates sometimes overlapped, expect to need **two or more weeks** before drawing conclusions.

- [ ] **Compare the right weeks:** the **week after completion** vs the **week before the start date**, using **clicks**. Add a **year-on-year** view where holidays distort the comparison.
- [ ] **Segment the change:** which page types, folders and topics gained or lost? Which queries? Mobile or desktop?
- [ ] **Check Manual Actions and Security issues** first, then indexing, then content.
- [ ] **Estimate regular vs AI clicks** (Web minus AI) to see whether a loss is in classic search.
- [ ] **Decide what to do:**
  - *Gained?* Don't change what works. Keep the log, and keep improving carefully.
  - *Small change (for example position 2 to 4)?* Google's guidance, as reported, says no drastic action is needed.
  - *Large loss?* Review the lost pages honestly: Are they original, useful and trustworthy compared with what ranks now? Improve, merge or remove them. Expect **months**, not days, and possibly the next update.
- [ ] **Report to the client** with the template below.

## Part 4: Update log template

Copy this into a spreadsheet or Markdown file.

| Date | Event type | Source | Notes | Affects |
|---|---|---|---|---|
| 2026-11-09 to 11 | Data issue | Google data anomalies page | Generative AI report logged fewer impressions | AI impressions |
| 2026-11-10 to 24 | Core update | Google dashboard | November 2026 core update | Rankings |
| 2026-12-02 to 18 | Core update | Google dashboard | Released Dec 2, announced Dec 16 | Rankings |
| 2026-12-05 | Reporting change | Google | Branded query filter classification | Branded filter |
| 2026-12-08 to 09 | Spam update | Google dashboard | Overlapped the core update | Rankings |
| 2026-12-16 | Data limit | AccuRanker via SER | Sign-in wall past page 3 | Rank trackers |
| *(add your own)* | Site change | Internal | Deployment, migration, redesign | Any |
| *(add your own)* | Marketing | Internal | Campaign, sale, press | Traffic |

**Columns to keep:** date range, type (core, spam, data issue, site change, marketing), source, notes, which metric it affects.

## Part 5: Client message templates

**Before (when an update is announced or expected)**
> Subject: Google core update expected: what we're doing
>
> Google has announced a core update for [month]. These updates re-evaluate content across the web and can move rankings up or down, usually for a couple of weeks. Here is our plan: we've saved a baseline of your traffic and conversions, we'll pause large site changes during the rollout, and we'll review results about a week after Google says it is complete. We'll send you a plain summary then. If you notice anything unusual before that, tell us, but please don't make changes on your own, so we can read the results clearly.

**During (when you see movement)**
> Subject: Traffic movement during the update: no action needed yet
>
> We've seen some movement in your Search Console data starting [date], which overlaps with Google's update. We're checking that it isn't caused by anything on your site, and we're keeping notes. It's too early to draw conclusions, because Google says to wait until at least a week after the rollout finishes. We'll update you on [date].

**After (the review)**
> Subject: Update review: what changed and what we recommend
>
> Here's what happened to your search traffic between [week before start] and [week after completion]: clicks changed by [X%] and conversions by [Y%]. The largest changes were in [page type / topic]. We checked for technical causes and manual actions, and found [result]. Our recommendation is [specific plan, e.g. improve these 12 pages, merge these 8, keep these unchanged]. Recovery, if needed, usually takes months and may be tied to the next update, so we'll track progress monthly.

## Part 6: Common mistakes

1. **Reacting to a tracker** before Google confirms anything.
2. **Making many edits at once**, so you can't tell what worked.
3. **Comparing the wrong dates**, or ignoring holidays.
4. **Relying on impressions or average position** when clicks are cleaner, especially during known data issues.
5. **Blaming the update** for a technical problem such as blocked crawling.
6. **Promising recovery by a date.** Nobody can guarantee that.
7. **Skipping the log**, then forgetting what happened when the next update arrives.
8. **Ignoring business results.** Traffic without leads or sales isn't the goal.

---

## Sources

- Search Engine Roundtable, Google December 2026 Core Update Began Rolling Out Two Weeks Ago: https://www.seroundtable.com/google-december-2026-core-update-42666.html
- Search Engine Roundtable, Google December 2026 Core Update Has Completed Rolling Out: https://www.seroundtable.com/google-december-2026-core-update-done-42784.html
- Search Engine Roundtable, Google Preannounces January 2027 Core Update: https://www.seroundtable.com/google-preannounces-january-2027-core-update-42786.html
- Search Engine Roundtable, Google November 2026 Core Update Is Rolling Out: https://www.seroundtable.com/google-november-2026-core-update-42504.html
- Search Engine Roundtable, Google Search Console Generative AI Performance Report Data Bug Nov 9 - 11: https://www.seroundtable.com/google-generative-ai-performance-report-data-bug-42527.html
- Search Engine Roundtable, Google Search Console Precision Improvements In Branded Query Classification: https://www.seroundtable.com/google-search-console-improvements-in-branded-query-classification-42704.html
- Search Engine Roundtable, Google Search Now Forcing Login After 30 Results: https://www.seroundtable.com/google-search-login-30-results-42783.html
- Google Search Central, Core updates documentation: https://developers.google.com/search/updates/core-updates
- Search Engine Roundtable, Examples Of Sites Getting Hit By Google Search Holiday Updates (Dec 22, 2026): https://www.seroundtable.com/google-search-holiday-update-hits-42813.html

*Limitations: Google's wait-and-compare guidance comes from its core update documentation as reported by news sites, and I did not re-read the documentation for this guide. The templates and checklists are my own suggestions, not Google's. Update dates come from reports of Google's dashboard. Adapt the wording to your own clients and processes.*

---

I help businesses grow organically through technical SEO, on-page optimization and data-driven content strategy.

- X: [@saifseoexpert](https://x.com/saifseoexpert)
- Portfolio: [behance.net/saifcreatives](https://behance.net/saifcreatives)
