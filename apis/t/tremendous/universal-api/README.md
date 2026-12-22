# <img src="https://images.mindcloud.co/apps/icons/icon-144x144_1777311565692.png" alt="Tremendous logo" width="28" height="28"> Tremendous: Universal API

Send rewards, payouts, and incentives globally

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tremendous/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.tremendous.com
- **Vendor API docs:** https://developers.tremendous.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Organizations](actions/list-organizations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tremendous/actions/list-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign](actions/create-campaign.md) | create | Creates a new campaign in Tremendous. |
| [Retrieve Campaign](actions/get-campaign.md) | read | Retrieves a specific campaign from Tremendous. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from Tremendous. |
| [Update Campaign](actions/update-campaign.md) | update | Updates an existing campaign in Tremendous. |

### Funding Source

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Funding Source](actions/get-funding-source.md) | read | Retrieves a specific funding source from Tremendous. |
| [List Funding Sources](actions/list-funding-sources.md) | read | Retrieves funding sources from Tremendous. |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Member](actions/get-member.md) | read | Retrieves a specific member from Tremendous. |
| [List Members](actions/list-members.md) | read | Retrieves members from Tremendous. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create | Creates a new order in Tremendous. |
| [Retrieve Order](actions/get-order.md) | read | Retrieves a specific order from Tremendous. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from Tremendous. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Organization](actions/get-organization.md) | read |  |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from Tremendous. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Product](actions/get-product.md) | read | Retrieves a specific product from Tremendous. |
| [List Products](actions/list-products.md) | read | Retrieves products from Tremendous. |

### Reward

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Reward](actions/get-reward.md) | read | Retrieves a specific reward from Tremendous. |
| [List Rewards](actions/list-rewards.md) | read | Retrieves rewards from Tremendous. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Tremendous. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Tremendous. |
| [Retrieve Webhook](actions/get-webhook.md) | read | Retrieves a specific webhook from Tremendous. |

