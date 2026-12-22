# Deepgram: Get Project Balance

Retrieves a project balance from Deepgram.

```
POST https://connect.mindcloud.co/v2/universal/apps/deepgram/actions/get-project-balance/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Deepgram `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deepgram/actions/get-project-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string",
    "balanceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deepgram/actions/get-project-balance/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string",
      "balanceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | Deepgram project identifier. |
| `balanceId` | string | yes | Deepgram balance identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": 1,
      "balanceId": "string",
      "purchaseOrderId": "string",
      "units": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number | Outstanding balance amount. |
| `balanceId` | string | Deepgram balance identifier. |
| `purchaseOrderId` | string | Purchase order reference for the balance. |
| `units` | string | Balance units, such as USD. |

## Native endpoint

Through the native Deepgram API, this operation is `GET /v1/projects/:project_id/balances/:balance_id` (base URL `https://api.deepgram.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project-balance.md) for the provider-specific parameters and requirements.

