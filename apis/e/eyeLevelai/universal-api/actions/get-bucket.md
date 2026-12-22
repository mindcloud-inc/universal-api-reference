# EyeLevel.ai: Get Bucket

Retrieves a bucket from EyeLevel.ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/eyeLevelai/actions/get-bucket/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EyeLevel.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eyeLevelai/actions/get-bucket/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bucketId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eyeLevelai/actions/get-bucket/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bucketId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bucketId` | number | yes | The bucketId of the bucket to look up. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bucket": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bucket` | object | The requested bucket. |

## Native endpoint

Through the native EyeLevel.ai API, this operation is `GET /bucket/:bucketId` (base URL `https://api.groundx.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-bucket.md) for the provider-specific parameters and requirements.

