# YNAB: Get Account

Retrieves an account from a YNAB plan.

```
POST https://connect.mindcloud.co/v2/universal/apps/ynab/actions/get-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a YNAB `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ynab/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "planId": "string",
    "accountId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ynab/actions/get-account/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "planId": "string",
      "accountId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `planId` | string | yes |  |
| `accountId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "balance": 1,
      "balanceFormatted": "string",
      "closed": true,
      "deleted": true,
      "id": "string",
      "name": "Ava Chen",
      "onBudget": true,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `balance` | number | The current account balance in milliunits. |
| `balanceFormatted` | string | The current account balance formatted for display. |
| `closed` | boolean | Whether the account is closed. |
| `deleted` | boolean | Whether the account has been deleted. |
| `id` | string | The YNAB account ID. |
| `name` | string | The account name. |
| `onBudget` | boolean | Whether the account is on budget. |
| `type` | string | The account type. |

## Native endpoint

Through the native YNAB API, this operation is `GET /plans/:planId/accounts/:accountId` (base URL `https://api.ynab.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account.md) for the provider-specific parameters and requirements.

