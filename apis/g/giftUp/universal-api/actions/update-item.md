# Gift Up: Update Item



```
POST https://connect.mindcloud.co/v2/universal/apps/giftUp/actions/update-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gift Up `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/giftUp/actions/update-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "31adf07f-24e1-445d-33fe-08de85d66079",
    "operations[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/giftUp/actions/update-item/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "31adf07f-24e1-445d-33fe-08de85d66079",
      "operations[]": [{}],
      "operations[]": [{}],
      "operations[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Example: `31adf07f-24e1-445d-33fe-08de85d66079`. |
| `operations[]` | array<object> | yes | JSON Patch operations to apply to the item. |
| `operations[]` | array<object> | yes | JSON Patch operations to apply to the item. |
| `operations[]` | array<object> | yes | JSON Patch operations to apply to the item. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Gift Up API returns.

## Native endpoint

Through the native Gift Up API, this operation is `PATCH /items/:id` (base URL `https://api.giftup.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-item.md) for the provider-specific parameters and requirements.

