# <img src="https://images.mindcloud.co/apps/icons/proofly_1775145566688.png" alt="Proofly logo" width="28" height="28"> Proofly: Universal API

Monitor social proof campaigns, notifications, and conversion activity

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/proofly/latest
- **Category:** Marketing
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://proofly.io
- **Vendor API docs:** https://proofly.io/developers

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User](actions/get-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/proofly/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List Activity](actions/list-activity.md) | read | Retrieves activity events from your Proofly account. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a campaign from your Proofly account. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from your Proofly account. |
| [Toggle Campaign](actions/toggle-campaign.md) | update | Toggles a campaign between active and inactive in Proofly. |

### Notification Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get Notification Data](actions/get-notification-data.md) | read | Retrieves notification data from your Proofly account. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves account details from your Proofly account. |

