# GatewayAPI SMS: Get Usage by Label

Retrieves GatewayAPI SMS usage by label and country.

```
POST https://connect.mindcloud.co/v2/universal/apps/gatewayAPISMS/actions/get-usage-by-label/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GatewayAPI SMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gatewayAPISMS/actions/get-usage-by-label/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "from": "string",
    "to": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gatewayAPISMS/actions/get-usage-by-label/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "from": "string",
      "to": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | string | yes | Start date in YYYY-MM-DD format. |
| `to` | string | yes | End date in YYYY-MM-DD format. |
| `label` | string | no | Optional message label to filter on. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native GatewayAPI SMS API returns.

## Native endpoint

Through the native GatewayAPI SMS API, this operation is `POST /api/usage/labels` (base URL `https://gatewayapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-usage-by-label.md) for the provider-specific parameters and requirements.

