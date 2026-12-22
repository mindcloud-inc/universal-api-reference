# TrueLayer: Submit Payment User Account Selection

Submits payment user account selection in TrueLayer.

```
POST https://connect.mindcloud.co/v2/universal/apps/trueLayer/actions/submit-payment-user-account-selection/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TrueLayer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trueLayer/actions/submit-payment-user-account-selection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trueLayer/actions/submit-payment-user-account-selection/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | TrueLayer payment ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actions": {},
      "authorization_flow": {},
      "id": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actions` | object |  |
| `authorization_flow` | object |  |
| `id` | string |  |
| `status` | string |  |

## Native endpoint

Through the native TrueLayer API, this operation is `POST /v3/payments/:id/authorization-flow/actions/user-account-selection` (base URL `https://api.truelayer-sandbox.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/submit-payment-user-account-selection.md) for the provider-specific parameters and requirements.

