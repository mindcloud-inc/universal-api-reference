# <img src="https://images.mindcloud.co/apps/icons/voucheryio_1775146873666.png" alt="Vouchery.io logo" width="28" height="28"> Vouchery.io: Universal API

Create and automate coupons, referrals, and loyalty promotions

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/voucheryio/latest
- **Category:** Marketing
- **Actions:** 42
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.vouchery.io/
- **Vendor API docs:** https://docs.vouchery.io/reference/getting-started-with-vouchery-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User and Project](actions/get-current-user-and-project.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voucheryio/actions/get-current-user-and-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (42)

### Aggregated Campaign Statistics

| Action | Operation | Description |
| --- | --- | --- |
| [List Aggregated Campaign Statistics](actions/list-aggregated-campaign-statistics.md) | read |  |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign](actions/create-campaign.md) | create |  |
| [Delete Campaign](actions/delete-campaign.md) | delete |  |
| [Get Campaign](actions/get-campaign.md) | read |  |
| [List Campaigns](actions/list-campaigns.md) | read |  |
| [Update Campaign](actions/update-campaign.md) | update |  |

### Campaign Statistics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign Statistics](actions/get-campaign-statistics.md) | read |  |
| [List Campaign Statistics](actions/list-campaign-statistics.md) | read |  |

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Distribute Campaign Vouchers](actions/distribute-campaign-vouchers.md) | read |  |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create |  |
| [Find Customers By Segment](actions/find-customers-by-segment.md) | read |  |
| [Get Customer](actions/get-customer.md) | read |  |
| [List Customers](actions/list-customers.md) | read |  |
| [Update Customer](actions/update-customer.md) | update |  |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Redemption By Redemption ID](actions/cancel-redemption-by-redemption-id.md) | delete |  |
| [Confirm Redemption By Transaction ID](actions/confirm-redemption-by-transaction-id.md) | update |  |
| [Create Redemption](actions/create-redemption.md) | create |  |
| [Create Voucher](actions/create-voucher.md) | create |  |
| [Generate Voucher Code](actions/generate-voucher-code.md) | create |  |
| [Get Redemption](actions/get-redemption.md) | read |  |
| [Get Voucher](actions/get-voucher.md) | read |  |
| [Get Voucher Details](actions/get-voucher-details.md) | read |  |
| [List Available Vouchers For Customer](actions/list-available-vouchers-for-customer.md) | read |  |
| [List Campaign Redemptions](actions/list-campaign-redemptions.md) | read |  |
| [List Campaign Vouchers](actions/list-campaign-vouchers.md) | read |  |
| [List Customer Redemptions](actions/list-customer-redemptions.md) | read |  |
| [List Customer Vouchers](actions/list-customer-vouchers.md) | read |  |
| [Validate Voucher](actions/validate-voucher.md) | update |  |

### Reward

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign Reward](actions/create-campaign-reward.md) | create |  |
| [Get Reward](actions/get-reward.md) | read |  |
| [List Campaign Rewards](actions/list-campaign-rewards.md) | read |  |
| [Update Reward](actions/update-reward.md) | update |  |

### Rule

| Action | Operation | Description |
| --- | --- | --- |
| [Create Rule](actions/create-rule.md) | create |  |
| [Get Rule](actions/get-rule.md) | read |  |
| [List Campaign Rules](actions/list-campaign-rules.md) | read |  |
| [Update Rule](actions/update-rule.md) | update |  |

### User Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User and Project](actions/get-current-user-and-project.md) | read |  |

### Workflows

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workflow](actions/create-workflow.md) | create |  |
| [Delete Workflow](actions/delete-workflow.md) | delete |  |
| [Get Workflow](actions/get-workflow.md) | read |  |
| [List Available Events](actions/list-available-events.md) | read |  |
| [List Workflows](actions/list-workflows.md) | read |  |

