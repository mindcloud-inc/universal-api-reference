# <img src="https://images.mindcloud.co/apps/icons/subpage_1774884247959.png" alt="Subpage logo" width="28" height="28"> Subpage: Universal API

Create and manage business blogs, help centers, roadmaps, and careers

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/subpage/latest
- **Category:** Website & App Building / CMS
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://subpage.app
- **Vendor API docs:** https://helpcenter.subpage.app/article/zapier-api-integration

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Profile](actions/get-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/subpage/actions/get-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Article

| Action | Operation | Description |
| --- | --- | --- |
| [List New Articles](actions/list-new-articles.md) | read |  |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [List New Leads](actions/list-new-leads.md) | read |  |

### Notification

| Action | Operation | Description |
| --- | --- | --- |
| [List Trigger Notifications](actions/list-trigger-notifications.md) | read |  |

### Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Profile](actions/get-profile.md) | read |  |

