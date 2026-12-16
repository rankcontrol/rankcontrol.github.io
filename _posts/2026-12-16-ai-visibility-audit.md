---
title: "How to Run an AI Visibility Audit in One Afternoon"
description: "ChatGPT named 1 of 49 small businesses on October 19 and the same one on December 16. A four-hour AI visibility audit built on those checks."
date: 2026-12-16 18:47:00 +0700
tags: [ai visibility audit, ai search audit, chatgpt visibility, ai crawlers, small business seo]
image: /assets/img/gh-121-ai-visibility-audit-hero.jpg
---

![A brass sundial on a stone plinth with a magnifying glass across its dial and a checklist clipboard, painted into a ceiling fresco sky under the title AI Visibility Audit](/assets/img/gh-121-ai-visibility-audit-hero.jpg)

On September 13, 2026, someone in r/smallbusiness asked, "Anyone had a customer say they found you through ChatGPT instead of Google?"

A home inspector in the replies said a few clients that year had named ChatGPT, and listed the reviews the business had on Google, Yelp and HomeAdvisor. I wanted to see how often ChatGPT names the small businesses that Google lists.

[RankControl, an AI SEO and AEO platform](https://rctrl.com), ran a first version of that test on October 19, 2026 and published it as [How To Run An AI Visibility Audit In One Afternoon](https://rctrl.com/blog/ai-visibility-audit).

Compared 49 small businesses in Google for 12 common search terms (like "plumber austin tx" or "buy loose leaf tea online" etc) and then asked ChatGPT those same 12 search terms. 
 ChatGPT suggested 1 of the 49 (for "plumber austin tx" it was ABC Home & Commercial Services). No luck with the other 48.

I re-ran everything on December 16, 2026: the 12 searches on Google and ChatGPT, two pulls each, and the technical checks on all 49 sites. ChatGPT named the same business, and only that one, in both pulls. The rest of this post is the four-hour plan built on those two dates.

## The plan at a glance

| Clock | Step | Minutes |
|---|---|---|
| 1:00 | Write 10 to 15 questions a buyer would type | 30 |
| 1:30 | Ask ChatGPT, Perplexity, Gemini and Google's AI Mode | 60 |
| 2:30 | Check that AI crawlers can get in | 30 |
| 3:00 | Check the facts machines read | 30 |
| 3:30 | List the sites AI relies on instead of yours | 45 |
| 4:15 | Read the free reports from Bing and Google | 15 |
| 4:30 | Write a one-page report | 30 |

That's 240 minutes. So end of the afternoon at 5:00.

It's the sequence found from the 49 sites. So the first two steps determine if you are named. Then the next three determine why not.

## How we checked

**What was checked.** I took Google US English results for all 12 searches (30 organic results deep, with the AI Overview loaded, the AI written box on top of the results) and ChatGPT response for the same search query. Both came through the data provider (DataForSEO) who sells search results by API.

I read the robots.txt for all 49 of the sites (this is the file that tells bots where they can go). Then I also downloaded the homepage 5 times, first as normal with my Chrome browser, then once for each (GPTBot, OAI-SearchBot, ClaudeBot and PerplexityBot) user agent (that's the name that a visitor presents).

Lastly I listed the schema.org types in the structured data of the homepages. The labels in the code that tell machines the type of page.

**When.** RankControl first ran their version October 19, 2026. I ran mine December 16, 2026. Two Google and ChatGPT pulls at 11:11 and 11:13 UTC. Starting the site checks at 11:14 UTC.

**Sample.** 49 sites: 27 local businesses, 14 online shops and 8 software companies. The local searches were "plumber austin tx", "dentist denver co", "hvac repair phoenix", "family lawyer san diego", "roofing company charlotte nc" and "bakery portland oregon".

The shop searches were "handmade soap shop", "buy loose leaf tea online" and "handmade leather wallet". The software searches were "invoice software for freelancers", "scheduling software for salons" and "project management tool for agencies".

Sites were taken from the top 30 organic google results (minus directories, review sites, publishers, big brands etc.) for each search. Up to 6 sites for each search.

**Limits.** 4 of them are important to note in regards to tables below.

- The crawler requests came from one Mac with a bot's name typed into the request. A content delivery network (CDN, the service in front of a site) that checks where a real crawler's traffic comes from could treat a genuine bot differently.
- The October article calls the 49 "page-one" sites. The saved October data shows they came from the first 30 results, and in a second pull the same day 24 of the 49 sat in the top 10. Read them as sites Google lists for the search.
- DataForSEO's pulls are not the ChatGPT app and not your own Google. They use one location (the United States) and one device type, and they change from pull to pull, as the volatility section below shows.
- "Business markup" means a schema type that names an organization, a local business, a product or a business subtype. That rule gives 14 of 42 on the October data, the same as RankControl's count.

## What the 49 sites showed on October 19 and December 16

| Check | October 19 (RankControl) | December 16 (my re-run) |
|---|---|---|
| Named by ChatGPT for the search the site is listed for | 1 of 49 | 1 of 49, the same business, in both pulls |
| Google AI Overview shown | 5 of 12 searches | 10 of 12 in the first pull, 9 of 12 in the second |
| Named or cited in a Google AI Overview | 1 of 49 (a linked source) | 3 of 49 in each pull, 1 of them in both |
| robots.txt blocking an AI crawler | 0 of 41 readable files | 1 of 39 readable files |
| Served a browser but refused a request naming an AI crawler | 4 of 42 | 4 of 40 |
| Refused every scripted request | 7 of 49 | the same 7 of 49 |
| No Organization, LocalBusiness or Product markup | 14 of 42 | 12 of 40 |

![Poster of six figures from the two checks: 1 of 49 sites named by ChatGPT on October 19 and 1 of 49 on December 16, 0 of 41 robots.txt files blocking AI crawlers on October 19 and 1 of 39 on December 16, 7 of 49 sites refusing every scripted request, and 14 of 42 with no business markup in October](/assets/img/gh-121-ai-visibility-audit-info-t1.jpg)

*Figures from RankControl's October 19, 2026 test and my December 16, 2026 re-run of the same 49 sites.*

On December 16 the three businesses named in an AI Overview in the first pull were Reliant Plumbing, Parker & Sons and Woolly Made. In the second pull they were Parker & Sons, Lost Dutchman Leather and Mr. Lentz.

For the two home-service searches the links behind the names pointed to Google's own pages, not to the businesses' sites. October counted only linked sources.

In October, ChatGPT gave no sources for the Austin plumber and Denver dentist searches, and named businesses from what it already knew. For the rest of the local searches it cited directories, review sites, city guides and public bodies.

For example: Angi and Expertise.com (roofers); ConsumerAffairs and Arizona contractor licensing board (Phoenix heating/cooling companies); Eater and Travel Portland (Portland bakeries). In another case (family law in San Diego), it referenced the Legal Aid Society of San Diego, the State Bar of California, and the county court all in one answer.

No local answer in October cited a business's own website. On December 16 that changed for two searches.

The Charlotte roofing answer cited roofers' own sites in both pulls (four sites, then two), where October's had cited Angi and Expertise.com. The San Diego family law answer in the second pull cited four law firms' sites. The Phoenix heating and cooling and Portland bakery answers cited no sources in either pull, where October's had cited four and six.

Online stores did slightly better in October. In October, ChatGPT cited seller sites like Adagio, Harney & Sons, Rishi for loose leaf tea. On December 16, ChatGPT cited the same 3 again. The sellers were not the same 4 that were sampled.

There's two more things in the table that should have a footnote. And then two more that give an error or fail to connect on at least one request on December 16 and aren't included as refusals. And then Top Hat Roofing is the one robots.txt block, and that's in the 2:30 step.

## Why one pull is not an audit

The 2nd Google pull on December 16 was 2 minutes after the 1st one.
Same words/location/device.

| For the 49 sites | First pull, 11:11 UTC | Second pull, 11:13 UTC |
|---|---|---|
| In Google's top 10 for their search | 1 | 6 |
| In Google's first 30 results | 1 | 10 |
| Searches with an AI Overview | 10 of 12 | 9 of 12 |
| Sites cited by ChatGPT for Charlotte roofing | 4 roofers | 2 roofers |

For the same search they shared a median of 2 domains in the top 10 lists.

For 4 out of 12 searches they shared 0 or 1 domains in the top 10 lists.

Hence the below plan of running each question twice and hence why a single screenshot of a single answer is not a finding.

## 1:00 Write your questions (30 minutes)

Create 10 to 15 questions in the form a user might enter them (without your brand name). Some broad (e.g. "best plumber in Austin") others more focused (e.g. "who fixes a slab leak in Austin") and include 1 or 2 comparisons with a specific competitor.

So that's how the 12 searches went in the test, which is on a smaller scale with six local searches and three software and three shops. Freeze the list once you write it. So you can always do the same questions next month.

## 1:30 Ask the engines (60 minutes)

Try running each of the questions through ChatGPT, Perplexity, Gemini and Google's AI Mode (each in a new private window, or logged out to prevent your chat history and memory from affecting the results):

And for each result, note these 4 points:

do you come up? is your site referenced? who are the competitors that come up? What other sites did it reference for answers? 
For each one, ask "what is" and your business name. Are the facts correct?

For each question, run it twice with a few minutes between and have a column for the things that show up both times. So of the 3 businesses that were either mentioned or referenced in AI Overview in each of the pulls, only 1 showed up both times (December 16).

In the r/smallbusiness thread, the person who started it told another commenter to ask ChatGPT where it got an answer: "It'll usually name the pages and that's your answer."

Treat that as a lead to check rather than a log of what the model read. For "plumber austin tx" the provider returned no sources on October 19 or in either December pull, so there was nothing to ask about.

## 2:30 Check that the doors are open (30 minutes)

In the test, robots.txt was almost never the problem: 0 of 41 readable files blocked an AI crawler in October. Read it anyway, and read the version your server actually returns, not the file in your codebase. Open yourdomain.com/robots.txt in a plain browser window.

On April 21, 2026, a r/SEO post ("Cloudflare has been quietly blocking GPTBot and PerplexityBot on my site for months. Here's how to check yours.") described the trap: the poster's Next.js robots.txt accepts all AI crawlers, but at runtime a "BEGIN Cloudflare Managed content" block disallows GPTBot, ClaudeBot, and Google-Extended.

The poster had spent the morning wondering why the site never showed up in AI search tools.

Replies disagreed on how the block got there. One said the setting is off by default. Another said none of a bit over 1,000 Cloudflare sites they checked had it on. A third said about 50% of the Cloudflare sites they had audited over the past 2 to 3 months had it on, and the owners did not know.

The December 16 data has a live example. Top Hat Roofing's robots.txt had no AI rules in October. On December 16 it contained a "BEGIN Cloudflare Managed content" block that lists a long run of crawlers under a "Training crawlers" heading, GPTBot, ClaudeBot and Google-Extended among them.

Their server didn't allow any request with GPTBot, ClaudeBot and PerplexityBot names on that day. It answered the one naming OAI-SearchBot.

And also Cloudflare has changed its opinion. There is a note in the changelog from July 1, 2026. They stated that they will start to ban Training and Agent bots on the pages with ads for the new domains from September 15.

According to this [AI Crawler and Agent access policies](https://developers.cloudflare.com/bots/additional-configurations/block-ai-bots/) page, last updated on November 2, when new domains are created the default is for Search/Agents/Training all to be Allow. I don't see a changelog entry to indicate how this changed so check your own account's setting.

That's a risk that's even higher up the stack: in the CDN or the firewall. In both of the runs, 4 sites would respond to an ordinary browser, but refused at least one request with an identified AI crawler. And there were 7 sites which blocked all scripted requests, no matter what the name.

Go into the bot settings of your CDN, see what's turned on.

If you have access to your server logs, search for hits from GPTBot, OAI-SearchBot, ClaudeBot and PerplexityBot.

## 3:00 Check the facts machines read (30 minutes)

Do the google rich results test on your home page and see what structured data is returned. In October 14 out of 42 of readable sites (1/3) did not have any business markup. On December 16 it was 12 out of 40 (30%) not having business markup. Otherwise the engine is just going to read your name, address and hours from your page text.

Then, make sure that name, address, phone number, hours, prices, etc. are the same on your site, your Google Business Profile, and the directories you found in the previous step.

On the r/smallbusiness thread there was a response that said that if you have a business name that is similar to someone else's, AI "merges you or skips you", so be "boringly consistent" in your name and what you do. Inconsistencies are the sort of minor things that a search engine will echo back to a buyer.

## 3:30 Find who AI trusts instead of you (45 minutes)

Look back in your 1:30 notes and start listing all of the sites that your answers were drawing from. In the local piece of the sample it was directories and review sites and city guides and (in one search) Arizona contractor licensing board. In the software searches, it was mostly review sites and comparison posts.

So, this is your list of things to do. Get hold of the directories that popped up and make sure your profile is nice and tidy, solicit reviews from satisfied customers on the sites the search engines are reading, and pitch those guides and comparison articles that are getting referenced rather than you.

The home inspector in r/smallbusiness said they have "a good number of reviews on my Google listing" (plus yelp and homeadvisor).  And another business owner in that thread says "My reviews are driving AI to our site."

## 4:15 Add the free data from Bing and Google (15 minutes)

To complement the manual checks, there are two free reports available. Bing Webmaster Tools has a report on AI Performance.

According to [Microsoft's February 10, 2026 announcement](https://blogs.bing.com/webmaster/February-2026/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview), the report displays the frequency of your site's citations in responses within Microsoft Copilot, AI-generated summaries within Bing and some partner integrations. It includes the total number of citations, average number of pages cited daily, individual page citation counts, and a sample of the grounding queries (phrases used by the AI to fetch content).

Google Search Console shows a generative AI performance report.
According to [Google's help page](https://support.google.com/webmasters/answer/16984139), it includes the performance of AI Overviews/AI Mode (click and impression) per page/country/device/date.
It has been rolled out to all properties globally since August 31, 2026.

It doesn't count queries, so it's not showing you what searches returned the pages. 
 For Bing their surface list doesn't even list ChatGPT or perplexity.  Google page says it doesn't include the Gemini app in its report. 
 So take note for this month the numbers from both of them in your report and forget about it.

## 4:30 Write a one-page report (30 minutes)

Keep it on one page. That's what makes it something you'll run again, and what makes it something a boss or client will read through.

| Section | What goes in it |
|---|---|
| Questions checked | Your 10 to 15 questions and the date |
| Named or cited | Per engine, how many answers named you and how many cited your site |
| Who appears instead | The competitors and the third-party sites engines relied on |
| Blocks found | robots.txt, CDN and firewall settings, with what you changed |
| Fact errors | Anything an engine got wrong about you, and where it likely came from |
| First three fixes | The three changes you will make this month |

## What to skip in one afternoon

Not including a rendering test is fine. The lowest raw home page count of readable sites in October was 234 words of text (including menus) that can be viewed without a script. That's typical for WordPress, Shopify and other sites.

If you have an SPA site, test rendering first. That's more important than anything on this list.

Don't bother with rewriting content or rebuilding your schema for now. That's not for the audit. That's a fix. You should put that in "first three fixes" on the report. Not four hours that you've already done.

## After the afternoon

An audit is a snapshot. Between October 19 and December 16, ChatGPT named the same 1 of 49 businesses, but the sources it cited for the Charlotte roofing search went from Angi and Expertise.com to roofers' own sites.

Two answers that cited 4 and 6 sources in October cited none, and Google's AI Overview appeared on 10 and 9 of the 12 searches instead of 5. Rerun your fixed list every month, which takes about two hours once the list exists.

You can do all of this by hand. RankControl's AI visibility tracker tracks [citations across 7 AI engines](https://rctrl.com/ai-visibility): ChatGPT, Perplexity, Gemini, Google AI Mode, DeepSeek, Google AI Overviews and Bing AI Summary, with Claude and Grok on your own API keys, and it re-checks 100 tracked questions every week.

Next step: Today, compose the 12 questions and run each one twice.
