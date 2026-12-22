# Kazm: Get Dataset Samples

Retrieves dataset samples from Kazm.

```
POST https://connect.mindcloud.co/v2/universal/apps/kazm/actions/get-dataset-samples/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kazm `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kazm/actions/get-dataset-samples/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kazm/actions/get-dataset-samples/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "has_more": true,
      "next_cursor": "string",
      "samples": [
        {}
      ],
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `has_more` | boolean |  |
| `next_cursor` | string |  |
| `samples` | array<object> |  |
| `total` | number |  |

## Native endpoint

Through the native Kazm API, this operation is `GET /datasets/:datasetId/samples` (base URL `https://api.lightningrod.ai/api/public/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-dataset-samples.md) for the provider-specific parameters and requirements.

