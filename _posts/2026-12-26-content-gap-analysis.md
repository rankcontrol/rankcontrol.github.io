---
title: "We Mapped 3,874 Competitor Blog Posts. Only a Few Gaps Were Worth It."
description: "A content gap analysis of 3,874 standing desk blog posts cut 29 gaps to six. On December 18 I re-ran the sitemaps, Google results and AI answers."
date: 2026-12-27 13:10:00 +0700
tags: [content gap analysis, competitor content analysis, keyword gap analysis, backlink gap analysis, ecommerce seo]
image: /assets/img/gh-138-content-gap-analysis-hero.jpg
---

![A brass frame holding cream stone tiles with one tile missing and the loose tile floating beside it, painted into a ceiling fresco sky under the title Content Gap Analysis](/assets/img/gh-138-content-gap-analysis-hero.jpg)

Someone posted to r/content_marketing on June 18, 2026, "Content Gap Analysis: How Do You Do It?". A day before, to r/bigseo, there was a post "How do you identify content Gaps?". The answers I saw pointed out places to find information (e.g. support tickets, Search Console), but I didn't see any final result of a content gap analysis with numbers etc.

[RankControl, an AI SEO and AEO platform](https://rctrl.com), ran one on October 19, 2026. It pulled every blog post that four standing desk brands had ever published, 3,874 in all, and listed the topics three of them cover that the fourth, Vari, does not. The first pass found 29 gaps, and about six survived the checks.

It was published October 27 under [Content Gap Analysis: Find The Topics Your Competitors Cover And You Don't](https://rctrl.com/blog/content-gap-analysis).

December 18, 2026 I re-ran everything that can be re-run: 4 sitemaps, search volumes, Google's results and AI answers for 15 searches. Also ChatGPT for 9 searches and both Reddit threads. I say where December is the same as October, and where it isn't.

## The short answer

A content gap analysis is a topic comparison. You record what your competitors are writing. You categorize it by topic. You flag what they're writing in a topic you're not. Keyword gap analysis is comparison of searches they rank for. Backlink gap analysis is comparison of sites linking to each one.

RankControl has a SEO competitor analysis entry that already does keyword gap comparison of two help desk tools. So this post is limited to topics and mentions links only at the tail.

There's no point to filling most gaps. Out of 29 there were something like 6 that remained after checking against both search demand and the winner of the results page.

All six still show up as active on December 18. No publications from Vari so far. No brand (out of 4 brands) managed to show up in the top 10 Google results for any of these.

What remained the same and what changed.

| Check | October 19, 2026 | December 18, 2026 |
|---|---|---|
| Blog posts across the four brands | 3,874 | 3,648 |
| Topic gaps (Vari has none, at least 2 of 3 rivals do) | 29 | the same 29 topics |
| Vari articles on any of the 29 topics | 0 | 0 |
| Searches, of 15, with one of the four brands in Google's top 10 | 4 | 0 |
| Searches with Reddit in Google's top three results | 9 | 2 |
| Searches where Reddit is a source in the AI Overview | 4 of 15 | 8 of the 14 that showed one |
| Searches where YouTube is a source in the AI Overview | 12 of 15 | 11 of the 14 that showed one |
| ChatGPT answers that cited no source | 10 of 15 | 8 of the 9 re-asked (5 of the same 9 in October) |

![Tall poster titled 29 Content Gaps Cut to 6 with six figures: 3,874 blog posts from 4 brands on October 19, 29 topic gaps found, 6 gaps left worth writing, 4 of 15 searches had a brand in the top 10 on October 19, 0 of 15 searches had one on December 18, and 61 backlink gap sites of which about 10 are real](/assets/img/gh-138-content-gap-analysis-info-t1.jpg)

*Six figures from this post: the October 19 count and the December 18 re-read.*

## How we checked

**What.** On October 19, 2026, RankControl pulled in the sitemap for each brand, retained URLs of the blog, resource posts, and categorized each URL under 45 hand-written topics for buyers. Then used search data provider, DataForSEO, to perform a search on Google for 15 of the gap topics and checked the AI Overview (Google's answer box above the results) for each one.

It asked ChatGPT the same 15 questions through a service that returns the answer and any sources it cited.

**When, and how I re-checked.** On December 18, 2026, I ran RankControl's October scripts again on fresh sitemaps, with the same URL filters and the same 45 topic patterns. I pulled the search volumes again, read Google's results for the 15 searches and for the two crossed off in Step 3, and asked ChatGPT 9 of the 15 questions.

I've also reread the two Reddit threads via data service (AgntData). It's 29 calls to DataForSEO and roughly $0.18.

**Sample.** 4 blogs, all 29 gap topics. 15 Google searches (US, English). 9 ChatGPT questions. The six on the final list and sciatica/balance board/under desk treadmill.

**Limits.** See bottom. The key two things to keep in mind. Google results were not the same when I hit a search two times a minute apart. And there are a couple of things in the file for October results that are not in the published post. I note where they come up.

## Why Vari, and why these three rivals

RankControl chose Vari because their resource center is pretty normal for a mid size brand. The other three (Uplift, Branch, and Autonomous) also sell standing desks and office chairs online.

## Step 1: List every page your competitors publish

No need for a paid tool to do that. Sitemaps are a file containing a list of all the pages that a site wants search engines to index. Typically, the robots.txt at the domain root will tell you where the sitemap is.

Google's documentation says Google, Bing and other major search engines support a sitemap line in robots.txt, and that the line "points to the location of a sitemap or sitemap index file." [Google's page](https://developers.google.com/search/docs/crawling-indexing/robots/robots_txt) was last updated on December 4, 2026.

RankControl pulled down brand sitemaps on October 19. They kept just the URLs for blogs and resources. FlexiSpot didn't have anything for the script to get at. (It's still HTTP 403 on December 18 on a straight request to the sitemap.) So they skipped that competitor.

| Brand | Blog or resource articles, October 19 | December 18 |
|---|---|---|
| Autonomous | 3,406 | 3,171 (24 new, 259 gone) |
| Branch | 192 | 192 |
| Uplift | 163 | 172 (16 new, 7 gone) |
| Vari | 113 | 113 |
| Total | 3,874 | 3,648 |

I used the same URL filters as the script for October. Vari's /resource-center-articles/ pages, Uplift's /blog/ pages (and the old blog path). Branch's /blogs/ pages. Autonomous's /ourblog/ pages. No changes for Vari, Branch. There's no way a sitemap is going to tell you why 259 URLs are gone (Autonomous)

Uplift responded with HTTP 429 to simple requests for robots.txt and sitemap. So I read their sitemap with proxy service, ZenRows.

Last part of the URL, slugs, can tell you much before you actually read the content. Branch has their slugs like questions buyer would search, eg: `how-long-should-you-stand-at-a-standing-desk` and `office-chair-sinking-fix`.

Roughly two-thirds of Vari's 113 articles (by RankControl's sort) are not about desks but instead Vari and culture/return to the office. Vari's Resource Center filters include COVID-19 Response, Culture, Elevating Women, News and Press Release. I did not redo that sort.

## Step 2: Group the pages into topics

A list of 3,874 URLs isn't a plan. RankControl manually wrote 45 buyer topics (from "how long to stand at a standing desk" to "standing desk wobble") and they've pattern matched every slug to those topics.

If Vari didn't have an article for a topic and 2 or more of the 3 competitors did it was considered a gap. 29 gaps. Each cell: articles by slug matched to the topic.

| Topic | Vari | Uplift | Branch | Autonomous, Oct 19 | Autonomous, Dec 18 |
|---|---|---|---|---|---|
| How long to stand at a standing desk | 0 | 2 | 2 | 2 | 2 |
| Under desk treadmills | 0 | 1 | 2 | 36 | 33 |
| Cable management | 0 | 5 | 2 | 7 | 7 |
| Standing desk height | 0 | 0 | 3 | 4 | 4 |
| Dual monitor setup | 0 | 0 | 3 | 20 | 20 |
| Tech neck | 0 | 0 | 1 | 14 | 14 |
| Standing desk weight capacity | 0 | 2 | 0 | 3 | 3 |

In these 7 rows, Uplift, Branch, and Vari are identical for both dates.

You can't use slug matching as a scalpel. It won't pick up on a site that has information about any given topic on a page with a non-related URL. So think of it as a long and very imprecise list. The following 3 steps are there to reduce the size.

So on December 18, the same patterns on the new URL lists found the same 29 gaps...no article on Vari for any of them. Of 45 topics, 19 changed numbers. All 19 showed an Autonomous count drop (e.g. gaming went from 201 to 195).

Uplift changed 3 rows. Added 1 match for both "how to adjust office chair" (post about office chair height) and "laptop ergonomics" (post about mounting laptop next to monitor, 16 new posts). Dropped 1 match from 4 to 3 for "ergonomic chair".

## Step 3: Cross off gaps a product page already covers

Do you already rank for it? Before you even start writing, see if you're already ranking for the topic. For example, on October 19 RankControl grabbed the top 1,000 searches Vari was ranking for on first 2 pages of Google and cross referenced it to the gap list.

Almost immediately 2 gaps closed. Vari was already ranking first for "anti fatigue mat standing desk" (its standing mats category page). And also already fourth for "l shaped standing desk" (product page). Writing a blog for either will only compete with other Vari pages for the same click.

On December 18 DataForSEO's Labs database (which keeps track of each keyword rank) recorded those 2 Vari pages lower. For example, "anti fatigue mat standing desk" ranks fourth (last update: November 22) and "l shaped standing desk" ranks eighth (last update: November 21).

I wasn't seeing Vari as one of the first 8 or 7 of the regular organic (unpaid) Google reads I was doing live that day for either of the two searches. I did "anti fatigue mat standing desk" twice, a minute apart. There were only 3 sites in common out of the 8 in both lists. Vari wasn't there.

Well, this is most important in ecommerce. Usually a topic gap is a product search and you solve it with a better category page, not an additional article.

## Step 4: Check that people search for it

RankControl grabbed the US monthly searches for each remaining gap. Major spread. DataForSEO reports them (Google Ads data) and I grabbed them again on December 18.

| Gap search | US searches a month, October 19 | December 18 |
|---|---|---|
| under desk treadmill | 60,500 | 49,500 |
| tech neck | 33,100 | 40,500 |
| dual monitor setup | 18,100 | 18,100 |
| standard desk size | 1,600 | 1,600 |
| standing desk height | 1,300 | 1,300 |
| standing desk cable management | 1,300 | 1,300 |
| standing desk calories burned | 170 | 170 |
| how long should you stand at a standing desk | 140 | 140 |
| standing desk weight capacity | 20 | 10 |

So there are 6 of the 9 that are the same. Treadmills went down. Tech neck went up. Weight capacity went down from 20 to 10. And "Standing desk wobble", on the final list, is 90 for both pulls. This is from the October results file, not the posted post.

"Standing desk weight capacity" gets probably 20 or so searches a month. Low volume isn't necessarily a no-go, because the person who's searching is close to being a customer, which can be more valuable than having thousands of lay readers casually passing by.

## Step 5: See who actually wins each search

Most gap reports don't go this far (and it definitely changed things more than any other one). On October 19, RankControl searched for 15 gaps in Google. Looked at the AI Overview for each. Then asked ChatGPT the same question.

No brand was the big winner in any of these. Combined they only appeared in Google's top 10 for 4 out of 15 searches. Meanwhile Reddit was in the top 3 for 9 searches. YouTube appeared for 12/15 AI Overviews.

Health-adjacent topics turned up in clinics, hospitals, etc. Things like tech neck, sciatica and wrist pain (mouse) showed up in pages of spine centers and orthopedic places and hospitals. ChatGPT pulled in pages from NHS (UK's National Health Service) when it answered sciatica, etc. You're not going to outrank one of those, and you probably shouldn't try for one of those as a furniture brand.

In 10 of 15 questions, ChatGPT didn't provide any source at all (ie it's just answering based on its knowledge). E.g. "how long should you stand at a standing desk", no page to cite. It won't be fast to have a page included in the ChatGPT answer even if you write a page (the same page can still rank well on Google though).

### What the December 18 re-run showed

The Google results moved a lot. None of the four brands held a top 10 organic spot on any of the 15 searches, against 4 in October. The lists are not stable, though: two reads of one search a minute apart overlapped on 3 of 8 sites, so "no brand in any of 18 reads" is firmer than any single position.

Reddit held a top three organic spot on 2 of the 15 searches, against 9 in October. Google's AI Overview used Reddit as a source on 8 of the 14 that showed one, against 4 in October. YouTube was a source on 11 of those 14, against 12 of 15.

The cable management read showed no AI Overview at all on December 18, and in October it had one.

Google's documentation says a page "must be indexed and eligible to be shown in Google Search with a snippet" to be eligible for its generative AI features. [That page](https://developers.google.com/search/docs/appearance/ai-features) was last updated on December 2, 2026. An AI Overview source is therefore a page Google could also show as an ordinary result. ChatGPT's cited sources are a separate list, below.

Does this apply to tech neck? For tech neck, there were 6 organic results on December 18, which were all from hospitals or health system: Mayo Clinic Health System, NewYork-Presbyterian, Yale Medicine, Mass General Brigham, Jefferson Health, Emory Healthcare.

Not as much for the other two. For "best sitting position for sciatica" the first organic result was a May 16, 2022 article on FlexiSpot UK. "Wrist pain from mouse" had a YouTube video, a bracing brand's page and a developer's blog among the top 5.

I re-asked 9 out of the 15 questions on ChatGPT (six out of the final list + sciatica, balance board and under desk treadmill). It gave sources for one of the 9 (Consumer Reports and Good Housekeeping on under desk treadmill) and for none of the other 8.

That's interesting. In October, it cited sources from 4 of the same 9 (there were 6 NHS pages about sciatica). By December 18, there were no sources cited in the sciatica answer. When I asked for "standing desk balance board", ChatGPT search shows 24 pages. There were no sources in the answer.

## More posts did not mean more wins

Autonomous is the most clear and present example in the dataset.  Autonomous had 3,406 posts which touched on almost everything on this list.  Frequently with dozens and dozens of posts.  There were 201 posts that specifically contained "gaming" for instance.  But it still only made Google top 10 for precisely 1 of 15 searches for gap.  Seventh for "standing desk height".

Uplift took it with much less than that. They were second in both the queries "standing desk cable management" and "standing desk weight capacity". Uplift was directly quoted in the AI Overview for both those queries.

As a desk manufacturer you're definitely the best person to answer those queries, since the correct answer is in your own product specs.

I looked at the RankControl file of results from October (on December 18th), and those are the pages that came in. For cable management the second spot went to the wire management accessories page from Uplift and for the second spot on weight capacity it was an Uplift blog post about desk size selection. The AI Overviews also referred to other Uplift blog posts.

3,171 posts on December 18th on Autonomous. None of the 15 searches got them a top 10. None on Uplift but Google AI Overview mentioned pages from Uplift for 3 of the 15 searches (sit/stand alternating guide page, balance board page and their weight capacity article).

What I'll call owner test. If the question could be more easily answered by your product team than whatever ranks there, it's worth filling. (Cable management in sit-stand frame? No problem. Tech neck? Hah.)

From Google, [people-first content](https://developers.google.com/search/docs/fundamentals/creating-helpful-content) (last modified on October 5, 2026): "Does your content clearly demonstrate first-hand expertise and a depth of knowledge (for example, expertise that comes from having actually used a product or service, or visiting a place)?" Yep, a desk manufacturer's used their frames.

## Step 6: Turn what is left into a short list

So here's what RankControl will give Vari's content team after the five checks.

1. Standing desk cable management, with real photos of Vari's own trays and routing.
2. Standing desk height, laid out as a chart by the user's height.
3. How long to stand at a standing desk, citing published research on sit-stand time.
4. Standing desk weight capacity, with real load ratings pulled per frame.
5. Standing desk wobble, covering why it happens and how frame design cuts it down.
6. Dual monitor setup on a standing desk, since Vari already ranks for dual monitor arms.

So that's 6 pages out of the original 29 gaps. All pass the owner test. All in front of a buyer ready to buy. Lots of these answers in forums so that means if you got a clear specific page there's room for ranking.

Here is where the six stood on December 18. Vari has no article on any of them.

| Page idea | A brand in Google's top 10, October 19 | A brand in Google's top 10, December 18 | A brand cited in the AI Overview, December 18 | ChatGPT cited sources, October 19, then December 18 |
|---|---|---|---|---|
| Cable management | Uplift, second | none | no AI Overview shown | 3, then 0 |
| Height | Autonomous, seventh | none | none | 0, then 0 |
| How long to stand | none | none | Uplift | 0, then 0 |
| Weight capacity | Uplift, second | none | Uplift | 0, then 0 |
| Wobble | none | none | none | 0, then 0 |
| Dual monitor setup | none | none | none | 0, then 0 |

Two interpretations of the December 18 results affect the page layouts:

Two of the first three organic results for height were height calculators (BTOD, Desky), which fits the chart by your height.

The first three organic results for cable management were two listings on eBay and a guide on a shopping site. I would interpret that as the search is for a product (the case that Step 3 is warning about), so you'd be competing with listings if you had a page with Vari's own trays on it.

## The backlink gap, briefly

A backlink is where a site links to you. Here's 61 sites that link to Uplift, Branch, Autonomous, but not Vari. Pulled by RankControl.

Lots of these are coupon sites, link shorteners, directories, scrapers, and the like. It's not worth going after. There's probably ten or so that are actually good. E.g. Dwell, House Digest, AnandTech, Bogleheads forum, Relay FM podcast network. So for this particular backlink gap it's these 10 you want, and 50-ish that are not even worth an email.

I didn't rerun the comparison on December 18, so the 61 and ten are from October 19.

## Where the best gaps come from

Competitors only point out holes that they already see. "Keyword volume finds the gaps competitors already know about." is one of the comments on the r/bigseo thread, June 17, 2026.

They are looking for "where users are struggling. Support tickets, sales call recordings, Reddit threads, forum discussions, and even GSC queries." That's another comment. GSC is Google Search Console, the free Google report for your site display.

On June 18 there was this reply in the r/content_marketing thread that nicely explained the concept: "if people keep asking it and google's answers suck, that's the gap." On December 18 that post has 7 upvotes and 25 comments. Looks identical to the card at rctrl.com (7/25)

So r/bigseo post is now "[removed]". The quoted answers here are still there (June 17 and June 23).

Well, add one more thing to competitors: your support inbox, reviews. Run every question through steps 3 to 5 like you would for any other gap. Content audit template guide from RankControl: checking existing pages before adding new ones.

## What this takes each month

Here's RankControl's rough monthly budget for manual analysis in one market (this isn't timed... it's estimated):

| Task | Hours |
|---|---|
| Pull and clean competitor sitemaps | 1 to 2 |
| Group pages into topics | 3 to 5 |
| Check your own rankings and search volume | 2 to 3 |
| Search each gap and read the results | 3 to 4 |
| Backlink gap review | 1 to 2 |
| Write the short list and briefs | 1 to 2 |
| Total for the first run | 11 to 18 |

And then figure two or three hours a month for after that first time to keep up with whatever other competitors put out.

## Doing it by hand or with help

You can run every one of these steps by hand. RankControl's AI visibility tracker [tracks citations across 7 AI engines](https://rctrl.com/ai-visibility): ChatGPT, Perplexity, Gemini, Google AI Mode, DeepSeek, Google AI Overviews and Bing AI Summary, with Claude and Grok on your own API keys. It re-checks 100 tracked questions every week.

On the page, as of December 18, competitor monitoring covers up to 10 competitors, with the queries they win and the questions where nobody owns the answer yet. Citation Sources lists who the engines cite for your questions: you, your competitors, community sites such as Reddit and YouTube, or editorial sites.

That is Step 5, repeated every week instead of once. The home page also lists a Competitor Recon feature described as "Track competitor citations across all AI models. Find the gaps."

RankControl's content engine writes the articles. Its page says it plans from live search data, your brand profile and the pages already on your site, and that you can hold every article for review before it publishes.

The cons are on the same pages. RankControl has two plans, Strike at $200 a month and Command at $400 a month, and the first 7 days are free but need a card. Tracking stops at 100 questions and 10 competitors, checked weekly. Claude and Grok count only on your own API keys.

I've been reading the pages. It's not a sitemap count. It's not a topic sort (like 1 and 2 are). It's about AI citations. It's about what your competitors are saying. It's not about the owner test which is still an opinion of your own product.

## Limits of the check

- Sitemaps list URLs, not publication dates, so "new" means not in the October list and "gone" means not in the December list.
- The 45 topics and their slug patterns are RankControl's hand list. Slug matching misses topics covered inside pages with unrelated URLs, and I reused the patterns unchanged.
- RankControl's write-up names what was cut (the two topics a product page covers and the health topics) but does not count how many gaps each check removed, and it searched 15 of the 29 on Google. I cannot recompute 29 to about six from the published text.
- Each Google read is one DataForSEO read (US, English), and the lists changed between two reads a minute apart, so positions are soft. December's results also came with Google redirect links, so I identified sites by the site names Google shows.
- Search volumes are DataForSEO's monthly figures from Google Ads data, which are estimates.
- Labs ranks for Vari are database snapshots from November 21 and 22, not live reads.
- ChatGPT answers come from one scrape per question and can differ from run to run. I re-asked 9 of the 15 questions.
- I did not re-run the backlink comparison, the 1,000 ranked searches or the two-thirds sort of Vari's articles.
- The Reddit replies came through a data service that returns a subset of a thread, and the r/bigseo post is removed, so its vote count is not shown.
