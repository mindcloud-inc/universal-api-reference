# <img src="https://images.mindcloud.co/apps/icons/absinthe_1774992049099.png" alt="Absinthe logo" width="28" height="28"> Absinthe: Universal API

The definitive API for community-powered gamification via campaigns, badges, points, inventory, and redemptions.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/absinthe/latest
- **Category:** Marketing
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.absinthe.network/
- **Vendor API docs:** https://api.absinthe.network/doc

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Campaigns](actions/list-campaigns.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/absinthe/actions/list-campaigns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Activities

| Action | Operation | Description |
| --- | --- | --- |
| [List Point Sources](actions/list-point-sources.md) | read | Retrieves point sources from an Absinthe campaign. |

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns for your Absinthe organization. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Create Registered Event](actions/create-registered-event.md) | create | Creates a registered event in an Absinthe campaign. |
| [List Registered Events](actions/list-registered-events.md) | read | Retrieves registered events from an Absinthe campaign. |
| [Submit Event Data](actions/submit-event-data.md) | create | Submits event data to an Absinthe registered event. |

### Fulfillments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign Redemptions](actions/get-campaign-redemptions.md) | read | Retrieves campaign redemptions and fulfillment status from Absinthe. |
| [Get User Redemptions](actions/get-user-redemptions.md) | read | Retrieves a user's redemption history from Absinthe. |
| [Redeem an Item](actions/redeem-an-item.md) | create | Redeems a reward item for a user in Absinthe. |
| [Refund a Redemption](actions/refund-a-redemption.md) | create | Refunds a redemption for a user in Absinthe. |
| [Update Redemption Status](actions/update-redemption-status.md) | update | Updates a redemption's status in Absinthe. |

### Inventory Items

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Inventory Item](actions/archive-inventory-item.md) | delete | Archives a reward item in an Absinthe campaign. |
| [Create Inventory Item](actions/create-inventory-item.md) | create | Creates a reward item in an Absinthe campaign. |
| [List Active Inventory Items](actions/list-active-inventory-items.md) | read | Retrieves active reward items from an Absinthe campaign. |
| [List Inventory Items](actions/list-inventory-items.md) | read | Retrieves reward items from an Absinthe campaign. |
| [Update Inventory Item](actions/update-inventory-item.md) | update | Updates a reward item in an Absinthe campaign. |

### Labels

| Action | Operation | Description |
| --- | --- | --- |
| [Claim Badge](actions/claim-badge.md) | create | Claims a badge for a user in Absinthe. |
| [Create Badge](actions/create-badge.md) | create | Creates a new badge in Absinthe. |
| [Delete Badge](actions/delete-badge.md) | delete | Deletes a badge by setting it inactive in Absinthe. |
| [Get Badge](actions/get-badge.md) | read | Retrieves details for a badge from Absinthe. |
| [Get Badge Status](actions/get-badge-status.md) | read | Retrieves badge eligibility and claim status from Absinthe. |
| [List Badges](actions/list-badges.md) | read | Retrieves badges from an Absinthe campaign. |
| [Update Badge](actions/update-badge.md) | update | Updates an existing badge in Absinthe. |
| [Upload Badge Image](actions/upload-badge-image.md) | create | Uploads a badge image to Absinthe. |

### Scorecards

| Action | Operation | Description |
| --- | --- | --- |
| [Get Leaderboard](actions/get-leaderboard.md) | read | Retrieves a campaign leaderboard from Absinthe. |
| [Get Leaderboard Stats](actions/get-leaderboard-stats.md) | read | Retrieves leaderboard metrics for a campaign in Absinthe. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Identities](actions/get-user-identities.md) | read | Retrieves a user's identities from Absinthe. |
| [Get User Point Sources](actions/get-user-point-sources.md) | read | Retrieves a user's earned points by source in Absinthe. |
| [Get User Scores](actions/get-user-scores.md) | read | Retrieves a user's scores and rank from Absinthe. |
| [Get User XP Balance](actions/get-user-xp-balance.md) | read | Retrieves a user's XP balance from Absinthe. |
| [Resolve Identity to User ID](actions/resolve-identity-to-user-id.md) | read | Finds a user ID in Absinthe by identity. |

