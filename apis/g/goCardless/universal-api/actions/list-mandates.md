# GoCardless: List Mandates

Finds mandates in your GoCardless account.

```
POST https://connect.mindcloud.co/v2/universal/apps/goCardless/actions/list-mandates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoCardless `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goCardless/actions/list-mandates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goCardless/actions/list-mandates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `createdAt` | object | no | Created-at range filters for mandate records. |
| `createdAt.gt` | date | no |  |
| `createdAt.gte` | date | no |  |
| `createdAt.lt` | date | no |  |
| `createdAt.lte` | date | no |  |
| `creditor` | string | no |  |
| `customer` | string | no |  |
| `customerBankAccount` | string | no |  |
| `mandateType` | string | no |  |
| `reference` | string | no |  |
| `scheme` | string | no |  |
| `status` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "mandates": [
        {
          "consentParameters": {},
          "consentType": {},
          "createdAt": "string",
          "fundsSettlement": "string",
          "id": "string",
          "links": {
            "creditor": "https://example.com",
            "customer": "https://example.com",
            "customerBankAccount": "https://example.com"
          },
          "nextPossibleChargeDate": "string",
          "paymentsRequireApproval": true,
          "reference": "string",
          "scheme": "string",
          "status": "string",
          "verifiedAt": {}
        }
      ],
      "meta": {
        "cursors": {
          "after": {},
          "before": {}
        },
        "limit": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `mandates[].consentParameters` | object |  |
| `mandates[].consentType` | object |  |
| `mandates[].createdAt` | string |  |
| `mandates[].fundsSettlement` | string |  |
| `mandates[].id` | string |  |
| `mandates[].links.creditor` | string |  |
| `mandates[].links.customer` | string |  |
| `mandates[].links.customerBankAccount` | string |  |
| `mandates[].nextPossibleChargeDate` | string |  |
| `mandates[].paymentsRequireApproval` | boolean |  |
| `mandates[].reference` | string |  |
| `mandates[].scheme` | string |  |
| `mandates[].status` | string |  |
| `mandates[].verifiedAt` | object |  |
| `meta.cursors.after` | object |  |
| `meta.cursors.before` | object |  |
| `meta.limit` | number |  |

## Native endpoint

Through the native GoCardless API, this operation is `GET /mandates` (base URL `https://api-sandbox.gocardless.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-mandates.md) for the provider-specific parameters and requirements.

