# Lunch Money: Create a manual account



```
POST https://connect.mindcloud.co/v2/universal/apps/lunchMoney/actions/create-manual-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lunch Money `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lunchMoney/actions/create-manual-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen",
    "type": "string",
    "balance": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lunchMoney/actions/create-manual-account/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen",
      "type": "string",
      "balance": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes |  |
| `display_name` | string | no |  |
| `type` | string | yes |  |
| `balance` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "balance": "string",
      "balanceAsOf": "2026-05-07T12:00:00.000Z",
      "closedOn": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "createdByName": "Ava Chen",
      "currency": "string",
      "customMetadata": "string",
      "displayName": "Ava Chen",
      "excludeFromTransactions": true,
      "externalId": "string",
      "id": 1,
      "institutionName": "Ava Chen",
      "name": "Ava Chen",
      "status": "string",
      "subtype": "string",
      "toBase": 1,
      "type": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `balance` | string |  |
| `balanceAsOf` | date |  |
| `closedOn` | string |  |
| `createdAt` | date |  |
| `createdByName` | string |  |
| `currency` | string |  |
| `customMetadata` | string |  |
| `displayName` | string |  |
| `excludeFromTransactions` | boolean |  |
| `externalId` | string |  |
| `id` | number |  |
| `institutionName` | string |  |
| `name` | string |  |
| `status` | string |  |
| `subtype` | string |  |
| `toBase` | number |  |
| `type` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Lunch Money API, this operation is `POST /manual_accounts` (base URL `https://api.lunchmoney.dev/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-manual-account.md) for the provider-specific parameters and requirements.

