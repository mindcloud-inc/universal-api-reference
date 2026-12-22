# ImageRouter: List Models



```
POST https://connect.mindcloud.co/v2/universal/apps/imageRouter/actions/list-models/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ImageRouter `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/imageRouter/actions/list-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/imageRouter/actions/list-models/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `outputType` | string | no | Filter by output type: image or video. |
| `inputType` | string | no | Filter by supported input: image, mask, quality, size, or seconds. |
| `provider` | string | no | Filter by provider name, partial and case-insensitive. |
| `name` | string | no | Filter by model name or alias, partial and case-insensitive. |
| `free` | boolean | no | true to show only free models, false to show only paid models. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fields` | string | no | Comma-separated response fields to include; id is always included. |
| `sort` | string | no | Sort by name, provider, price, or date. |
| `limit` | number | no | Maximum number of models to return. |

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
      "inputs": {
        "image": true,
        "mask": true,
        "quality": true,
        "seconds": [
          [
            "string"
          ]
        ],
        "size": [
          [
            "string"
          ]
        ]
      },
      "output": [
        [
          "string"
        ]
      ],
      "price": {
        "average": 1,
        "max": 1,
        "min": 1
      },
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
| `inputs.image` | boolean | Whether the model accepts input images. |
| `inputs.mask` | boolean | Whether the model accepts masks. |
| `inputs.quality` | boolean | Whether the model supports quality settings. |
| `inputs.seconds[]` | array<string> | Supported video durations. |
| `inputs.size[]` | array<string> | Supported sizes. |
| `output[]` | array<string> | Model output types. |
| `price` | object | Pricing data. |
| `price.average` | number | Average price in USD. |
| `price.max` | number | Maximum price in USD. |
| `price.min` | number | Minimum price in USD. |
| `release_date` | date | Release date when available. |

## Native endpoint

Through the native ImageRouter API, this operation is `GET /v2/models` (base URL `https://api.imagerouter.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-models.md) for the provider-specific parameters and requirements.

