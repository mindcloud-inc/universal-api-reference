# HappyScribe: Retrieve Order

Retrieves an order from HappyScribe.

```
POST https://connect.mindcloud.co/v2/universal/apps/happyScribe/actions/retrieve-order/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HappyScribe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/happyScribe/actions/retrieve-order/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/happyScribe/actions/retrieve-order/run', {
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
| `id` | string | yes | The order identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "canBeSubmitted": true,
      "details": {},
      "folder_id": 1,
      "id": "string",
      "ingestions": [
        {}
      ],
      "inputs": [
        {}
      ],
      "operations": [
        {}
      ],
      "state": "string",
      "transcriptions": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `canBeSubmitted` | boolean |  |
| `details` | object |  |
| `folder_id` | number |  |
| `id` | string |  |
| `ingestions` | array<object> |  |
| `inputs` | array<object> |  |
| `operations` | array<object> |  |
| `state` | string |  |
| `transcriptions` | array<object> |  |

## Native endpoint

Through the native HappyScribe API, this operation is `GET /orders/:id` (base URL `https://www.happyscribe.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-order.md) for the provider-specific parameters and requirements.

