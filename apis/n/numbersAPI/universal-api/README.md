# <img src="https://images.mindcloud.co/apps/icons/api-roulette-fallback-icon_1785429394851.png" alt="Numbers API logo" width="28" height="28"> Numbers API: Universal API

Retrieve number, math, year, date, and random trivia facts from Numbers API. The official public API uses HTTP only; do not send sensitive data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/numbersAPI/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Date Fact](actions/get-date-fact.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/numbersAPI/actions/get-date-fact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "month": 1,
    "day": 1
  }
}'
```

## Actions (5)

### Fact

| Action | Operation | Description |
| --- | --- | --- |
| [Get Date Fact](actions/get-date-fact.md) | read |  |
| [Get Number Math Fact](actions/get-number-math-fact.md) | read |  |
| [Get Number Trivia](actions/get-number-trivia.md) | read |  |
| [Get Random Fact](actions/get-random-fact.md) | read |  |
| [Get Year Fact](actions/get-year-fact.md) | read |  |

