# <img src="https://images.mindcloud.co/apps/icons/lccx_1775149254734.png" alt="lc.cx logo" width="28" height="28"> lc.cx: Universal API

Create, manage, and measure short links with lc.cx

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/lccx/latest
- **Category:** Marketing
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://lc.cx
- **Vendor API docs:** https://dev.lc.cx

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lccx/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (18)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves account details from lc.cx. |

### Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Get Domain](actions/get-domain.md) | read | Retrieves a branded domain from lc.cx. |
| [List Domains](actions/list-domains.md) | read | Retrieves branded domains from lc.cx. |

### Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create Short Link](actions/create-short-link.md) | create | Creates a new short link in lc.cx. |
| [Delete Link](actions/delete-link.md) | delete | Deletes an existing short link from lc.cx. |
| [Find Link By Path And Domain](actions/find-link-by-path-and-domain.md) | read | Finds a short link in lc.cx by path and domain. |
| [Get Link](actions/get-link.md) | read | Retrieves a short link from lc.cx. |
| [List Links](actions/list-links.md) | read | Retrieves the latest short links from lc.cx. |
| [Update Link](actions/update-link.md) | update | Updates an existing short link in lc.cx. |

### Linkstatistics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Link Click Statistics](actions/get-link-click-statistics.md) | read | Retrieves click statistics for a short link in lc.cx. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tags](actions/create-tags.md) | create | Creates one or more tags in lc.cx. |
| [Delete Tag](actions/delete-tag.md) | delete | Deletes an existing tag from lc.cx. |
| [Delete Tags in Bulk](actions/delete-tags-in-bulk.md) | delete | Deletes tags in bulk from lc.cx. |
| [Get Tag](actions/get-tag.md) | read | Retrieves a tag from lc.cx. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from lc.cx. |
| [Update Tag](actions/update-tag.md) | update | Updates an existing tag in lc.cx. |
| [Update Tags in Bulk](actions/update-tags-in-bulk.md) | update | Updates tags in bulk in lc.cx. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves workspaces and branded domains from lc.cx. |

