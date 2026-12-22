# Hume: Get job predictions



```
POST https://connect.mindcloud.co/v2/universal/apps/hume/actions/get-job-predictions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hume `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hume/actions/get-job-predictions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hume/actions/get-job-predictions/run', {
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
| `id` | string | yes | Expression Measurement job identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "predictions": [
        {}
      ],
      "results": [
        {}
      ],
      "source": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `predictions` | array<object> |  |
| `results` | array<object> |  |
| `source` | object |  |

## Native endpoint

Through the native Hume API, this operation is `GET /v0/batch/jobs/:id/predictions` (base URL `https://api.hume.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-job-predictions.md) for the provider-specific parameters and requirements.

