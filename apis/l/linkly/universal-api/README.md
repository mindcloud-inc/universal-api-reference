# <img src="https://images.mindcloud.co/apps/icons/icon_1774375183617.png" alt="Linkly logo" width="28" height="28"> Linkly: Universal API

Create, manage, and track branded short links with click analytics, redirects, and QR codes.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/linkly/latest
- **Category:** Marketing
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://linklyhq.com
- **Vendor API docs:** https://linklyhq.com/support/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Links](actions/list-links.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linkly/actions/list-links/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (9)

### Click

| Action | Operation | Description |
| --- | --- | --- |
| [Get Click Analytics](actions/get-click-analytics.md) | read | Retrieves click analytics from Linkly. |

### Click Counter

| Action | Operation | Description |
| --- | --- | --- |
| [Get Click Counts Grouped By Dimension](actions/get-click-counts-grouped-by-dimension.md) | read | Retrieves click counts by dimension from Linkly. |

### Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create Link](actions/create-link.md) | create | Creates a new link in Linkly. |
| [Delete Link](actions/delete-link.md) | delete | Deletes an existing link from Linkly. |
| [Export Links](actions/export-links.md) | read | Retrieves a link export from Linkly. |
| [Get Link](actions/get-link.md) | read | Retrieves a link from Linkly. |
| [List Links](actions/list-links.md) | read | Retrieves links from Linkly. |
| [Update Link](actions/update-link.md) | update | Updates an existing link in Linkly. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves workspaces from Linkly. |

