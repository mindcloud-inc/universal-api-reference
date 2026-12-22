# Wisewand: Get the result of discoverarticles

Retrieves a discovery article result from Wisewand.

```
POST https://connect.mindcloud.co/v2/universal/apps/wisewand/actions/get-the-result-of-discoverarticles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wisewand `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wisewand/actions/get-the-result-of-discoverarticles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "test-id"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wisewand/actions/get-the-result-of-discoverarticles/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "test-id"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Wisewand path parameter `id`. Default: `test-id`. |
| `outputId` | string | no | Wisewand query parameter `outputId`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "all_outputs": [
        {}
      ],
      "created_at": "string",
      "id": "string",
      "input": {},
      "output": {},
      "status": "string",
      "updated_at": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `all_outputs` | array<object> |  |
| `created_at` | string |  |
| `id` | string |  |
| `input` | object |  |
| `output` | object |  |
| `status` | string |  |
| `updated_at` | string |  |

## Native endpoint

Through the native Wisewand API, this operation is `GET /v1/discoverarticles/:id/output` (base URL `https://api.wisewand.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-the-result-of-discoverarticles.md) for the provider-specific parameters and requirements.

