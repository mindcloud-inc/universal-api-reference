# Wayfair: Get Bill of Lading



```
POST https://connect.mindcloud.co/v2/universal/apps/wayfair/actions/get-bill-of-lading/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wayfair `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wayfair/actions/get-bill-of-lading/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "purchaseOrderNumber": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wayfair/actions/get-bill-of-lading/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "purchaseOrderNumber": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `purchaseOrderNumber` | string | yes |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Wayfair API returns.

## Native endpoint

Through the native Wayfair API, this operation is `GET bill_of_lading/:purchaseOrderNumber` (base URL `https://{{credentials.environment}}.com/v1/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-bill-of-lading.md) for the provider-specific parameters and requirements.

