# <img src="https://images.mindcloud.co/apps/icons/meow-facts_1785360823362.png" alt="Meow Facts logo" width="28" height="28"> Meow Facts: Universal API

Get randomized and localized cat facts

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/meowFacts/latest
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://github.com/wh-iterabb-it/meowfacts
- **Vendor API docs:** https://github.com/wh-iterabb-it/meowfacts

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get cat facts](actions/get-cat-facts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/meowFacts/actions/get-cat-facts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### Cat Fact

| Action | Operation | Description |
| --- | --- | --- |
| [Get cat facts](actions/get-cat-facts.md) | read |  |

