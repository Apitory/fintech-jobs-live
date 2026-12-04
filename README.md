# Fintech Jobs — Live Pack

Every **open role** at **64 fintech and crypto companies**, pulled **live, at run time**, straight from the companies' own ATS boards (Greenhouse, Ashby, Lever, SmartRecruiters, Workable) through their official public APIs:

- **Live at runtime.** Every record is fetched from the company's own board seconds before it lands in your dataset. No pre-built index, no scraped snapshots, no postings that closed last week.
- **A curated fintech pack, not a generic board list.** The default input ships with **64 boards, each one verified live at build time — 6,406 open jobs**. Every slug was probed against the live ATS API and identity-checked; boards with no live postings and name collisions were dropped.
- **Full description text** on Greenhouse, Ashby and Lever records — no second pass, no per-job detail calls.
- **One normalized schema** across every board: title, company, location, department, team, employment type, posted date, apply URL, description text.

Built to power fintech job boards and crypto career newsletters, and for talent-intelligence tools, market mappers and recruiting-tool builders who need to know who is hiring in fintech — today, not last quarter.

## Pricing (pay per event)

| Event | Price | When it is charged |
|---|---|---|
| Actor start | $0.00005 per GB of memory | Once, when the run starts |
| **Job Result** | **$0.003 / job** | For every job record in the dataset |

No subscriptions, no monthly minimums. The run summary is stored in the key-value store, never in the dataset — you are never charged for a non-job record.

## Quickstart

Run it with the default input and you get up to 500 current fintech openings sampled across the 64-board pack. To pull specific companies, set `companies` to their boards — the `companyId` is the slug in the company's careers URL (`boards.greenhouse.io/<slug>`, `jobs.ashbyhq.com/<slug>`, `jobs.lever.co/<slug>`):

```json
{
  "companies": [
    { "ats": "greenhouse", "companyId": "stripe" },
    { "ats": "ashby", "companyId": "plaid" },
    { "ats": "lever", "companyId": "moonpay" }
  ],
  "maxResults": 2000
}
```

Want only compliance roles across the whole pack? Add `"keywordFilter": "compliance"`. Want roles in a region? Set the location filter to e.g. `New York` or `Remote` — or leave it empty to pull every open role from the pack.

**Run it on a schedule:** schedule a daily run and diff each day's dataset against yesterday's to surface new and closed fintech roles — that diff is the product for a fintech job board or newsletter.

## The preloaded fintech pack

64 boards, verified one by one against the live ATS APIs at build time (2026-11-30): **38 Greenhouse boards, 19 Ashby boards, 4 Lever boards, 2 SmartRecruiters boards, 1 Workable board — 6,406 open jobs**. The pack is ordered by open-job count ascending, so a capped run samples broadly across many companies before it reaches the mega-boards (Stripe 770, Airwallex 503, Wise 415, OKX 387, Brex 262, Coinbase 257). A taste:

- **Crypto exchanges & brokers:** Coinbase, Binance, OKX, Bybit, Gemini, Bitpanda, Luno, BitGo, moomoo, Swissquote
- **Crypto infrastructure & custody:** Ripple, Circle, Consensys (MetaMask), Alchemy, Fireblocks, Ledger, Paxos, Anchorage, FalconX, Amber Group
- **Payments:** Stripe, Adyen, Checkout.com, Mollie, Ebury, Wise, Payoneer, TransferGo, Paystand
- **Neobanks & consumer fintech:** Monzo, N26, SoFi, Chime, Nubank, Current, Dave, Public, Robinhood, Block, Affirm, Sezzle, Zip, Tamara, Upstart
- **Fintech infrastructure & BaaS:** Plaid, Unit, Column, Treasury Prime, Lithic, Alloy, Persona, Modern Treasury, Sardine, Finix, Highnote, Brex, Ramp, Mercury, Airwallex, DriveWealth, Alpaca

Two honest notes on composition: the pack covers fintech and crypto companies that hire through the five public ATSs — big names that run Workday or in-house systems (Revolut, Kraken, PayPal, Fiserv and others) returned no live board on any of the five ATSs and are not in the pack; the README says so plainly rather than implying full-market coverage. And two name collisions were probed and dropped at build time: the Greenhouse board `wise` belongs to Wise Worksite Field Sales, not the payments company Wise (whose real board is the SmartRecruiters one in the pack), and `galaxy` is Galaxy Integrated Technologies, not Galaxy Digital — neither is in the pack. One board needs a footnote: the Greenhouse board `consensys` reports its company name as MetaMask — that is Consensys's own board (MetaMask is its product), and it is kept.

Boards change ATS and slugs go stale; the pack is re-verified at every version build, and any board that fails is reported in the run summary rather than silently dropped.

## Inputs

| Input | Type | Default | Notes |
|---|---|---|---|
| `companies` | array of `{ats, companyId}` | the 64-board fintech pack | `ats` ∈ greenhouse / ashby / lever / smartrecruiters / workable; `companyId` is the board slug. |
| `keywordFilter` | string | *(none)* | Keep only jobs whose title, department or team contains the text. Fintech-role presets: `compliance`, `engineer`, `product manager`, `data scientist`, `sales`, `operations`, `crypto`, `risk`. |
| `locationFilter` | string | *(none)* | Keep only jobs whose location contains the text. Leave empty to pull every open role, or set a region such as `New York` or `Remote`. |
| `maxResults` | integer | 500 | Cap on job records across all companies. Boards are pulled in list order. |

## Output — one record per job

| Field | Description |
|---|---|
| `jobTitle` | Job title. |
| `company` | Company display name, when the source provides it (Greenhouse, SmartRecruiters, Workable). Null for Ashby and Lever boards — use `companyId` there. |
| `companyId` | The board slug, as given in the input. |
| `ats` | Source ATS: `greenhouse`, `ashby`, `lever`, `smartrecruiters` or `workable` in the default pack. |
| `jobId` | The job's ID on the ATS, as a string. |
| `url` / `applyUrl` | The posting URL on the company's board. |
| `location` / `city` / `region` / `country` | Location as the board states it; Ashby boards also carry structured city/region/country. |
| `remote` / `workplace` | Remote flag and workplace type (Remote / Hybrid / On-site) when the source declares them. |
| `department` / `team` | Department and team, when the source provides them. |
| `employmentType` | Employment type as the source states it (e.g. `FullTime`, `Full-Time / Permanent`). |
| `postedAt` | Posted / first-published timestamp from the ATS. |
| `descriptionText` | The full job description as plain text (Greenhouse, Ashby, Lever). Null for Workable list feeds, which carry no description text. |
| `fetchedAt` | When this record was pulled live from the board. |

A per-company run summary (boards pulled, jobs found/kept, any board errors) is saved to the key-value store under `OUTPUT`.

### Sample record (real output)

From a live run of this Actor (Stripe board, pulled 2026-11-30; description shown truncated for display — the dataset record carries the full 4,573 characters):

```json
{
  "ats": "greenhouse",
  "companyId": "stripe",
  "company": "Stripe",
  "jobId": "8172510",
  "jobTitle": "Abuse Investigator",
  "url": "https://stripe.com/jobs/search?gh_jid=8172510",
  "applyUrl": "https://stripe.com/jobs/search?gh_jid=8172510",
  "location": "Seattle, San Francisco, New York City",
  "city": null,
  "region": null,
  "country": null,
  "remote": null,
  "workplace": null,
  "department": "8611 Security Analytics",
  "team": null,
  "employmentType": null,
  "experienceLevel": null,
  "postedAt": "2026-09-09T10:50:29-04:00",
  "language": "en",
  "descriptionText": "Who we are About Stripe Stripe is a financial infrastructure platform for businesses. Millions of companies - from the world’s largest enterprises to the most ambitious startups - use Stripe to accept payments, grow their revenue, and accelerate new business opportunities. Our mission is to increase the GDP of the internet, and we have a staggering amount of work ahead. That means you have an unprecedented opportunity to put the global economy within everyone's reach while doing the most important work of your career. About the team Abuse Operations is the front-line incident response and reme …[full text in the dataset — every record carries the complete description]",
  "fetchedAt": "2026-11-30T08:34:31.390Z"
}
```

## Use cases

- **Power a fintech job board or newsletter** — schedule daily runs over the pack and diff against yesterday to surface new and closed fintech roles.
- **Talent intelligence / market mapping** — track which fintech and crypto companies are hiring, in which functions, as it happens.
- **Lead generation for recruiting tools** — fintech companies hiring at pace are companies buying recruiting, HR and compliance tooling; a hiring spike is a buying signal.
- **Fintech hiring research** — aggregate live postings with full text for role, skill and hiring-trend analysis across the fintech sector.

## Limitations (stated plainly)

- **ATS-covered fintech, not the whole market.** The pack covers fintech and crypto companies on the five supported ATSs. Companies on Workday or in-house systems (Revolut, Kraken, PayPal, Fiserv and others) are not in the pack — do not expect their roles from this Actor.
- **Curated, not exhaustive.** The pack is 64 hand-verified fintech boards, not every fintech employer on Earth. Add your own boards via `companies` — any board on the five supported ATSs works.
- **Cap behaviour.** With the full pack, a run stops at `maxResults` (default 500) partway down the list. Trim the list or raise the cap to exhaust specific boards.
- **Ashby and Lever carry no company display name.** Their public feeds do not include one, so `company` is `null` on Ashby and Lever records; `companyId` identifies the board.
- **Workable records have no description text** — the Workable list feed does not carry it.
- **Board slugs change.** A company that renames its board or leaves its ATS returns an error entry in the run summary; the rest of the run is unaffected.
- **Mixed-vertical boards.** A few pack members hire across verticals — Paradigm is a crypto venture firm (its own hiring, not portfolio companies), and Consensys's board reports as MetaMask. The pack keeps them because their crypto hiring is real and current; filter by keyword if you need a single vertical.
- **Public data only.** Everything comes from the public ATS APIs — the same data each company's own careers page shows.

## Support

Questions, a board you want added to the pack, or a field that came back empty? Contact: **support@apitory.com** — issues are answered publicly in the Actor's Issues tab whenever possible.

---

*If this Actor helped you find fintech roles or power your board, please leave a short review — it helps other fintech job hunters discover it.*

---

## More from Apitory

Same family, different cut:

- [Career Site Jobs — Live ATS API](https://github.com/Apitory/career-site-jobs-live) — run it on Apify: https://apify.com/apitory/career-site-jobs-live
- [Greenhouse Jobs — Live API](https://github.com/Apitory/greenhouse-jobs-live-api) — run it on Apify: https://apify.com/apitory/greenhouse-jobs-live-api
- [Ashby Jobs — Live API](https://github.com/Apitory/ashby-jobs-live-api) — run it on Apify: https://apify.com/apitory/ashby-jobs-live-api
- [AI Startup Jobs — Live Pack](https://github.com/Apitory/ai-startup-jobs-live) — run it on Apify: https://apify.com/apitory/ai-startup-jobs-live
- [Remote Tech Jobs — Live Pack](https://github.com/Apitory/remote-tech-jobs-live) — run it on Apify: https://apify.com/apitory/remote-tech-jobs-live
- [LinkedIn Jobs — Live API (No Silent Empty Results)](https://github.com/Apitory/linkedin-jobs-live-api) — run it on Apify: https://apify.com/apitory/linkedin-jobs-live-api
- [Healthcare Jobs — Live Pack](https://github.com/Apitory/healthcare-jobs-live) — run it on Apify: https://apify.com/apitory/healthcare-jobs-live

- [Climate Jobs — Live Pack](https://github.com/Apitory/climate-jobs-live) — run it on Apify: https://apify.com/apitory/climate-jobs-live

Full catalogue: https://apitory.com · All Actors: https://apify.com/apitory · All projects: https://github.com/Apitory
