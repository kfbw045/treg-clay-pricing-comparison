# treg vs clay: which is cheaper per usable record, who should stay on Clay, and where the 50,000-row limit bites (full plan and pricing table)

treg has no plan to choose. You prepay a team balance, each catalog call bills at the provider's own rate with 0% markup written into the terms, and a new verified account starts with $1.00 of credit and no card. Clay is the opposite shape of product: a spreadsheet-style GTM platform billed on two meters, Actions and Data Credits, at $185/month for Launch and $495/month for Growth on monthly billing, with every table capped at 50,000 rows.

Per-call price is the easy part to compare and the least useful. The number that decides a purchase is cost per accepted, contact-ready record, once you add the research model, the setup hours and the credits you already paid for but haven't used. That's what this article prices out, along with the limits that only appear in the docs and the cases where staying on Clay is the correct answer.

> **Short version:** enrichment driven from Claude Code, Codex, Cursor or your own script, with nobody needing to eyeball a grid, makes treg the cheaper starting point. A team that builds and repairs workflows in a table should keep Clay.
> 👉 [Open a treg account and spend the $1 credit on one real lookup](https://go.treg.to/frvps)

## What each product actually is

treg is a routing layer for tools. One API key and one balance reach a catalog of paid APIs, and the provider's answer comes back unchanged. Connection options are a remote MCP server (OAuth or a token header) for Claude, ChatGPT, Claude Code, Codex and Cursor, an HTTP API that passes method, path, query and body straight through, a CLI, and an agent skill. There are no SDKs, by design. The code is on GitHub under Apache 2.0 with added terms: self-hosting for your own team is allowed, reselling it as a hosted service needs permission.

Clay is a workspace. You add sources to a table, run enrichments column by column, and watch rows fill in. Waterfall enrichment retries provider after provider until one hits. Claygent and Sculptor run research across many rows without code. CRM and warehouse sync, an email sequencer and ad audiences sit in the same product, and every plan has unlimited seats.

The catalog size on treg's side has moved around in November 2026: 4,114 endpoints across 115 platforms and 126 providers as of 10 November, 4,200+ tools across 141 providers on one version of its comparison page, 4,300+ tools across 140+ providers on another. Read it as roughly 4,100 to 4,300 tools from 115 to 141 providers, and check the live number before you plan around a specific vendor.

## Full plan and pricing table

| Plan | What's included | Price | Billing |
| --- | --- | --- | --- |
| **treg** — [ start with the $1 credit, no card](https://go.treg.to/frvps) | Per-call access to ~4,100–4,300 tools; 0% markup in the terms; your own keys never metered; team spend caps | Provider's own rate per call; $1.00 credit once per verified account | Prepaid balance, no subscription, no seats |
| **Clay Free** | 500 Actions + 100 Data Credits/month; 200 rows per table; waterfalls and Claygent included | $0 | Monthly |
| **Clay Launch** | 15,000 Actions + 2,500 Data Credits/month | $185/month billed monthly, $167/month on annual billing | Monthly or annual |
| **Clay Growth** | 40,000 Actions + 6,000 Data Credits/month; CRM integrations, web intent, ads | $495/month billed monthly, $446/month on annual billing | Monthly or annual |
| **Clay Enterprise** | Custom volume, SSO, per-workbook spend limits | Custom | Annual contract |

Two readings of Clay's pricing are floating around and both are real. Clay's own pricing announcement lists Launch from $185/month and Growth from $495/month. The plan cards on its pricing page also show $167 and $446, which are the monthly equivalents when you pay for a year up front. Numbers above were checked in November 2026. The $149/month figure that circulated on comparison pages is out of date.

Clay's meters: Actions run under $0.01 each and cover platform work, while Data Credits start at $0.05 each and cover marketplace data. Free plan limits are 500 Actions, 100 Data Credits and 200 rows per table.

## The real cost per accepted record

A published cost model from October 2026 runs the same job through both routes: 500 company domains in, 250 candidate contacts, 220 addresses found, 200 records passing review. Same batch, same acceptance rules, same labour rate of $60/hour.

| Monthly batch cost | Clay (Growth) | treg route |
| --- | --- | --- |
| Subscription allocation | $495.00 | $0.00 |
| Search, enrichment and contacts | Covered by assumed credits | $12.50 |
| Retrieval and research model | Covered by assumed credits | $50.00 |
| Controlling agent model | $30.00 | $30.00 |
| External storage and execution | $10.00 | $10.00 |
| Operations, 4 hours at $60 | $240.00 | $240.00 |
| Setup, 12 hours at $60 spread over six batches | $120.00 | $120.00 |
| **Total** | **$895.00** | **$462.50** |
| **Per accepted, contact-ready record** | **$4.48** | **$2.31** |

The $50 research line is the part most comparisons skip. treg has no Claygent equivalent, so any research that isn't a provider API call is work your own model does and you pay for. Strip that out and the treg route looks cheaper than it is.

The reversal matters more than the headline. If your team already pays for Clay and has idle credits, the incremental subscription cost disappears and the Clay column drops to $400, or $2.00 per record, which beats the treg route. The original author's line is blunt: provider prices alone are a poor purchasing guide. Labour moves the answer too. Holding Clay at $895, the treg route only loses its advantage past roughly 11.2 operating hours a month at $60/hour.

👉 [Price your own batch against a prepaid balance instead of a plan](https://go.treg.to/frvps)

## Limits that don't appear on the pricing card

**Clay charges an Action for your own API key.** Bringing a key removes the Data Credit cost for that data. The platform work still counts as an Action, so "bring your own key" reduces one meter, not both. On treg, a call on your team's own key, tool or connected account is never metered at all. The single exception is X calls routed through treg's own X app, which X bills per use; bring your own X developer app and it's unmetered again.

**Clay's top-ups carry a premium.** Extra credits on Launch and Growth cost 30% more than the base rate, down from 50% but still a real number when you run hot mid-month.

**Every Clay table stops at 50,000 rows**, on every plan. Audiences, available on current Launch, Growth and Enterprise plans, is built to hold much larger datasets than a single table. Legacy accounts can stay on credit-only billing.

**Clay's interfaces tier by plan.** MCP for ChatGPT, Claude and Codex starts at Launch, with admins publishing Functions. HTTP API calls and webhooks from inside a table need Growth. Clay's own API is Enterprise only. Call-level cost auditing isn't published as a user-facing feature, and spend controls are per-rep credit limits on MCP plus per-workbook limits on Enterprise.

**treg gives up the grid.** There's no visual table showing the whole workflow, so someone has to be comfortable in an AI client or a short script, and output needs a human check. A Google Sheets add-on fills cells from the catalog and shows the run's cost before it executes, which covers simple cases but isn't a workflow builder.

**Free misses aren't universal on either side.** Clay doesn't charge when an enrichment finds nothing. On treg, per-success tools bill $0.00 on a miss, while per-call tools bill every call whatever comes back. Each tool's rate, its source and the date it was checked are shown before the call, which is the practical defence: you can see what a call costs before your agent makes it.

Spend controls on treg are a team daily cap, a per-call cost ceiling, per-member daily call caps and advisory daily budgets per tagged customer. There are no per-key hourly or lifetime caps, and every charge lands in a balance ledger with an audit log of calls and their cost.

👉 [See each tool's rate and checked date before your agent calls it](https://go.treg.to/frvps)

## How to read the 100-lead benchmark

treg ran the same 100 leads, each a name plus a company domain, through five email-finding tools in October 2026 and checked every result against the address the company publishes. It found 92 correct work emails at $0.58 per 100 correct results. Clay returned 84 at $3.77. Hunter came closest on precision at 93% and $2.63, and treg's own precision was 94%.

Three caveats before anyone switches on those numbers. This is the vendor testing its own product, and nobody independent has reproduced it. treg itself notes that a gap of a few rows is a tie, so 92 against 84 is closer to noise than to a verdict. And a 100-lead sample of one list shape says little about yours. Run ten of your own leads through both before you move a budget.

## Where each one wins

treg fits when the agent does the work: lookups and research called from Claude Code, Codex or Cursor, no plan and no seats to administer, provider-rate billing with 0% markup, and a catalog that reaches past people data into SEO, SERP, backlinks, social, ad libraries and generation models. Teams that want a daily spend cap and a per-call ceiling before letting an unattended agent loose get both.

Clay fits when people do the work in a grid: non-technical colleagues building, inspecting and correcting a flow, waterfall retries with nothing charged on a full miss, Claygent and Sculptor researching custom fields across rows, and CRM, warehouse, sequencer and ad audiences in one place with unlimited seats.

The verified weak spots are symmetrical. Clay makes you watch two balances, caps tables at 50,000 rows, and still spends an Action on your own key. treg has no research agent, no visual review surface, no SDKs, and no contact database of its own. It routes.

## Decision rules

- **Agent-driven enrichment, already working in an AI client** → treg. The $1 credit covers a genuine test.
- **Non-technical ops team building the workflow** → Clay, and don't apologise for it.
- **Already paying for Clay with unused credits** → stay. The model above puts you at $2.00 per record, below the treg route.
- **Working a list beyond 50,000 rows in one table** → Clay's Audiences, or treg with your own storage. Not a plain Clay table.
- **Need search, social, ad-library or generation data next to people data** → treg's catalog covers that on one key.
- **Both** → keep Clay as the review surface and let the agent fetch through treg. Just make sure one account record and one qualification policy stay the single authority, or you'll reconcile two versions of the same prospect.

## FAQ

**Can treg replace Clay entirely?**
For an agent-run lookup pipeline, largely yes, on condition that you already own the database, the review screen and the correction process. treg supplies provider access. It doesn't store contacts, doesn't give you a grid, and won't research a custom field for you.

**Can I run both without double-paying?**
Yes, and it's a common split. The waste comes from paying twice for the same lookup, so route each data type through exactly one system and keep the qualification policy in one place.

**What does Clay actually cost?**
Launch is $185/month billed monthly or $167/month billed annually. Growth is $495/month or $446/month annually. Add the 30% top-up premium if you expect to overrun, and remember two meters means two balances to watch. Confirm on Clay's page before you budget; the figures here were checked in November 2026.

**Does treg have a free tier?**
Not a recurring one. A new verified account gets $1.00 of credit once, with no card required. After that you top up a prepaid balance, and the cheapest email-finder call starts at $0.0005. A six-miss, 20-deliverable email run in September 2026 cost $0.58 in total, or $0.029 per usable result.

**Is the 0% markup real?**
It's written into treg's terms, with no top-up fee, and calls on your own keys and connected accounts are never metered. The exception is X through treg's own X app, where X bills the app owner per use.

## Before you order

Two numbers decide this purchase, and neither is on a pricing card. First, how much of your monthly enrichment cost is model and labour rather than data. treg removes the subscription and the markup, not the model bill. Second, whether you already have paid-for capacity sitting idle, because that flips the arithmetic in Clay's favour at $2.00 per record.

If both answers point to a new purchase and your work runs through an agent, start with the free credit and one real lookup rather than a plan.

👉 [Run your first ten leads through treg on the $1 credit](https://go.treg.to/frvps)
