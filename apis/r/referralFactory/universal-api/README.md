# <img src="https://images.mindcloud.co/apps/icons/referral-factory_1774034364927.png" alt="Referral Factory logo" width="28" height="28"> Referral Factory: Universal API

Manage referral campaigns, users, and rewards

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/referralFactory/latest
- **Category:** Marketing
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://referral-factory.com
- **Vendor API docs:** https://developers.referral-factory.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Campaigns](actions/list-campaigns.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/referralFactory/actions/list-campaigns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from Referral Factory. |
| [Retrieve Campaign](actions/retrieve-campaign.md) | read | Retrieves a campaign from Referral Factory. |
| [Search Campaigns](actions/search-campaigns.md) | read | Finds campaigns in Referral Factory by search criteria. |

### Due Reward

| Action | Operation | Description |
| --- | --- | --- |
| [List Due Rewards](actions/list-due-rewards.md) | read | Retrieves due rewards from Referral Factory by metric. |
| [Search Due Rewards](actions/search-due-rewards.md) | read | Finds due rewards in Referral Factory by metric. |

### Issued Reward

| Action | Operation | Description |
| --- | --- | --- |
| [List Issued Rewards](actions/list-issued-rewards.md) | read | Retrieves issued rewards from Referral Factory by metric. |
| [Search Issued Rewards](actions/search-issued-rewards.md) | read | Finds issued rewards in Referral Factory by metric. |

### Reward

| Action | Operation | Description |
| --- | --- | --- |
| [List Rewards](actions/list-rewards.md) | read | Retrieves rewards from Referral Factory by metric. |
| [Search Rewards](actions/search-rewards.md) | read | Finds rewards in Referral Factory by metric. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from Referral Factory. |
| [Search Users](actions/search-users.md) | read | Finds users in Referral Factory by search criteria. |

