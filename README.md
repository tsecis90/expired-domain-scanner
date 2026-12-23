# Expired Domain Scanner: What a Good One Checks, What Karma.Domains Costs, and When to Use Something Else

Buying an expired domain is one of the few purchases in SEO where you pay first and see the product after. The listing shows a name, a price, maybe a DR number. What it doesn't show is the ten years of content that lived there before — and that history decides whether the backlinks are worth anything or whether you just bought a domain Google remembers as a casino doorway page.

An expired domain scanner exists to read that history for you before the auction ends. This article walks through what a scanner actually needs to check, how Karma.Domains handles the job, what every plan costs right now, and which situations call for a different tool entirely. If you already know you want it, here's the full plan and pricing page:

👉 [Karma.Domains plans and current prices](https://karma.domains/?atp=RteEX5)

## Why the history check is the whole game

First, a quick map of how a domain reaches the market, because the scanner's job changes depending on where the domain sits in its lifecycle:

- **Expired** — registration lapsed, but the owner can still renew. Sometimes you can deal with the owner or a broker directly.
- **Redemption** — the owner can still recover it by paying a redemption fee.
- **Pending delete** — no renewal possible anymore; the registry will release it, typically within about five days.
- **Auction / backorder** — registrars and marketplaces like GoDaddy Auctions, DropCatch, SnapNames, Sedo, and Dynadot sell expiring names to the highest bidder before they drop.
- **Dropped** — fully released, registerable at normal price.

The auctions are where the money and the danger both live. Karma.Domains' own database is a good illustration: of the domains it classifies by content category, around 7.6% are gambling and betting and another 5.7% are adult content, while about a fifth have no content at all. Roughly one in eight domains on the market carried a topic most buyers would never touch. None of that shows up in the DR figure on the auction listing.

A DR 51 domain with nearly 1,900 referring domains sounds like a bargain until you open the Wayback Machine and see it became a gambling site recently. The backlink profile is real; the trust behind it is gone. This is precisely the failure mode a scanner is supposed to catch.

## What a serious scanner actually checks

If you evaluate any tool — Karma or otherwise — this is the checklist that separates a scanner from a domain list with extra columns:

1. **Archive history reading, not just archive dates.** Knowing a domain existed since 2005 is worthless without knowing *what* it was. The scanner should walk the Wayback Machine snapshots and flag content changes, language switches, topic pivots, parking pages, and stretches of 3xx redirects or 4xx/5xx errors.
2. **Toxic topic detection.** Pharma, casino, adult, piracy, hacked-redirect pages — flagged across all available snapshots, not just the latest one.
3. **Backlink metrics from more than one provider.** Ahrefs, Majestic, Moz, Semrush, and SimilarWeb measure different things; a domain that looks strong in one and weak in two others is telling you something.
4. **Google index status.** A domain that isn't in Google's index anymore has often been penalized or deindexed — a major red flag that costs nothing to check but ruins many purchases when skipped.
5. **Ownership and infrastructure footprints.** Which CMS, registrar, and hosting the previous owners used. Repeated "make money fast" footprints across ownership changes is a PBN pattern you want to see before you bid, not after.

## What Karma.Domains does

Karma.Domains aggregates expired, dropped, backorder, and auction domains from dozens of auction platforms — Dynadot, DropCatch-style feeds, and others — into one searchable database. As of the stats shown on its homepage in late December 2026, that's roughly 21.8 million domains, with over 739,000 added in the previous 24 hours across about 1,400 TLDs. .com makes up just over half the inventory. The average listed domain is around seven years old; the oldest in the database is 31.

The core mechanism is the **Karma Score**, a 0–100 rating derived from the domain's Wayback Machine content. A long, steady, coherent history scores high; stretches of spam, redirect chains, server errors, ownership turnover, and registrar placeholders drag the number down. Instead of scrolling through raw archive snapshots, you get a structured timeline: how content, keywords, language, and meta tags changed between periods, which technologies and footprints previous owners left, and where the toxic-content flags sit in the timeline.

Filtering is where the tool earns its subscription for heavy users. There are 90+ filters spanning those five SEO data providers, Wayback content, Google SERP signals (index status, indexed titles and descriptions, keyword mentions), Keywords Everywhere traffic estimates, auction parameters like bid count and price, and domain basics like length, age, and TLD. A plain-language AI query fills the filter fields for you, which removes most of the learning curve of the filter panel.

Practical workflow features worth knowing about:

- **Saved filters with delivery** — RSS feed for any filter, or a daily email digest of new matches. A reminder goes out before an auction you're tracking closes.
- **Report extras** — private notes and up to 10 tags per domain, printable PDF reports, and shareable report links valid 60 days (handy if you're vetting domains for a client).
- **Chrome extension** — runs the checks while you browse an auction site.
- **API and automation** — a REST API (60 requests per minute, OpenAPI schema) and, on Pro, an MCP server with 42 tools so Claude, Cursor, or ChatGPT can search, shortlist, and pull reports inside a chat. Batch tasks run up to 50 domains per task; webhooks can push filter matches into Zapier, Make, or n8n.

One thing to be clear about up front: **Karma.Domains doesn't sell domains.** Every report links to wherever the domain is listed — the auction house or registrar — and you bid and pay there. The tool's job is finding and vetting, not transacting.

## Honest limitations

No tool review is worth much without the downsides, so here they are:

- **Auction-heavy inventory.** Of the 21.8 million domains in the database, the vast majority sit in auctions; the dedicated expired-domains pool is around 95,000. If you're hunting fresh drops rather than auctions, other tools dig deeper.
- **History requirements.** Expired (non-auction) domains generally need at least two years of Wayback Machine history and a clean blacklist status to get full analysis, and auction coverage is prioritized by price and bidding activity. Obscure domains with thin archives won't get the same depth of report.
- **Credit packs hide the names.** On one-off credit packs, domain names and report data stay hidden until you spend a credit. If you want to browse names freely before deciding, a subscription fits better.
- **Inconsistent marketing numbers.** The homepage's own counts of lists and platforms don't always agree with each other from section to section or month to month. The database numbers move daily by design; treat any specific figure as a snapshot, not a promise.
- **Small operation.** Support is by email, typically with replies within a day, and there's not much independent feedback yet compared with tools that have been around for a decade. Unofficial automation can get an account frozen under the terms.

## Plans and prices

All plans below are as listed on the official pricing page (checked November–December 2026); verify on the page itself since prices do change. Credits unlock individual domain reports and never expire, which matters more than it sounds — occasional buyers aren't punished for going quiet for three months.

| Plan | Price | Billing | What you get |
| --- | --- | --- | --- |
| 99 credits | $14.99 | one-off | Reports one domain at a time; credits never expire; no API/MCP |
| 200 credits | $19.99 | one-off | Same as above, more credits |
| 400 credits | $27.99 | one-off | Up to 400 reports or 100 custom tasks; credits never expire |
| Unlimited | $27.99 | per 30 days | All reports unlocked, 400 credits for your own lists; no API/MCP/print/share |
| Unlimited yearly | $279.90 | per year (~$23.32/mo) | All reports unlocked for a year, 4,800 credits |
| Pro | $57.99 | per month | Everything unlocked, 800 credits, Public API, MCP server, print, share, notes |
| Pro yearly | $579.90 | per year (~$48.32/mo) | Pro for a year, 9,600 credits |

Signup includes 5 free credits with no credit card required, and browsing the domain list itself needs no account.

Which one fits:

- **You check a handful of domains now and then** → the 99- or 200-credit pack. No subscription, no expiry, and cheaper than a single month of most competitors.
- **You hunt auctions weekly** → Unlimited monthly. Full access at less than half the Pro price.
- **You build automated workflows, run an agency, or want Claude/Cursor searching for you** → Pro. The API, MCP server, webhooks, and sharing all live here.

👉 [Pick a plan and start on Karma.Domains](https://karma.domains/?atp=RteEX5)

## A working scanner workflow

If you're new to this, here's the sequence that avoids the classic mistakes:

1. **Define the filter before you look at names.** Topic keywords, language, minimum archive age, minimum Karma Score, maximum price, TLD. Save it.
2. **Let the alert bring candidates to you.** Daily email or RSS. Hunting manually through 21 million rows is a losing game; the filter does the watching.
3. **Open the report on every shortlisted name.** Read the timeline, not just the score. A score of 60 with one bad month in 2019 is a different purchase than a score of 60 with three spam eras.
4. **Cross-check the redirect and error history.** Long stretches of 30x redirects often mean the domain was sold into a redirect network — the single most common hidden liability.
5. **Bid on the source platform.** Set the auction reminder so you don't lose a lot you vetted for an hour because the close time passed while you were working.

## When a different tool is the better call

Fairness matters here, because Karma.Domains is not the right answer for everyone.

**Hunter.domains** takes the opposite approach: it scans about 2.8 million expiring and auction domains daily, but a human reads the Wayback history of the ones with enough authority and publishes only a small hand-vetted list (in the mid-December 2026 snapshot, 2.8 million scanned produced 26 published domains). Pro costs $5.99/month. If you want someone else to do the reading and only see pre-vetted names, this is less work and less money. The trade-off is volume and control — you see their shortlist, not the whole market.

**ExpiredAtlas** is free and requires no signup. It mirrors official registry drop lists — strong on .uk/.co.uk — and is genuinely useful for finding short, brandable dropped names. But it offers no Wayback spam analysis and no real SEO vetting, so it's a naming tool, not a due-diligence tool.

**expired-domains.com** gives free daily browsing of 100,000+ expiring, pre-release, and dropped domains from GoDaddy, NameJet, and SnapNames feeds, with WHOIS history on hundreds of millions of names and CSV export. Good for list-driven hunting; it doesn't do automated archive-content analysis.

**ExpiredZone** (by ABTdomain) is a free macro dashboard covering 12.4 million domains across 569 gTLDs — useful for seeing expiration trends and registrar distribution, less useful for vetting a specific candidate.

The older standbys — **SpamZilla** and **ExpiredDomains.net** — are the tools most experienced buyers cut their teeth on; both remain valid, with SpamZilla as the closest historical comparison to Karma's history-scoring approach.

The honest summary: if you need a *deep, repeatable history scanner* across a large auction market with automation, Karma.Domains is built for exactly that and prices aggressively (a $14.99 credit pack undercuts nearly everything). If you want a curated daily shortlist or just a free drop list, one of the tools above serves you better — and knowing that is part of buying the right thing.

## Quick answers

**Is it free?** You can browse the list without an account, and signup gives 5 bonus credits with no card. Full reports and automation need credits or a plan.

**Do credits expire?** No. Credit packs never expire; yearly plans include credit bundles valid for one year.

**Do I buy the domain from Karma.Domains?** No. You bid and pay on the auction platform or registrar where the domain is listed; the report links you there.

**Can AI assistants use it?** Yes, on Pro — an MCP server connects Claude, Claude.ai, Cursor, and ChatGPT (OAuth sign-in for Claude.ai and ChatGPT was added in September 2026), alongside the REST API on the same key.

**What if I find a domain that shows as expired but WHOIS looks active?** Common and usually not an error — many registrars auto-renew expiring domains for a year, which updates WHOIS while the owner has actually walked away. Multi-source signals like nameserver changes and DNS monitoring tell the real story; a good scanner relies on those, not the WHOIS expiry date alone.

**Bottom line.** The expensive mistake in this market isn't paying $27.99 for a month of the wrong tool — it's paying $500 at auction for a domain whose last owner ran a pharma site. Whatever you use, read the history before you bid. If the history reading is the part you want automated, [👉 Karma.Domains](https://karma.domains/?atp=RteEX5) is the tool built around it, and a never-expiring credit pack is a low-risk way to find out whether it fits how you buy.
