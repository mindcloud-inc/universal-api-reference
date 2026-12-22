# <img src="https://images.mindcloud.co/apps/icons/interzoid_1776441337228.png" alt="Interzoid logo" width="28" height="28"> Interzoid: Universal API

Interzoid provides AI-powered cloud APIs for data quality, matching, normalization, and enrichment.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/interzoid/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.interzoid.com/
- **Vendor API docs:** https://docs.interzoid.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Remaining Credits](actions/get-remaining-credits.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/interzoid/actions/get-remaining-credits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Business Info

| Action | Operation | Description |
| --- | --- | --- |
| [Get Business Info](actions/get-business-info.md) | read |  |

### Company And Address Match Similarity Key

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company And Address Match Similarity Key](actions/get-company-and-address-match-similarity-key.md) | read |  |

### Company And Full Name Match Similarity Key

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company And Full Name Match Similarity Key](actions/get-company-and-full-name-match-similarity-key.md) | read |  |

### Company Match Similarity Key

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Match Similarity Key](actions/get-company-match-similarity-key.md) | read |  |

### Full Name And Address Match Similarity Key

| Action | Operation | Description |
| --- | --- | --- |
| [Get Full Name And Address Match Similarity Key](actions/get-full-name-and-address-match-similarity-key.md) | read |  |

### Full Name Match Score

| Action | Operation | Description |
| --- | --- | --- |
| [Compare Full Names](actions/compare-full-names.md) | read |  |

### Full Name Match Similarity Key

| Action | Operation | Description |
| --- | --- | --- |
| [Get Full Name Match Similarity Key](actions/get-full-name-match-similarity-key.md) | read |  |

### Global Address Match Similarity Key

| Action | Operation | Description |
| --- | --- | --- |
| [Get Global Address Match Similarity Key](actions/get-global-address-match-similarity-key.md) | read |  |

### Organization Match Score

| Action | Operation | Description |
| --- | --- | --- |
| [Compare Organization Names](actions/compare-organization-names.md) | read |  |

### Remaining Credits

| Action | Operation | Description |
| --- | --- | --- |
| [Get Remaining Credits](actions/get-remaining-credits.md) | read |  |

### Street Address Match Similarity Key

| Action | Operation | Description |
| --- | --- | --- |
| [Get Street Address Match Similarity Key](actions/get-street-address-match-similarity-key.md) | read |  |

