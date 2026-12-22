# Availity: List Payers

Retrieves payers and supported transactions from Availity.

```
POST https://connect.mindcloud.co/v2/universal/apps/availity/actions/list-payers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Availity `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/availity/actions/list-payers/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/availity/actions/list-payers/run', {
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
| `payerId` | string | no | Availity-specific payer identifier to narrow the payer list. Example: `BCBSF`. |
| `transactionTypes` | string<string> | no | EDI/HIPAA transaction type code, such as 270, 276, 837P, 837I, or 837D. Accepts multiple values as an array. Example: `270`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "displayName": "Ava Chen",
      "name": "Ava Chen",
      "payerId": "string",
      "processingRoutes": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `displayName` | string | Payer name as displayed by Availity. |
| `name` | string | Common payer or health plan name. |
| `payerId` | string | Availity-specific payer identifier. |
| `processingRoutes` | object | Available payer transaction routing details. |

## Native endpoint

Through the native Availity API, this operation is `GET /v1/availity-payer-list` (base URL `https://api.availity.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-payers.md) for the provider-specific parameters and requirements.

