# Returnless: Detach Return Order Tags

Detaches tags from a return order in Returnless.

```
POST https://connect.mindcloud.co/v2/universal/apps/returnless/actions/detach-return-order-tags/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Returnless `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/returnless/actions/detach-return-order-tags/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "returnOrder": "string",
    "tags[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/returnless/actions/detach-return-order-tags/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "returnOrder": "string",
      "tags[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `returnOrder` | string | yes | The unique identifier of the return order. |
| `tags[]` | array<string> | yes | The array of tag IDs to detach from the return order. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "meta": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Return order object produced by this mutation. |
| `meta` | object | Execution metadata. |

## Native endpoint

Through the native Returnless API, this operation is `DELETE /2025-01/return-orders/{returnOrder}/tags` (base URL `https://api-v2.returnless.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/detach-return-order-tags.md) for the provider-specific parameters and requirements.

