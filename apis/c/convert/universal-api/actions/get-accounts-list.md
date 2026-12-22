# Convert: List Accounts

Retrieves the available accounts from Convert.

```
POST https://connect.mindcloud.co/v2/universal/apps/convert/actions/get-accounts-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Convert `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/convert/actions/get-accounts-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/convert/actions/get-accounts-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "access_all_projects": true,
      "accessRole": "string",
      "accountType": "string",
      "all": true,
      "billing": {
        "details": {
          "billingType": "string",
          "currentBillingCycleStart": 1,
          "isPausedByQuota": true,
          "nextBillingCycleStart": 1
        },
        "products": {
          "experiences": {
            "plan": {
              "id": 1,
              "name": "Ava Chen"
            }
          }
        }
      },
      "id": 1,
      "limitsAndCapabilities": {
        "usage_limit_by": "string"
      },
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `access_all_projects` | boolean |  |
| `accessRole` | string |  |
| `accountType` | string |  |
| `all` | boolean |  |
| `billing.details.billingType` | string |  |
| `billing.details.currentBillingCycleStart` | number |  |
| `billing.details.isPausedByQuota` | boolean |  |
| `billing.details.nextBillingCycleStart` | number |  |
| `billing.products.experiences.plan.id` | number |  |
| `billing.products.experiences.plan.name` | string |  |
| `id` | number |  |
| `limitsAndCapabilities.usage_limit_by` | string |  |
| `name` | string |  |

## Native endpoint

Through the native Convert API, this operation is `GET /accounts` (base URL `https://api.convert.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-accounts-list.md) for the provider-specific parameters and requirements.

