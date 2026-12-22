# <img src="https://images.mindcloud.co/apps/icons/everyorg_1774466295338.png" alt="Every.org logo" width="28" height="28"> Every.org: Universal API

Search nonprofits and create fundraisers with Every.org

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/everyorg/latest
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.every.org/charity-api
- **Vendor API docs:** https://docs.every.org/docs/intro

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Nonprofit](actions/get-nonprofit.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/everyorg/actions/get-nonprofit/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "identifier": "string"
  }
}'
```

## Actions (6)

### Fundraiser

| Action | Operation | Description |
| --- | --- | --- |
| [Create Fundraiser](actions/create-fundraiser.md) | create | Creates a new fundraiser in Every.org. |
| [Get Fundraiser](actions/get-fundraiser.md) | read | Retrieves details about a fundraiser from Every.org. |
| [Get Fundraiser Raised](actions/get-fundraiser-raised.md) | read | Retrieves raised totals for a fundraiser from Every.org. |

### Nonprofit

| Action | Operation | Description |
| --- | --- | --- |
| [Browse Nonprofits](actions/browse-nonprofits.md) | read | Finds nonprofits in Every.org by cause. |
| [Get Nonprofit](actions/get-nonprofit.md) | read | Retrieves details about a nonprofit from Every.org. |
| [Search Nonprofits](actions/search-nonprofits.md) | read | Finds nonprofits in Every.org by search term. |

