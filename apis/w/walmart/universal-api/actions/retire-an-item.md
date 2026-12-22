# Walmart: Retire an Item

Permanently retire an item identified by its SKU.

```
POST https://connect.mindcloud.co/v2/universal/apps/walmart/actions/retire-an-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Walmart `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/walmart/actions/retire-an-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sku": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/walmart/actions/retire-an-item/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sku": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sku` | string | yes | An arbitrary alphanumeric unique ID, specified by the seller, which identifies each item. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "additionalAttributes": {},
      "errors": {},
      "message": "string",
      "sku": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `additionalAttributes` | object |  |
| `errors` | object |  |
| `message` | string |  |
| `sku` | string |  |

## Native endpoint

Through the native Walmart API, this operation is `DELETE /v3/items/:sku` (base URL `https://{{credentials.environment}}.walmartapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retire-an-item.md) for the provider-specific parameters and requirements.

