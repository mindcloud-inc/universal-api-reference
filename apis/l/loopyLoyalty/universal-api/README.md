# <img src="https://images.mindcloud.co/apps/icons/id-xwa80gg-n-1774386010681_1774386015826.jpeg" alt="Loopy Loyalty logo" width="28" height="28"> Loopy Loyalty: Universal API

Create loyalty cards, message customers, and track program performance

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/loopyLoyalty/latest
- **Category:** Marketing
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://loopyloyalty.com
- **Vendor API docs:** https://developer.loopyloyalty.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Stamp Images](actions/list-stamp-images.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loopyLoyalty/actions/list-stamp-images/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Beacon

| Action | Operation | Description |
| --- | --- | --- |
| [List Beacons](actions/list-beacons.md) | read |  |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Campaign Exists By Name](actions/campaign-exists-by-name.md) | read |  |
| [Create Campaign](actions/create-campaign.md) | create |  |
| [Get Campaign By ID](actions/get-campaign-by-id.md) | read |  |
| [Get Campaign By Name](actions/get-campaign-by-name.md) | read |  |
| [Get Campaign Public](actions/get-campaign-public.md) | read |  |
| [List Campaigns](actions/list-campaigns.md) | read |  |
| [Push Latest Campaign Changes](actions/push-latest-campaign-changes.md) | update |  |
| [Update Campaign](actions/update-campaign.md) | update |  |

### Campaign Export

| Action | Operation | Description |
| --- | --- | --- |
| [Export Campaign](actions/export-campaign.md) | create |  |

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Campaign](actions/delete-campaign.md) | delete |  |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Add Stamps By Card ID](actions/add-stamps-by-card-id.md) | update |  |
| [Enrol Customer](actions/enrol-customer.md) | create |  |
| [Get Card By ID](actions/get-card-by-id.md) | read |  |
| [Get Card By Unique ID](actions/get-card-by-unique-id.md) | read |  |
| [List Cards](actions/list-cards.md) | read |  |
| [Redeem Rewards By Card ID](actions/redeem-rewards-by-card-id.md) | update |  |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Add Stamps By Unique Card Data Field](actions/add-stamps-by-unique-card-data-field.md) | update |  |
| [Delete Card By ID](actions/delete-card-by-id.md) | delete |  |
| [Re-Sync Card](actions/re-sync-card.md) | update |  |
| [Redeem Rewards By Unique Card Data Field](actions/redeem-rewards-by-unique-card-data-field.md) | update |  |
| [Send Message To All Cards](actions/send-message-to-all-cards.md) | update |  |
| [Send Message To An Individual Card](actions/send-message-to-an-individual-card.md) | update |  |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Events For Campaign](actions/list-events-for-campaign.md) | read |  |

### Image Asset

| Action | Operation | Description |
| --- | --- | --- |
| [Create Image Asset](actions/create-image-asset.md) | create |  |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Create Location](actions/create-location.md) | create |  |
| [Delete Location](actions/delete-location.md) | delete |  |
| [Get Location](actions/get-location.md) | read |  |
| [List Locations](actions/list-locations.md) | read |  |
| [Update Location](actions/update-location.md) | update |  |

### Stamp Image

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stamp Image By ID](actions/get-stamp-image-by-id.md) | read |  |

### Stamp Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Stamp Images](actions/list-stamp-images.md) | read |  |

### Strip Image

| Action | Operation | Description |
| --- | --- | --- |
| [Get Strip Image By Image Configuration](actions/get-strip-image-by-image-configuration.md) | read |  |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subscription](actions/create-subscription.md) | create |  |
| [Delete Subscription](actions/delete-subscription.md) | delete |  |

### Subuser

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subuser](actions/create-subuser.md) | create |  |
| [Delete Subuser](actions/delete-subuser.md) | delete |  |
| [Get Subuser](actions/get-subuser.md) | read |  |
| [List Subusers](actions/list-subusers.md) | read |  |
| [Update Subuser](actions/update-subuser.md) | update |  |

