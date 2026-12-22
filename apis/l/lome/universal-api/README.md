# <img src="https://images.mindcloud.co/apps/icons/lome_1774903006907.png" alt="Lome logo" width="28" height="28"> Lome: Universal API

Create event sign ups, track responses, and manage contacts

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/lome/latest
- **Category:** Marketing / Events & Webinars
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.withlome.com
- **Vendor API docs:** https://grow.withlome.com/articles/lome/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Communities](actions/list-communities.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lome/actions/list-communities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Community

| Action | Operation | Description |
| --- | --- | --- |
| [List Communities](actions/list-communities.md) | read | Retrieves your hosted communities from Lome. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Lome. |

### Response

| Action | Operation | Description |
| --- | --- | --- |
| [List Recent Community Responses](actions/list-recent-community-responses.md) | read | Retrieves recent responses for a specific Lome community. |
| [List Recent Responses](actions/list-recent-responses.md) | read | Retrieves sign up form responses from the last 24 hours in Lome. |

