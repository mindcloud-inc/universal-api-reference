# <img src="https://images.mindcloud.co/apps/icons/peggy-pay_1776870184954.png" alt="Peggy Pay logo" width="28" height="28"> Peggy Pay: Universal API

Manage Peggy Pay submissions, orders, and webhook-backed checkout data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/peggyPay/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.peggypay.com
- **Vendor API docs:** https://www.peggypay.com/kennisbank

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Authorize API Key](actions/authorize-api-key.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/peggyPay/actions/authorize-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (5)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Authorize API Key](actions/authorize-api-key.md) | read | Retrieves an access token from Peggy Pay. |

### Form Submissions

| Action | Operation | Description |
| --- | --- | --- |
| [Add Submission Item](actions/add-submission-item.md) | update | Updates a Peggy Pay submission by adding an item. |
| [Get Submission by Hash](actions/get-submission-by-hash.md) | read | Retrieves a submission from Peggy Pay by submission hash. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order by Order Hash](actions/get-order-by-order-hash.md) | read | Retrieves an order from Peggy Pay by order hash. |
| [Get Order by Submission Hash](actions/get-order-by-submission-hash.md) | read | Retrieves an order from Peggy Pay by submission hash. |

