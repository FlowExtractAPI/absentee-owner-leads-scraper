**[Absentee Owner Leads](https://apify.com/dz_omar/absentee-owner-leads-scraper?fpr=smcx63)** finds **absentee-owner properties** in any US state, county, city or ZIP code — properties whose **owner lives somewhere else or in another state** — with **owner names and type, the owner's mailing address, their whole portfolio, equity, open loans, last sale and tax**. Narrow the list by high equity, vacancy, years owned or portfolio size.

Perfect for **real estate investors**, **wholesalers**, **direct-mail marketers** and **property managers** who target landlords and owners who no longer live in the property.

## What does Absentee Owner Leads do?

- **Absentee owner filter** — owners whose mailing address is not the property, by default; switch to **out-of-state owners** for owners who live in another state.
- **The owner** — names and type (person, company, trust, government), mailing address and state, years owned.
- **The portfolio** — how many properties the owner holds and their total value; set a minimum to reach landlords and small funds.
- **Equity and loans** — estimated value and equity, open loans with balance, rate and lender.
- **Combine with other signals** — high equity, vacant homes, no mortgage, long ownership, property type, value range.
- **Only new leads** — schedule it and get just the properties that are new or changed.

### What data can you extract from Propwire?

| Category | Fields |
|---|---|
| Owner | owner names and type, mailing address and state, absentee and out-of-state flags, years owned |
| Portfolio | properties owned, portfolio value and equity |
| Property | address, parcel number, coordinates, property type, bedrooms, size, year built |
| Value & loans | estimated value and equity, open loans, total balance, combined loan-to-value, first loan details |
| Sale & tax | last sale date and price, tax billed, assessed and market value |

Each result has three parts: `search` and `details` are Propwire's own objects, exactly as returned (original keys and nesting, nothing dropped, renamed or corrected), and `_meta` is what this Actor adds — typed, flat fields read from them (owner, mailing address, portfolio, loans, tax, listing agent…), data-quality notes, and the source and time. Fields a property does not have are `null`, never invented.

### Why use Absentee Owner Leads on Apify?

Running it on Apify gives you **API access**, **scheduling**, **monitoring**, **integrations** (Make, Zapier, n8n, Google Sheets, webhooks) and **proxy rotation** without managing any infrastructure. A 100-result run costs about **$0.13** on the FREE plan.

## How to scrape Propwire

1. Open Absentee Owner Leads in Apify Console.
2. Pick a **state**, **county**, **city** or **ZIP code**.
3. Keep **Absentee owners** or pick **Out-of-state owners**, and add any other filter (start small: **Maximum results** `25`).
4. Click **Start** and wait for the run to finish.
5. Download the results as JSON, CSV or Excel, or fetch them over the API.

## How much does it cost to scrape Propwire?

Pay only for what you get. Prices per event by Apify plan:

| Event | FREE | BRONZE | SILVER | GOLD+ |
|---|---|---|---|---|
| Absentee owner lead | $0.0013 | $0.00115 | $0.00105 | $0.00095 |
| Run start (per GB of memory) | $0.002 | $0.002 | $0.0015 | $0.0015 |

- **1,000 absentee owner leads** cost about **$1.30** on FREE and **$0.95** on GOLD (plus the start fee).
- With **only new or changed** turned on, unchanged properties are neither returned nor billed.
- Inputs that cannot be run (a bad link, an address that matches nothing) are never charged. Set **Max cost per run** to cap spending; the Actor stops at the cap and delivers only what was charged.
- Test with `maxItems: 10` first.

## Input and output examples

### Input

```json
{
    "counties": [
        "Miami-Dade County, FL"
    ],
    "leadTypes": [
        "out_of_state_owner",
        "high_equity"
    ],
    "propertyTypes": [
        "sfr"
    ],
    "minPropertiesOwned": 2,
    "maxItems": 25
}
```

| Input | What it does |
|---|---|
| `leadTypes` | `absentee_owner` (default) or `out_of_state_owner`, plus any other Propwire lead type. Every type you pick must match. |
| `minPropertiesOwned` | Only owners who hold at least this many properties — landlords and small funds. |
| `minEquityPercent`, `minYearsOwned`, `propertyTypes` | Combine absentee ownership with equity, ownership length or property type. |

### Output

A real result, `_meta` only (`search` and `details` hold Propwire's own objects and are not repeated here):

```json
{
    "_meta": {
        "property_id": "378055",
        "url": "https://propwire.com/realestate/40-Ne-158th-St/378055/property-details",
        "address": "40 Ne 158th St, Miami, FL, 33162",
        "property_type": "SFR",
        "estimated_value": 1165925,
        "estimated_equity": 1165925,
        "estimated_equity_percent": 100,
        "lead_types": [
            "absentee_owner",
            "free_and_clear",
            "high_equity",
            "out_of_state_owner",
            "tired_landlord"
        ],
        "owner_names": [
            "Srp Sub Llc"
        ],
        "owner_types": [
            "COMPANY",
            "INVESTOR"
        ],
        "owner_occupied": false,
        "absentee_owner": true,
        "out_of_state_owner": true,
        "owner_mailing_address": "2525 W Frye Rd, Chandler, AZ 85224",
        "owner_mailing_state": "AZ",
        "owner_mailing_differs": true,
        "ownership_years": 12,
        "portfolio_properties_owned": 1764,
        "portfolio_value": 858452566,
        "loans_active": null,
        "loans_total_balance": null,
        "last_sold_date": "2015-02-24",
        "last_sold_price": 188600,
        "tax_billed_amount": 14734.09,
        "tax_assessed_value": 680900,
        "tax_market_value": 851489,
        "tax_year": 2025,
        "detail_status": "ok",
        "data_notes": [
            "owner_portfolio_details.properties_purchased_last_6_months is a placeholder in the source (\"NEED TO MAP\"), not a value",
            "owner_portfolio_details.properties_purchased_last_12_months is a placeholder in the source (\"NEED TO MAP\"), not a value"
        ],
        "scraped_at": "2026-12-13T14:43:58.852Z",
        "source": "absentee_owner_leads_scraper"
    }
}
```

## Other Actors you might need

<!-- RECOMMENDED:START (generated by apify-actor-forge/tools/recommend.py; edits inside are overwritten) -->

| Actor | What it adds |
|---|---|
| **[Realtor.com Scraper](https://apify.com/dz_omar/realtor-scraper?fpr=smcx63)** | Sold, Rentals & Risk Data |
| **[Zillow Scraper](https://apify.com/dz_omar/zillow-scraper?fpr=smcx63)** | No Result Cap, Full Photos & Zestimates |
| **[Crexi Scraper](https://apify.com/dz_omar/crexi-scraper?fpr=smcx63)** | Cap Rate, NOI, OM Status & Broker Emails |
| **[Keller Williams Scraper](https://apify.com/dz_omar/kw-scraper?fpr=smcx63)** | kw.com Sale, Rent & Sold Listings |
| **[Rent.com Scraper](https://apify.com/dz_omar/rent-com-scraper?fpr=smcx63)** | Floor Plans, Photos & Availability |

<!-- RECOMMENDED:END -->

## Frequently asked questions

### Is it legal to scrape Propwire?

The Actor collects publicly available property-record and listing data. Laws and Propwire's terms of use vary by country and use, and owner names and addresses are personal data in some jurisdictions — check your obligations before you contact owners or build a database. This is not legal advice.

### What is an absentee owner?

An owner whose mailing address is not the property itself — a landlord, an investor or an owner who moved away. **Out-of-state owners** have their mailing address in another state. Both are Propwire's own lead categories; every result also carries the `absentee_owner` and `out_of_state_owner` flags and the owner's mailing address, so you can check each lead.

### Can I combine absentee owners with other lead types?

Yes. Every lead type you pick must match, so **Absentee owners + High equity + Vacant homes** returns only vacant, high-equity properties whose owner lives elsewhere. If your list has neither Absentee owners nor Out-of-state owners, the Actor adds Absentee owners, so the results stay absentee leads.

### Are addresses and Propwire links checked for absentee ownership?

No. A street address, APN, property ID or property link returns that property's record whatever its owner — the `absentee_owner` and `out_of_state_owner` fields say whether it is one. Searches by state, county, city, ZIP code or search link always return absentee owners.

### Do I need a Propwire account?

No. Everything is collected without a Propwire login, cookies or API key — just tell the Actor what to look for.

### Does it return phone numbers or emails for property owners?

No. Owner contact data from skip tracing is not part of what this Actor collects. You get owner names and types, the **mailing address** and the owner's whole portfolio, which is what direct mail and list-matching need. Listing agents' business phone and email are included on actively listed properties, as the listing publishes them.

### How many leads can one run return?

Propwire shows at most 9,999 properties per search, and the Actor reads bigger searches in estimated-value bands. Every lead is a full property record (one more read from Propwire), so records are the slow part: in testing on Apify (December 2026), **1,000 absentee owner leads across all of Florida took about 2.2 minutes**. With the default 1-hour run timeout, that is well over 10,000 leads per run; raise the timeout in the run options for more. A run stops shortly before its timeout and keeps everything it delivered, and you pay only for the leads delivered. For a big market, you can also run one county or ZIP code at a time.

### Why did my run return fewer results than I asked for?

The search had fewer matches, a filter removed some, a result was already delivered by another of your areas or links, your max cost per run was reached, the run came close to its timeout (it stops a little early so that every charged result is delivered; raise the timeout in the run options for more), or Propwire did not answer part of a very large search ("Finished with gaps" — nothing is charged for that part). The run's status line and log say which, and a run with no results writes a `NO_RESULTS` record that explains why.

### What happens to unmatched addresses or invalid input?

They produce a guidance row that says what was wrong. Nothing is charged for input that could not be run.

### What if Propwire changes its data?

`search` and `details` are passed through exactly as Propwire returns them, so new or renamed fields appear under Propwire's own names — nothing silently turns empty. Source values that are placeholders rather than data (Propwire sends the text `NEED TO MAP` in some portfolio fields) are left untouched and listed in `_meta.data_notes`.

### Can I use it in Make, Zapier, n8n or my own code?

Yes — through Apify's integrations, the Apify API and the client libraries for JavaScript and Python.

### What happens if a run is interrupted?

It saves progress and resumes where it left off, without delivering or charging the same result twice.

## Support

- 🌐 **Website:** [flowextractapi.com](https://flowextractapi.com)
- 📧 **Email:** [support@flowextractapi.com](mailto:support@flowextractapi.com)
- 💬 **GitHub:** [FlowExtractAPI](https://github.com/FlowExtractAPI)
- 💼 **LinkedIn:** [flowextract-api](https://www.linkedin.com/in/flowextract-api/)
- 🐦 **X (Twitter):** [@FlowExtractAPI](https://x.com/FlowExtractAPI)
- 📱 **Facebook:** [flowextractapi](https://www.facebook.com/flowextractapi)
- 🎵 **TikTok:** [@flowextractapi](https://www.tiktok.com/@flowextractapi)

## Legal & compliance

- **Public data only** — processes publicly available property records and listing data.
- **Rate limiting** — respects source-service limits and terms of use.
- **Data protection** — owner names and mailing addresses are public-record data about property owners; you are responsible for using them lawfully (for example under CCPA, GDPR, TCPA and CAN-SPAM, and your local do-not-mail rules).
- **Commercial use** — suitable for business intelligence and research.
- No affiliation with or endorsement by Propwire is implied.

---

*Absentee Owner Leads — by FlowExtract API. Turn any website into structured data.*
