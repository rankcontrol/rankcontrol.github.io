---
title: "SEO Competitor Analysis, Worked Through: Why Gap Lists Mislead"
description: "Two rivals' gap lists held 3,054 different keywords and 1 shared one. I checked 29 on live Google on December 4, 2026: the rival's page showed for 3."
date: 2026-12-04 22:19:00 +0700
tags: [seo competitor analysis, keyword gap, competitor keywords, ai overviews, search intent]
image: /assets/img/gh-114-seo-competitor-analysis-hero.jpg
---

![An antique hourglass made of honey-amber resin with gold bands, floating in a painted sky under the title Gap Lists Mislead](/assets/img/gh-114-seo-competitor-analysis-hero.jpg)

On October 7, 2026, someone in r/SEOcompetitors wrote [that "competitor monitoring might be more useful than competitor analysis"](https://www.reddit.com/r/SEOcompetitors/comments/1wzwac5/i_think_competitor_monitoring_might_be_more/), and one reply said "A one off analysis is outdated by the time you act on it." I wanted to see how quickly that happens to a real one.

[RankControl, an AI SEO and AEO platform](https://rctrl.com), ran a worked example of SEO competitor analysis on October 19, 2026 and published it as [SEO Competitor Analysis: Find What Your Rivals Rank And Get Cited For](https://rctrl.com/blog/seo-competitor-analysis). It compared two help desk companies, Hiver (a help desk that works inside Gmail) and Help Scout, and found that a keyword gap sorted by search volume led with topics no help desk buyer searches for.

Keyword Gap. Keyword gap is a list of keywords where the competitor is in Google top 10 while you don't even rank. Dec 4, 2026. Again used the same data provider with that example. Also included another competitor, Gmelius. Shared inbox for Gmail. 29 gap keywords + 4 keywords from October post vs real results in Google

TL;DR: 3,054 unique gap keywords between these two. 1 keyword was in both. 55/1,036 were buying intent for Help Scout. 3 of the 29 were in the organic (non ad/regular results) search results for the competitor's page. 32 of 33 times there was an AI Overview (the AI generated response on top of regular results) on Google. Often two pulls of the same search, 10 minutes apart, give you different results.

## How we checked

**What was checked.** Data provider is DataForSEO, data for search; On December 4, 2026 I got: list of domains that have the highest number of common ranking keywords with hiverhq.com, list of keyword gaps between every competitor and hiverhq.com (US, en); amount of referring domains for 3 websites; actual Google results (US, en, desktop, with AI Overview loaded) for 33 searches. I've done 2 runs of each search. Interval: 14:30 to 14:32 UTC and 14:40 to 14:44 UTC. Saved responses. Also on the same day opened: homepages for 3 companies; google pages linked in here; reddit thread (read via reddit data api, since reddit blocks plain requests)

**Sample.** 29 gap keywords. For each rival, the 6 biggest search volume keywords, 1 per page of rival. Plus, for each rival, the 8 keywords (1 per page) that the provider marks as commercial/transactional with the highest cpc (minimum of 50 searches/month). 29th one is the only keyword that is in both lists. The remaining 4 searches are from the October post. As for another source, I pulled up the google results page of 7 of the searches with ZenRows (scraping service, US address).

**Limits.** I'm using gap lists, they are stored rankings so I don't know how old they are. With live results, it's one place, one device, one minute (according to [Search Console help](https://support.google.com/webmasters/answer/7576553), Google says results are "specific to the time, place, device, and recent history of the person searching").

I only considered a rival as being there if its domain showed up in the 7-10 organic results. I also pulled the top 30 for 5 of the searches. What page 1 "shows" is my interpretation. The provider has seen a reduction in keyword count for hiverhq.com from 9397 in October to 8530 on the 4th of December, so a portion of the change below may be due to their data and not the sites.

## Step 1: who shares keywords with Hiver

I asked them which domains share the most Google ranks with Hiver (they generate the list of rivals for you)

| Domain | Shared keywords on Oct 19 | Shared keywords on Dec 4 |
|---|---|---|
| zendesk.com | 3,671 | 3,196 |
| hubspot.com | 3,386 | 2,980 |
| indeed.com | 2,988 | 2,569 |
| zapier.com | 2,264 | 2,113 |
| microsoft.com | 1,993 | 1,856 |
| helpscout.com | 2,123 | 1,806 |
| mailmeteor.com | 1,862 | 1,767 |
| salesforce.com | 1,921 | 1,618 |
| gmelius.com | 1,782 | 1,552 |

Every count is lower, and Microsoft moved ahead of Help Scout. Indeed and Microsoft are there because they rank for general email topics, and nobody weighs them against a help desk.

I kept Help Scout, the October pick, and added Gmelius. Its homepage title reads "Your Team's AI-Powered Inbox for Gmail", and Hiver's homepage describes Hiver in Gmail as "a complete helpdesk right in Gmail", so both sell to Gmail teams. Hiver now also sells Hiver Omni, a platform that runs outside Gmail.

## Step 2: the gap, for two rivals

It's the same filter as RankControl's October run. I pick keywords where the competitor is in top 10 of google and hiver has no ranking in provider data. In addition, provider marks intent of each keyword: informational (learn something), navigational (looking for brand or site), commercial (comparing options), transactional (ready to do).

| Rival | Gap keywords | Informational | Navigational | Commercial | Transactional | Monthly searches (all / buying intent) |
|---|---|---|---|---|---|---|
| Help Scout | 1,036 | 847 | 134 | 38 | 17 | 281,690 / 7,820 |
| Gmelius | 2,019 | 1,501 | 309 | 121 | 88 | 1,104,820 / 56,100 |

Help Scout was 1158 keywords in October.

These 2 competitors are pretty even (according to the provider) at Help Scout 7259 keywords rank. Gmelius 6912 keywords rank.

But there's just 1 single keyword that's on both of their gaps list. "share email address" with 50 searches per month.

October's list didn't hold either. 813 of the 1,000 most searched keywords from the pull for October remain on Help Scout's gap list. 9 of the top 20 from October are missing. The top 2 are gone ("ea nasir" and "ea-nasir", 27,100 searches each), linking to a Help Scout post about the world's oldest complaint letter.

The links don't tell the whole story. The provider listed 28,598 referring domains (other sites linking to the domain) on December 4 for Help Scout, 6,215 for Hiver and 3,179 for Gmelius. For the first two it was 28,995 and 7,714 in October. Gmelius has less than Hiver for referring domains, but more than Help Scout for gap keywords. I haven't repeated the next step of the October post of looking for sites which link to two or more of your competitors but not you.

### What sits at the top

| Rival | Keyword | Searches a month | Rival's stored position | The rival's page |
|---|---|---|---|---|
| Help Scout | value prop | 14,800 | 8 | Blog post on value propositions |
| Help Scout | color psychology | 9,900 | 4 | Blog post on color in marketing |
| Help Scout | within how many days can a deleted view be restored | 6,600 | 2 | Help article, "About the Recently Deleted View" |
| Help Scout | helpscout | 6,600 | 1 | Homepage |
| Gmelius | grammarly ai | 110,000 | 3 | Blog post, "Is Grammarly AI Good?" |
| Gmelius | what does cc stand for in email | 40,500 | 3 | Blog post on CC and BCC |
| Gmelius | google drive logo | 27,100 | 7 | Logo download page |
| Gmelius | how to finish email | 22,200 | 4 | Blog post on ending an email |
| Gmelius | how to cancel chatgpt subscription | 22,200 | 3 | Blog post on cancelling ChatGPT |

The provider also includes 5 spellings of "google drive logo" as 5 keywords at 27,100 each. None of these is a search by someone selecting a help desk or shared inbox.

## Step 3: filter by intent, then sort by value

If you keep only commercial and transactional keywords, Help Scout drops to 55 keywords (total 2.8% of list's monthly searches) out of 1036. In Gmelius case, it's 209 keywords (5.1%).

The tag is a start. Help Scout's list labels "help scout career" and "light user" (a help article about a Help Scout user role) as transactional, "quotes for clients" as commercial (the page is 101 customer service quotes) and "uncommon goods store near me" as transactional (the page is titled "Uncommon Goods strives for better, not bigger"). Of Gmelius's 209, 67 name ChatGPT, Claude, Gemini, Copilot, Grammarly or DeepSeek, and they hold 19,970 of the 56,100 searches. "gemini price" alone has 8,100. Someone looking up Gemini's price is not shopping for a shared inbox.

October update was to sort the subset of buying on CPC cost. (CPC is the cost that the advertiser is paying to get a click on a search ad). So it's still the same 5 keywords on Help Scout's list but both columns shifted.

| Keyword | Searches, Oct 19 | Cost per click, Oct 19 | Searches, Dec 4 | Cost per click, Dec 4 |
|---|---|---|---|---|
| live chat for ecommerce | 210 | $188.90 | 140 | $0 |
| artificial intelligence customer service companies | 90 | $338.10 | 90 | $105.49 |
| outsource customer service for small business | 70 | $110.11 | 50 | $58.17 |
| patient communication software | 110 | $43.14 | 70 | $112.32 |
| comparison of help desk software | 140 | $22.93 | 110 | $132.92 |

A cost/click is an estimate, and it moved by a lot in 6 weeks.

## Step 4: does the rival still show up, and what else is there?

A gap list says a rival ranks. Does someone searching today see that? This table covers the 29 gap keywords: the first number is the first pull, the second the pull ten minutes later.

| Sample | Keywords | Rival's page in the organic results | AI Overview shown |
|---|---|---|---|
| Help Scout, top 6 by volume | 6 | 0 and 0 | 6 and 6 |
| Gmelius, top 6 by volume | 6 | 1 and 1 | 6 and 5 |
| Help Scout, top 8 buying by cost per click | 8 | 0 and 1 | 8 and 8 |
| Gmelius, top 8 buying by cost per click | 8 | 0 and 0 | 8 and 8 |
| On both lists | 1 | 1 and 1 | 1 and 1 |
| Total | 29 | 2 and 3 | 29 and 28 |

So both pulls the competitor had their page listed in organic results for 3 keywords: "google drive logo" (Gmelius, 8th), "share email address" (Help Scout, 3rd), "app for service" (Help Scout, 5th (2nd pull only)). And for 2 others, "color psychology" and "helpscout", helpscout.com showed as source within the AI Overview (but not within organic results). In top 30 results for 5 searches they only showed for the actual "helpscout" (22nd, blog index page).

ZenRows agreed on 5 gap keywords that I tested for: no Help Scout or Gmelius for "value prop", "patient communication software", "color psychology" (again, helpscout.com as AI Overview source), "email automation tool" or "comparison of help desk software". One October search disagreed (Hiver was listed for "hiver alternatives", and not in either of DataForSEO's pulls)

On page 1 you learn more than just labels.

I read it for the 16 (8 per competitor) keywords marked as commercial or transactional.

Of these 7 were vendor lists/roundups, 1 was how-to guides + mass mailing tools mixed together.

And 8 were other.

| Help Scout's buying keyword | Searches a month | Stored position | Help Scout live (1st / 2nd pull) | What page 1 showed |
|---|---|---|---|---|
| comparison of help desk software | 110 | 7 | no / no | Roundups of help desk tools (ONES, Super Monitoring, Sobot) |
| patient communication software | 70 | 5 | no / no | Vendor lists and review sites (Emitrr, Capterra, GetApp) |
| artificial intelligence customer service companies | 90 | 5 | no / no | Lists of AI customer service vendors |
| outsource customer service for small business | 50 | 10 | no / no | Outsourcing firms (Ringly, Helpware, Smith.ai) |
| resolve ai pricing | 50 | 8 | no / no | Pages about other products called Resolve AI or ResolveAI |
| companies with the best customer service | 480 | 10 | no / no | Employer rankings (Glassdoor, Zippia, Wellfound) |
| app for service | 1,000 | 9 | no / yes, 5th | App store listings and field service apps |
| email api for developers | 50 | 9 | no / no | Email-sending API vendors (Moosend, UniOne, Mailazy) |

help scout's "resolve ai pricing" page is a help article on the pricing for ai resolutions (same words in search, different topic) and their "email api for developers" page is a mailbox api endpoint (same words in search, different topic). gmelius's 8 showed templates ("payment confirmation email sample"), how tos ("create a listserv in gmail"), comparisons of chatbots. 2 vendor lists. and no gmelius for all 8 in both pulls

![Poster of six figures from the December 4, 2026 check: 1,036 gap keywords for one rival and 2,019 for another, 1 keyword on both lists, 55 of 1,036 with buying intent, 3 of 29 rival pages in live results and 32 of 33 searches with AI Overviews](/assets/img/gh-114-seo-competitor-analysis-info-t1.jpg)

*Figures from my December 4, 2026 re-run of RankControl's October help desk example. Rival A is Help Scout and rival B is Gmelius.*

Hiver, which the gap lists treat as having no ranking, showed up once in DataForSEO's 66 pulls: at 4th in the second pull for "outsource customer service for small business", with a post on customer service outsourcing vendors.

## The AI Overview is its own list

So, 32 out of 33 searches per pull, AI Overview showed up on each time (with median of 7 listed sources).  Domains for sources shown in response: YouTube in 28 of 64 AI Overviews, Reddit in 14.  Help Scout's domain was a source for 2 searches per pull.  Gmelius's and Hiver's never were.

Google's [guidance on AI features](https://developers.google.com/search/docs/appearance/ai-features) lists "query fan-out" among the techniques behind AI Overviews and AI Mode, and defines it as "A set of concurrent, related queries generated by the model to request more information and fetch additional relevant search results to address the user's query." A cited page can come from one of those extra searches, and helpscout.com as a "color psychology" source is a page in the answer and not in the list below it.

Here are the six October searches. The results for October are beside the results for December 4.

| Search | October 19 | December 4, first and second pull |
|---|---|---|
| live chat for ecommerce | Help Scout 8th. AI Overview: LiveChat, Zoho, EverHelp | Help Scout absent. AI Overview: Zoho, LiveChat, Deskmoz, Letsengaige, SupportYourApp in both pulls |
| patient communication software | Help Scout 3rd. AI Overview: PubNub, Patterson Dental, Phreesia | Help Scout absent. AI Overview: Smarterway in the first pull; PubNub, NexHealth, Weave and three others in the second |
| hiver alternatives | Hiver 2nd, 4th and 7th. AI Overview: five rivals, not Hiver | Hiver absent. AI Overview: Drag, Keeping, Missive in both pulls |
| help scout alternatives | Help Scout absent. AI Overview: Helpmonks, monday.com, doversus | Help Scout absent. AI Overview: Front, HappyFox, HelpSpace, Missive in both pulls |
| shared inbox for gmail | Reddit 1st, Hiver absent. AI Overview: Reddit, Gmelius, Medium | First pull: no AI Overview, Reddit 3rd. Second pull: AI Overview with Front, Reddit, Medium and three others, Gmelius 6th. Hiver absent |
| comparison of help desk software | The October pull failed | Help Scout absent. AI Overview: Zoho in both pulls, HelpSpot in the second |

Between the two pulls of December 4, the organic results of a search shared a median of 2 domains. For 16 of the 33 searches they shared 0 or 1, and for 7 they shared 6 or more. Google's help page, quoted above, says results depend on time, place, device and history, and this is how that looks in practice: an analysis built on one pull is one sample.

## What I would change in the process

1. **Pick the rivals deliberately.** Two rivals of similar size had 1 gap keyword in common out of 3,054. Each list describes that rival's content, and the other rival's list would have sent you elsewhere.
2. **Read page 1 before the volume column.** Seven of the 16 buying-tagged searches showed vendor lists, so the page that answers them is a roundup. The other 9 showed templates, how-tos, app stores, company rankings or another company's pricing.
3. **Check the AI Overview sources as their own list.** Of the 106 source domains the first pull's AI Overviews showed, 11 were also in that search's organic results (12 of 112 in the second pull), and for "help scout alternatives" they shared no name with October's.
4. **Date the pull and repeat the live check.** 187 of October's top 1,000 were off the list in six weeks, and one cost per click rose from $22.93 to $132.92 while another fell from $338.10 to $105.49.
5. **Re-check monthly.** RankControl's October post suggests one full analysis or two a year, with monthly checks of ten buying searches in between, which fits the reply that a one-off analysis is outdated by the time you act on it.

December review of four rows of RankControl October page plan:

| October page plan | December 4 check |
|---|---|
| Industry pages, such as patient communication software | Help Scout's page absent in both pulls. Page 1 is vendor lists and review sites. Verify before building |
| An honest guide to help desk software | Page 1 is vendor roundups, Help Scout's guide absent, Zoho cited in the AI Overview |
| A fair alternatives page, plus Reddit answers | AI Overview names Drag, Keeping and Missive. Hiver not in the organic results of either DataForSEO pull |
| A plain guide to shared inboxes in Gmail | Page 1 is guides, Reddit and LinkedIn. Gmelius 6th in the second pull only |

For doing the repeat checks, RankControl's Google vs AI [puts each tracked question's Google place beside its AI answers](https://rctrl.com/analytics), and its Google rank check records whether an AI Overview showed and whether your page was one of its sources. RankControl tracks up to 10 competitors and shows the questions each one wins in AI answers every week. It follows the questions you choose, so it does not produce a gap list like the one above. That part still comes from a data provider.

RankControl's estimate is about a day for the whole analysis with a paid tool. An hour to find your competitors and the difference. Then 3 or 4 hours for filtering and reading it. 2-3 hrs for AI citations and links. Then about 2 hours a month to watch it.

You can do a cut down version for free. Search console lists the searches you are already ranking for. Manually search for your top 10 most important buying questions. Take note of who ranks, who AI overview references, do it twice.
