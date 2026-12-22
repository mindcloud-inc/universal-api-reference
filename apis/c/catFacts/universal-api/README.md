# <img src="https://images.mindcloud.co/apps/icons/cat-facts_1785360826062.png" alt="Cat Facts logo" width="28" height="28"> Cat Facts: Universal API

Retrieve cat facts and browse cat breed details from the Cat Fact API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/catFacts/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://catfact.ninja
- **Vendor API docs:** https://catfact.ninja/docs?api-docs.json

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Random Fact](actions/get-random-fact.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/catFacts/actions/get-random-fact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Cat Breed

| Action | Operation | Description |
| --- | --- | --- |
| [List Breeds](actions/list-breeds.md) | read |  |

### Cat Fact

| Action | Operation | Description |
| --- | --- | --- |
| [Get Random Fact](actions/get-random-fact.md) | read |  |
| [List Facts](actions/list-facts.md) | read |  |

