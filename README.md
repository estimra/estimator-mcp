# Estimator MCP server (Estimra / Wycenko)

Remote MCP server for construction and renovation cost estimates. English (USD) on estimra.com, Polish (PLN) on wycenko.pl.

The estimate is made by AI, and code checks it. The model reads the PDF, photos and description, decides which works are
needed, extracts quantities and sizes, looks up prices on the web and writes questions for the client. Code does the
arithmetic and the checks: it multiplies quantities by prices, adds up totals, numbers the lines and verifies the model
did not break the rules. Money computed by code always adds up.

## Endpoint

```
https://estimra.com/mcp
```

Streamable HTTP, JSON responses, stateless. No sign-in and no API key. `https://wycenko.pl/mcp` is the same server with
Polish as the default language.

## Connect

Claude Code (checked 2026-12-14, version 2.1.337: connected, tools called):

```
claude mcp add --transport http estimra https://estimra.com/mcp
```

Other clients that support Streamable HTTP: add the endpoint above. We name a client here only after we connected it and
called a tool on production.

## Tools

| Tool | Cost | What it does |
|---|---|---|
| `compute_estimate` | free, code only | Totals for your own line items: line, section, contingency, tax, net, gross, client prices, range (integer minor units). |
| `check_estimate` | free, code only | Estimator's checklist: every quantity has a source, every price a seller and date or a flag, units fit the market, totals tie. |
| `client_quote` | free, code only | Client-facing quote with your markup folded into unit prices, no internal margins; a leak scan withholds it if internal terms remain. |
| `trade_checklist` | free | What a plumbing, electrical, HVAC, renovation, roofing, painting or flooring estimate must cover. |
| `list_units` | free | Units per market (US imperial, US metric, Poland metric) and exact conversions. |
| `start_estimate` | starts a paid estimate, nothing charged now | Saves the job description and up to 5 file links and returns a private link. The user opens it, sees a free preview and pays on the site only to unlock the full estimate. |
| `get_estimate` | free | Status of a started estimate; after payment, the client quote lines and totals. |

No MCP call runs an AI model or takes a payment. The AI runs only on the estimate page after the user opens the link,
under the site's normal free-preview limits.

## Example prompts

- "Compute totals for these bathroom line items with a $65/h labour rate, 15% material markup and 6% tax."
- "Check my roofing estimate against Estimator's rules and tell me what is missing."
- "Turn these lines into a quote I can send to the client."
- "What should a plumbing estimate for a bathroom remodel cover?"
- "Make a full estimate for retiling a 5x8 ft bathroom from this description." (uses `start_estimate`, paid per estimate)

## Worked example

A real `compute_estimate` call on production (2026-12-14). Input:

```json
{
  "lang": "en",
  "parameters": { "labour_rate_minor": 6500, "material_markup_pct": 15, "tax_mode": "on_total", "tax_rate_pct": 6 },
  "lines": [
    { "item": "Porcelain floor tile, supply and install", "unit": "sq ft", "qty": 44,
      "material_unit_cost_minor": 320, "labour_hours_per_unit": 0.3 }
  ]
}
```

Output, shortened (money in cents):

| Field | Value | How it adds up |
|---|---|---|
| `lines[0].material_minor` | 16192 | 44 sq ft x $3.20 x 1.15 markup = $161.92 |
| `lines[0].labour_minor` | 85800 | 44 x 0.3 h x $65.00 = $858.00 |
| `totals.net_minor` | 101992 | $1,019.92 |
| `totals.tax_minor` | 6120 | 6% on the total = $61.20 |
| `totals.gross_minor` | 108112 | $1,081.12 |
| `lines[0].client_unit_price_minor` | 2318 | $23.18 per sq ft in the client quote |
| `range_minor` | 86693 to 127490 | $866.93 to $1,274.90 |

The tile price, hours and rates in this example are made-up inputs, not market data. The server only did the arithmetic.

## Pricing

Pay per estimate, no subscription. Free preview first. Contractor estimate $15 (59 zł), with any PDF $20 (79 zł),
tender/RFQ (beta) $29 (99 zł), homeowner cost range $5 (19 zł). Buyers in Poland pay in PLN, everyone else in USD; the
exact price is shown before payment.

## Privacy

No cookies. Our log lines hold only the method, tool, outcome and time: never request bodies, descriptions, links, files,
tokens or IP addresses. Free tools store nothing about your estimate; a daily request counter per network keeps a one-way
hash of the IP address for 2 days. A `start_estimate` description is kept up to 7 days for the link to be opened;
after that the site's normal retention applies. Privacy policy: https://estimra.com/privacy/

## About this repository

This repository holds the public listing files for the hosted server: this README, `server.json` (Official MCP Registry
entry `com.estimra/estimator`) and the licence for these files. The server runs at the endpoint above; there is nothing
to install or self-host.

## Docs

https://estimra.com/mcp-server/ (English), https://wycenko.pl/serwer-mcp/ (Polski)

## Contact

support@estimra.com
