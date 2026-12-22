# ImageRouter: Get Model



```
POST https://connect.mindcloud.co/v2/universal/apps/imageRouter/actions/get-model/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ImageRouter `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/imageRouter/actions/get-model/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "modelId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/imageRouter/actions/get-model/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "modelId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `modelId` | string | yes | The ImageRouter model ID, such as google/gemini-2.5-flash. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "aliases": [
        [
          "string"
        ]
      ],
      "id": "string",
      "inputs": {},
      "output": [
        [
          "string"
        ]
      ],
      "price": {},
      "release_date": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `aliases[]` | array<string> | Model aliases. |
| `id` | string | Model identifier. |
| `inputs` | object | Supported input capabilities. |
| `output[]` | array<string> | Model output types. |
| `price` | object | Pricing data. |
| `release_date` | date | Release date when available. |

## Native endpoint

Through the native ImageRouter API, this operation is `GET /v2/models/:modelId` (base URL `https://api.imagerouter.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-model.md) for the provider-specific parameters and requirements.

