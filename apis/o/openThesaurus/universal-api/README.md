# <img src="https://images.mindcloud.co/apps/icons/open-thesaurus_1775768286334.png" alt="OpenThesaurus logo" width="28" height="28"> OpenThesaurus: Universal API

Public OpenThesaurus synonym search API. Requests must include a contactable User-Agent and the app should preserve a visible link to openthesaurus.de because the service is rate-limited and asks users to identify themselves.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/openThesaurus/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.openthesaurus.de/
- **Vendor API docs:** https://www.openthesaurus.de/about/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search Synonyms](actions/search-synonyms.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openThesaurus/actions/search-synonyms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "string"
  }
}'
```

## Actions (1)

### Synonym Group

| Action | Operation | Description |
| --- | --- | --- |
| [Search Synonyms](actions/search-synonyms.md) | read |  |

