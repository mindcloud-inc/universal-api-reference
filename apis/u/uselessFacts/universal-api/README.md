# <img src="https://images.mindcloud.co/apps/icons/useless-facts_1785420706369.png" alt="Useless Facts logo" width="28" height="28"> Useless Facts: Universal API

Get random and daily useless facts in English or German.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/uselessFacts/latest
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://uselessfacts.jsph.pl/
- **Vendor API docs:** https://uselessfacts.jsph.pl/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Fetch Random Useless Fact](actions/fetch-random-useless-fact.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uselessFacts/actions/fetch-random-useless-fact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (2)

### Useless Fact

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Random Useless Fact](actions/fetch-random-useless-fact.md) | read |  |
| [Fetch Useless Fact of the Day](actions/fetch-useless-fact-of-the-day.md) | read |  |

