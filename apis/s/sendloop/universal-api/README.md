# <img src="https://images.mindcloud.co/apps/icons/sendloop_1775585635583.png" alt="Sendloop logo" width="28" height="28"> Sendloop: Universal API

Manage subscribers, lists, campaigns, and email reports

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sendloop/latest
- **Category:** Communication / Email Communications
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://sendloop.com/
- **Vendor API docs:** https://chmyos.notion.site/API-reference-eaa4fa70940b4daa928bde3dbf2245a5

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Lists](actions/list-lists.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendloop/actions/list-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Info](actions/get-account-info.md) | read |  |
| [Update Account Info](actions/update-account-info.md) | update |  |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign](actions/create-campaign.md) | create |  |
| [Get Campaign](actions/get-campaign.md) | read |  |
| [List Campaigns](actions/list-campaigns.md) | read |  |
| [List Campaigns by Status](actions/list-campaigns-by-status.md) | read |  |
| [Update Campaign](actions/update-campaign.md) | update |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Get Subscriber](actions/get-subscriber.md) | read |  |
| [Import Subscribers](actions/import-subscribers.md) | create |  |
| [List Subscribers](actions/list-subscribers.md) | read |  |
| [Search Subscribers](actions/search-subscribers.md) | read |  |
| [Subscribe Email Address](actions/subscribe-email-address.md) | create |  |
| [Unsubscribe Subscriber](actions/unsubscribe-subscriber.md) | update |  |
| [Update Subscriber](actions/update-subscriber.md) | update |  |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Create List](actions/create-list.md) | create |  |
| [Get List](actions/get-list.md) | read |  |
| [Get List Settings](actions/get-list-settings.md) | read |  |
| [List Lists](actions/list-lists.md) | read |  |
| [Update List](actions/update-list.md) | update |  |
| [Update List Settings](actions/update-list-settings.md) | update |  |

