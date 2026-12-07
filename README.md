# BidProwl MCP server

Search live US government surplus auctions from your agent. [BidProwl](https://bidprowl.com) pulls listings from official government auction sources into one search, and this remote MCP server exposes the same data as the REST API.

- **Endpoint:** `https://bidprowl.com/api/v1/mcp` (Streamable HTTP, stateless)
- **Registry name:** `com.bidprowl/bidprowl` ([server.json](server.json))
- **Auth:** optional. Without a key you get a small per-IP rate limit. A [free API key](https://bidprowl.com/account/api-keys) gives 1,000 calls a month.

## Connect

**Claude Code**

```bash
claude mcp add --transport http bidprowl https://bidprowl.com/api/v1/mcp \
  --header "Authorization: Bearer bp_live_..."
```

**Any MCP client** that speaks Streamable HTTP: point it at `https://bidprowl.com/api/v1/mcp` and send your key as `Authorization: Bearer bp_live_...`.

## Tools

| Tool | What it does |
|---|---|
| `search_listings` | Search live listings by keyword, category, state, ZIP radius and price |
| `get_listing` | One listing by its BidProwl id or slug |
| `sold_comps` | Sold-price comparables for an item, category or listing |
| `sold_comps_batch` | Many `sold_comps` lookups in one call |
| `get_sold_history` | The individual sold lots behind a comps answer |
| `flip_score` | Flip Score for a listing, with the factors behind it |
| `get_api_usage` | Your key's plan, quota and calls used |

Some answers, like item-level comps and Flip Scores, need a Pro plan. The tool says so when it does.

## Try asking

- "Find forklifts within 100 miles of 94103 ending this week."
- "What have Ford F-150s from 2015 sold for at government auctions?"
- "Is this lot a good flip?" (with a listing link)

## REST API

Same data over plain HTTP. The spec is at [bidprowl.com/openapi.json](https://bidprowl.com/openapi.json), and the main routes are `GET /api/v1/listings`, `GET /api/v1/comps`, `GET /api/v1/sold` and `GET /api/v1/flip-score/{id}`.

## About

BidProwl is built and run by [Sam Öjling](https://github.com/scarsam). Issues and ideas are welcome here.
