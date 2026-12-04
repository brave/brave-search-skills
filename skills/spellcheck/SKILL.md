---
name: spellcheck
description: USE FOR spell correction. Returns the corrected query, or the original echoed back when nothing is misspelled. Most search endpoints have spellcheck built-in; use this only for pre-search query cleanup or "Did you mean?" UI.
---

# Spellcheck

> **Requires API Key**: Get one at https://api.search.brave.com
>
> **Plan**: Included in the **Spellcheck** plan. See https://api-dashboard.search.brave.com/app/subscriptions/subscribe

## Quick Start (cURL)

```bash
curl -s "https://api.search.brave.com/res/v1/spellcheck/search" \
  -H "Accept: application/json" \
  -H "X-Subscription-Token: ${BRAVE_SEARCH_API_KEY}" \
  -G \
  --data-urlencode "q=artifical inteligence" \
  --data-urlencode "lang=en" \
  --data-urlencode "country=US"
```

## Endpoint

```http
GET https://api.search.brave.com/res/v1/spellcheck/search
```

**Authentication**: `X-Subscription-Token: <API_KEY>` header

## Parameters

| Parameter | Type | Required | Default | Description |
|--|--|--|--|--|
| `q` | string | **Yes** | — | Query to spell check (1-400 chars, max 50 words) |
| `lang` | string | No | `en` | Language preference (2+ char language code, e.g. `en`, `fr`, `de`, `pt-br`, `zh-hans`) |
| `country` | string | No | `US` | Search country (2-letter country code or `ALL`) |

## Response Fields

| Field | Type | Description |
|--|--|--|
| `type` | string | Always `"spellcheck"` |
| `query.original` | string | The input query as submitted |
| `results` | array | 0 or 1 entries — never more than one correction |
| `results[].query` | string | The corrected query, or the original echoed back when nothing was corrected |

## Example Response

Misspelled (`q=artifical inteligence`):

```json
{
  "type": "spellcheck",
  "query": {
    "original": "artifical inteligence"
  },
  "results": [
    {
      "query": "artificial intelligence"
    }
  ]
}
```

Nothing to correct (`q=Kubernetes`) — the original is echoed back, lowercased:

```json
{
  "type": "spellcheck",
  "query": { "original": "Kubernetes" },
  "results": [{ "query": "kubernetes" }]
}
```

## Use Cases

- **Pre-search query cleanup**: Check spelling before deciding which search endpoint to call
- **"Did you mean?" UI**: Show users a corrected suggestion before running the search
- **Batch query normalization**: Clean up user inputs in bulk

## Notes

- **Always lowercased**: `results[0].query` is lowercase even when nothing was corrected (`NASA` → `nasa`, `Barak Obama` → `barack obama`)
- **Detecting a correction**: compare `results[0].query` with a lowercased `query.original` — equal means nothing was corrected. There is never more than one result
- **Not every typo is corrected**: single tokens like `teh` and `tommorrow` come back unchanged, while context helps: `recieve teh packge` → `receive the package`
- **Locale**: use `country` to influence corrections (e.g. `bundesligaa tabele` → `bundesliga table` for `US`, `bundesliga tabelle` for `DE`)
- **Context-aware**: Corrections consider the full query context, not just individual words
- **Built-in alternative**: Web Search and LLM Context have `spellcheck=true` by default — use this standalone endpoint only when you need the correction before searching
