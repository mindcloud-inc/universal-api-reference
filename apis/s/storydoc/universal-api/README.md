# <img src="https://images.mindcloud.co/apps/icons/favicon_1774976877916.png" alt="Storydoc logo" width="28" height="28"> Storydoc: Universal API

Create, personalize, and track interactive sales stories and presentations

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/storydoc/latest
- **Category:** Marketing
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.storydoc.com/
- **Vendor API docs:** https://docs.storydoc.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Details](actions/get-account-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/storydoc/actions/get-account-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Details](actions/get-account-details.md) | read | Retrieves account details from Storydoc. |

### Story

| Action | Operation | Description |
| --- | --- | --- |
| [Get Story Details](actions/get-story-details.md) | read | Retrieves story details from Storydoc. |
| [List Stories](actions/list-stories.md) | read | Retrieves stories from Storydoc. |

### Version

| Action | Operation | Description |
| --- | --- | --- |
| [Create Story Version](actions/create-story-version.md) | create | Creates a new story version in Storydoc. |

